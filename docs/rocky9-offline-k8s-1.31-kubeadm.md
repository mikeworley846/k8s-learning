# Rocky Linux 9.5 离线部署 Kubernetes 1.31.14 集群实践

本文记录一次在 4 台内网 Rocky Linux 9.5 服务器上离线部署 Kubernetes 集群的完整过程。最终方案为：

- Kubernetes: v1.31.14
- 部署方式: kubeadm
- 容器运行时: containerd 1.7.27
- CNI: Calico v3.28.2
- 私有镜像仓库: Harbor
- 业务验证镜像: `harbor.example.com/library/nginx:1.25`

适用场景：

- 服务器无法直接访问公网
- 已有 Harbor 私有镜像仓库
- 希望后续继续部署 NFS StorageClass、Ingress、JupyterHub、Spark Operator 等组件

> 说明：本文中的 IP、域名、主机名、用户名均为示例值，请按自己的环境替换。

## 一、环境说明

### 1.1 集群节点

| IP | 主机名 | 角色 | CPU | 内存 |
| --- | --- | --- | --- | --- |
| `192.168.56.10` | `k8s-master-01.example.local` | Master / Control Plane | 32 Core | 64G |
| `192.168.56.11` | `k8s-worker-01.example.local` | Worker | 32 Core | 64G |
| `192.168.56.12` | `k8s-worker-02.example.local` | Worker | 32 Core | 64G |
| `192.168.56.13` | `k8s-worker-03.example.local` | Worker | 32 Core | 64G |

### 1.2 操作系统

```bash
Rocky Linux 9.5
Kernel: 5.14.0-503.16.1.el9_5.x86_64
```

### 1.3 网络和存储

- 内网环境，节点无法直接访问公网
- Harbor 私有镜像仓库地址：`harbor.example.com`
- Harbor 项目：`library`
- NFS 已挂载到：`/mnt/nfs`

### 1.4 版本信息

```bash
Kubernetes: v1.31.14
kubeadm: v1.31.14
kubelet: v1.31.14
kubectl: v1.31.14
cri-tools: v1.31.1
containerd: 1.7.27
Docker: 20.10.24
Calico: v3.28.2
```

## 二、安装前准备

以下操作建议在所有节点执行。

### 2.1 关闭 swap

```bash
swapoff -a
sed -i '/ swap / s/^/#/' /etc/fstab
```

验证：

```bash
free -h
```

`Swap` 应该为 `0`。

### 2.2 加载内核模块

```bash
cat >/etc/modules-load.d/k8s.conf <<EOF
overlay
br_netfilter
EOF

modprobe overlay
modprobe br_netfilter
```

### 2.3 配置内核参数

```bash
cat >/etc/sysctl.d/k8s.conf <<EOF
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sysctl --system
```

验证：

```bash
sysctl net.bridge.bridge-nf-call-iptables
sysctl net.bridge.bridge-nf-call-ip6tables
sysctl net.ipv4.ip_forward
```

三个值都应为 `1`。

### 2.4 关闭 firewalld

```bash
systemctl disable --now firewalld || true
```

如果生产环境必须开启防火墙，需要额外放通 Kubernetes、etcd、Calico、NodePort 等端口。内网快速部署时，可以先关闭防火墙完成集群验证。

### 2.5 调整 SELinux

```bash
setenforce 0 || true
sed -i 's/^SELINUX=enforcing/SELINUX=permissive/' /etc/selinux/config
```

验证：

```bash
getenforce
```

输出应为 `Permissive`。

## 三、离线安装 Kubernetes 组件

由于服务器无法访问公网，需要先在一台可以联网的机器下载 RPM 包，再上传到内网服务器。

### 3.1 下载 RPM 包

在公网机器执行：

```bash
dnf download --resolve \
  kubeadm \
  kubelet \
  kubectl \
  cri-tools \
  conntrack-tools
```

