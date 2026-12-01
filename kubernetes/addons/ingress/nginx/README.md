* https://github.com/kubernetes/ingress-nginx/tree/main/deploy/static/provider/cloud

```yaml
- name: proxied-udp-53
  port: 53
  targetPort: 53
  protocol: UDP
  nodePort: 53
- name: proxied-tcp-53
  port: 53
  targetPort: 53
  protocol: TCP
  nodePort: 53
```


```bash
kubectl apply -f https://raw.githubusercontent.com/nginx/kubernetes-ingress/v5.8.1/deploy/crds.yaml
kubectl apply -f https://raw.githubusercontent.com/nginx/kubernetes-ingress/v5.8.1/deployments/common/ns-and-sa.yaml
kubectl apply -f https://raw.githubusercontent.com/nginx/kubernetes-ingress/v5.8.1/deployments/rbac/rbac.yaml
kubectl apply -f https://raw.githubusercontent.com/nginx/kubernetes-ingress/v5.8.1/deployments/common/nginx-config.yaml
kubectl apply -f https://raw.githubusercontent.com/nginx/kubernetes-ingress/v5.8.1/deployments/deployment/nginx-ingress.yaml
kubectl apply -f https://raw.githubusercontent.com/nginx/kubernetes-ingress/v5.8.1/deployments/service/loadbalancer.yaml
kubectl apply -f https://raw.githubusercontent.com/nginx/kubernetes-ingress/v5.8.1/deployments/common/ingress-class.yaml
```

```bash
$ kubectl apply -k addons/ingress/nginx/cn/nodeport
```
