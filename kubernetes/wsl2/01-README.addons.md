## K8S 必需组件部署

### 1. 部署 CNI -- calico

```powershell
# $ kubectl apply -k addons/cni/calico-custom

$ kubectl apply -f addons/cni/calico-eBPF/kubernetes.yaml
$ kubectl apply -k addons/cni/calico-eBPF-nft/cn

$ cp -a /opt/k8s/opt/cni/bin/* /wsl/wsl-k8s-data/k8s/opt/cni/bin/
$ cp /opt/k8s/etc/cni/net.d/calico-kubeconfig /wsl/wsl-k8s-data/k8s/etc/cni/net.d/
$ cp /opt/k8s/etc/cni/net.d/10-calico.conflist /wsl/wsl-k8s-data/k8s/etc/cni/net.d/
```

> 若不能正确匹配网卡，请修改 [addons/cni/calico/basic.patch.json](../addons/cni/calico/basic.patch.json) 文件中 `IP_AUTODETECTION_METHOD` 变量的值

### 2. 部署 CoreDNS 等其他组件

> 等待 CNI 处于 `Running` 状态，再部署其他组件。

* 具体请查看 `kubernetes/addons` 文件夹内容。