如果需要固定版本，请使用对应仓库或明确指定版本，例如：

```bash
dnf download --resolve \
  kubeadm-1.31.14 \
  kubelet-1.31.14 \
  kubectl-1.31.14 \
  cri-tools \
  conntrack-tools
```

### 3.2 上传 RPM 包到所有节点

```bash
scp *.rpm root@192.168.56.10:/tmp/k8s/
scp *.rpm root@192.168.56.11:/tmp/k8s/
scp *.rpm root@192.168.56.12:/tmp/k8s/
scp *.rpm root@192.168.56.13:/tmp/k8s/
```

### 3.3 安装 RPM 包

在所有节点执行：

```bash
cd /tmp/k8s
rpm -Uvh *.rpm
```

### 3.4 启用 kubelet

```bash
systemctl enable kubelet
```

此时 kubelet 可能还不会正常运行，这是正常的，等 kubeadm 初始化或加入节点后会自动拉起。

### 3.5 验证版本

```bash
kubeadm version
kubectl version --client
kubelet --version
crictl version
```

## 四、配置 containerd

以下操作在所有节点执行。

### 4.1 生成默认配置

```bash
mkdir -p /etc/containerd
containerd config default > /etc/containerd/config.toml
```

### 4.2 开启 SystemdCgroup

编辑：

```bash
vi /etc/containerd/config.toml
```

找到：

```toml
SystemdCgroup = false
```

修改为：

```toml
SystemdCgroup = true
```

### 4.3 配置 pause 镜像

在 `/etc/containerd/config.toml` 中确认：

```toml
sandbox_image = "registry.k8s.io/pause:3.10"
```

如果内网无法访问 `registry.k8s.io`，需要提前将该镜像导入 containerd，或者改成 Harbor 中已经同步好的 pause 镜像地址。

### 4.4 重启 containerd

```bash
systemctl restart containerd
systemctl enable containerd
```

验证：

```bash
ctr version
systemctl status containerd
```

### 4.5 配置 crictl

```bash
cat >/etc/crictl.yaml <<EOF
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 10
debug: false
EOF
```

验证：

```bash
crictl info
```

## 五、离线导入 Kubernetes 镜像

### 5.1 查看 kubeadm 所需镜像

在任意已安装 kubeadm 的机器执行：

```bash
kubeadm config images list --kubernetes-version=v1.31.14
```

本次需要的核心镜像如下：

```bash
registry.k8s.io/kube-apiserver:v1.31.14
registry.k8s.io/kube-controller-manager:v1.31.14
registry.k8s.io/kube-scheduler:v1.31.14
registry.k8s.io/kube-proxy:v1.31.14
registry.k8s.io/coredns/coredns:v1.11.3
registry.k8s.io/pause:3.10
registry.k8s.io/etcd:3.5.24-0
```

### 5.2 在公网机器拉取并导出镜像

```bash
docker pull registry.k8s.io/kube-apiserver:v1.31.14
docker pull registry.k8s.io/kube-controller-manager:v1.31.14
docker pull registry.k8s.io/kube-scheduler:v1.31.14
docker pull registry.k8s.io/kube-proxy:v1.31.14
docker pull registry.k8s.io/coredns/coredns:v1.11.3
docker pull registry.k8s.io/pause:3.10
docker pull registry.k8s.io/etcd:3.5.24-0

docker save -o k8s-v1.31.14-images.tar \
  registry.k8s.io/kube-apiserver:v1.31.14 \
  registry.k8s.io/kube-controller-manager:v1.31.14 \
  registry.k8s.io/kube-scheduler:v1.31.14 \
  registry.k8s.io/kube-proxy:v1.31.14 \
  registry.k8s.io/coredns/coredns:v1.11.3 \
  registry.k8s.io/pause:3.10 \
  registry.k8s.io/etcd:3.5.24-0
```

### 5.3 上传镜像包

```bash
scp k8s-v1.31.14-images.tar root@192.168.56.10:/tmp/
scp k8s-v1.31.14-images.tar root@192.168.56.11:/tmp/
scp k8s-v1.31.14-images.tar root@192.168.56.12:/tmp/
scp k8s-v1.31.14-images.tar root@192.168.56.13:/tmp/
```

### 5.4 导入 containerd

在所有节点执行：

```bash
ctr -n k8s.io images import /tmp/k8s-v1.31.14-images.tar
```

验证：

```bash
ctr -n k8s.io images ls | grep -E 'kube|coredns|pause|etcd'
```

注意：如果 `etcd` 镜像在 Worker 节点导入时报 `content digest not found`，通常不影响 Worker 加入集群；但 Master 节点必须确保 `etcd` 镜像可用。

## 六、初始化 Master 节点

在 `192.168.56.10` 执行。

### 6.1 执行 kubeadm init

```bash
kubeadm init \
  --apiserver-advertise-address=192.168.56.10 \
  --kubernetes-version=v1.31.14 \
  --pod-network-cidr=192.168.0.0/16 \
  --cri-socket=unix:///run/containerd/containerd.sock
```

参数说明：

- `--apiserver-advertise-address`: Master 节点内网 IP
- `--kubernetes-version`: Kubernetes 版本
- `--pod-network-cidr`: Pod 网段，需要与 Calico 配置一致
- `--cri-socket`: 指定 containerd

### 6.2 配置 kubectl

```bash
mkdir -p $HOME/.kube
cp /etc/kubernetes/admin.conf $HOME/.kube/config
chown $(id -u):$(id -g) $HOME/.kube/config
```

验证：

```bash
kubectl get nodes
```

此时 Master 可能是 `NotReady`，因为 CNI 还没有安装。

## 七、安装 Calico 网络插件

### 7.1 准备 Calico YAML

下载 `calico-v3.28.2.yaml`，上传到 Master 节点。

如果是离线环境，需要提前准备 Calico 所需镜像，并导入到各节点的 containerd，或推送到 Harbor 后修改 YAML 中的镜像地址。

### 7.2 修改 Pod 网段

编辑 Calico YAML，确保与 kubeadm 初始化参数一致：

```yaml
- name: CALICO_IPV4POOL_CIDR
  value: "192.168.0.0/16"
```

### 7.3 安装 Calico

```bash
kubectl apply -f calico-v3.28.2.yaml
```

查看状态：

```bash
kubectl get pods -n kube-system -o wide
```

正常情况下应看到：

```bash
calico-kube-controllers   Running
calico-node               Running
coredns                   Running
```

## 八、加入 Worker 节点

### 8.1 在 Master 生成 Join 命令

```bash
kubeadm token create --print-join-command
```

输出类似：

```bash
kubeadm join 192.168.56.10:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>
```

### 8.2 在 Worker 节点执行 Join

在 `192.168.56.11`、`192.168.56.12`、`192.168.56.13` 分别执行：

```bash
kubeadm join 192.168.56.10:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash> \
  --cri-socket=unix:///run/containerd/containerd.sock
```

### 8.3 验证节点状态

在 Master 执行：

```bash
kubectl get nodes -o wide
```

最终应看到 4 个节点均为 `Ready`。

## 九、配置 Harbor 私有镜像仓库

### 9.1 推送测试镜像

在可以访问 Harbor 的机器执行：

```bash
docker pull nginx:1.25

docker tag nginx:1.25 \
  harbor.example.com/library/nginx:1.25

docker login harbor.example.com

docker push \
  harbor.example.com/library/nginx:1.25
```

注意：如果使用普通用户登录 Docker，不建议用 `sudo docker login`，否则凭据会写到 root 用户目录，后续普通用户 push 时仍可能没有权限。

可以将用户加入 docker 组：

```bash
usermod -aG docker devuser
```

重新登录系统后再执行：

```bash
docker login harbor.example.com
```

### 9.2 在 Kubernetes 创建镜像拉取 Secret

```bash
kubectl create secret docker-registry harbor-secret \
  --docker-server=harbor.example.com \
  --docker-username=<user> \
  --docker-password=<password>
```

### 9.3 绑定到 default ServiceAccount

```bash
kubectl patch serviceaccount default \
  -p '{"imagePullSecrets":[{"name":"harbor-secret"}]}'
```

验证：

```bash
kubectl get serviceaccount default -o yaml
```

应看到：

```yaml
imagePullSecrets:
- name: harbor-secret
```

## 十、部署 nginx 验证集群

### 10.1 创建 Deployment

```bash
kubectl create deployment nginx \
  --image=harbor.example.com/library/nginx:1.25 \
  --replicas=2
```

### 10.2 查看 Pod

```bash
kubectl get pods -o wide
```

正常结果类似：

```bash
NAME                     READY   STATUS    RESTARTS   AGE     IP               NODE
nginx-866757c64f-abc12   1/1     Running   0          7s      192.168.151.65   k8s-worker-02.example.local
nginx-866757c64f-def34   1/1     Running   0          5m43s   192.168.82.67    k8s-worker-01.example.local
```

### 10.3 查看 Deployment

```bash
kubectl get deployment
```

正常结果：

```bash
NAME    READY   UP-TO-DATE   AVAILABLE   AGE
nginx   2/2     2            2           36m
```

## 十一、最终验证

### 11.1 验证节点

```bash
kubectl get nodes -o wide
```

示例结果：

```bash
NAME            STATUS   ROLES           VERSION    INTERNAL-IP
k8s-master-01   Ready    control-plane   v1.31.14   192.168.56.10
k8s-worker-01   Ready    <none>          v1.31.14   192.168.56.11
k8s-worker-02   Ready    <none>          v1.31.14   192.168.56.12
k8s-worker-03   Ready    <none>          v1.31.14   192.168.56.13
```

### 11.2 验证系统组件

```bash
kubectl get pods -A -o wide
```

需要重点确认：

```bash
calico-kube-controllers   Running
calico-node               Running
coredns                   Running
etcd                      Running
kube-apiserver            Running
kube-controller-manager   Running
kube-scheduler            Running
kube-proxy                Running
```

### 11.3 保存当前状态

建议安装完成后保存一次集群状态，方便后续排查：

```bash
mkdir -p ~/k8s-install-record

kubectl get nodes -o wide > ~/k8s-install-record/nodes.txt
kubectl get pods -A -o wide > ~/k8s-install-record/pods-all.txt
kubectl get deployment -A > ~/k8s-install-record/deployments-all.txt
kubectl cluster-info > ~/k8s-install-record/cluster-info.txt
```

注意：如果要把记录文件上传到公开仓库，需要先检查是否包含真实 IP、域名、主机名、Token、Secret 等敏感信息。

## 十二、常见问题和处理方法

### 12.1 kubeadm init 卡在拉镜像

现象：

```bash
kubeadm init
```

过程中一直等待镜像拉取。

原因：

- 节点无法访问公网
- `registry.k8s.io` 不可达
- 镜像没有提前导入到 containerd

处理：

```bash
ctr -n k8s.io images ls
```

确认所需镜像已经存在。如果缺失，需要重新导入：

```bash
ctr -n k8s.io images import /tmp/k8s-v1.31.14-images.tar
```

### 12.2 节点 NotReady

现象：

```bash
kubectl get nodes
```

节点状态为：

```bash
NotReady
```

查看 kubelet 日志：

```bash
journalctl -u kubelet -f
```

如果看到：

```bash
NetworkPluginNotReady
```

通常是 Calico 未安装或未正常初始化。

检查：

```bash
kubectl get pods -n kube-system -o wide
ls /etc/cni/net.d
```

正常应存在：

```bash
10-calico.conflist
```

### 12.3 Calico Init CrashLoopBackOff

现象：

```bash
kubectl get pods -n kube-system
```

Calico 相关 Pod 出现：

```bash
Init:CrashLoopBackOff
CrashLoopBackOff
```

查看日志或事件可能看到：

```bash
dial tcp 10.96.0.1:443: i/o timeout
```

可能原因：

- kube-proxy iptables 规则异常
- containerd 或 kubelet 状态异常
- 节点上残留了不正确的 Kubernetes 网络规则

处理方式：

先在异常 Worker 节点上重启服务：

```bash
systemctl restart containerd
systemctl restart kubelet
```

然后在 Master 上重建 kube-proxy：

```bash
kubectl delete pod -n kube-system -l k8s-app=kube-proxy
```

如果某个节点上的 Pod 一直 `ContainerCreating`，可以在该节点清理 kube-proxy 相关 iptables 规则：

```bash
iptables-save | grep -v KUBE | iptables-restore
systemctl restart kubelet
```

然后在 Master 上重建 kube-proxy 和异常业务 Pod：

```bash
kubectl delete pod -n kube-system -l k8s-app=kube-proxy
kubectl delete pod <异常Pod名称>
```

再观察：

```bash
kubectl get pods -A -o wide
```

### 12.4 Harbor Push denied

错误：

```bash
denied: requested access to the resource is denied
```

常见原因：

- 登录了错误账号
- 当前账号没有 Harbor 项目 push 权限
- 使用了 `sudo docker login`，导致凭据写入 root 用户目录

处理：

```bash
docker logout harbor.example.com
docker login harbor.example.com
docker push harbor.example.com/library/nginx:1.25
```

如果是普通用户执行 Docker：

```bash
usermod -aG docker devuser
```

重新登录系统后再执行 Docker 命令。

### 12.5 nginx Pod 卡在 ContainerCreating

先查看事件：

```bash
kubectl describe pod <pod-name>
```

如果事件中出现：

```bash
10.96.0.1:443 timeout
```

优先按 kube-proxy 和 iptables 异常处理：

```bash
kubectl delete pod -n kube-system -l k8s-app=kube-proxy
```

在异常节点上：

```bash
iptables-save | grep -v KUBE | iptables-restore
systemctl restart kubelet
```

## 十三、安装后的建议

当前集群已经完成：

- Kubernetes 集群部署
- containerd 容器运行时
- Calico 网络插件
- Harbor 私有镜像拉取
- nginx 多副本调度验证

建议下一阶段按以下顺序继续：

1. 配置 NFS StorageClass，让 `/mnt/nfs` 支持动态 PVC
2. 安装 Helm
3. 安装 Ingress-Nginx
4. 部署 JupyterHub
5. 部署 Spark Operator

目标架构可以演进为：

```text
多租户建模平台
├── Harbor
├── Kubernetes
├── NFS
├── Ingress
├── JupyterHub
└── Spark
```

## 十四、完整执行顺序速查

按新环境重新安装时，可以按这个顺序执行：

```text
1. 所有节点关闭 swap、firewalld，调整 SELinux
2. 所有节点加载 overlay、br_netfilter
3. 所有节点配置 sysctl
4. 离线下载并安装 kubeadm、kubelet、kubectl、cri-tools、conntrack-tools
5. 所有节点配置 containerd，开启 SystemdCgroup
6. 所有节点导入 Kubernetes 离线镜像
7. Master 执行 kubeadm init
8. Master 配置 ~/.kube/config
9. Master 安装 Calico
10. Worker 执行 kubeadm join
11. Harbor 创建项目并推送测试镜像
12. Kubernetes 创建 imagePullSecret
13. 部署 nginx 验证 Pod 调度和镜像拉取
14. 保存 kubectl get nodes / pods / deployment 结果
```

至此，Rocky Linux 9.5 内网离线 Kubernetes 1.31.14 集群部署完成。

