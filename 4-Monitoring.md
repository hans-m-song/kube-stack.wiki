# Monitoring Services

## Monitoring Server

```bash
kubectl apply -f \
    https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

Note: If metrics-server is having issues, try letting metric server connect to the api server without proper tls. Add the argument `--kubelet-insecure-tls`

```bash
kubectl patch deployment metric-server \
    -n kube-system \
    --type json \
    -p '[{
        "op": "add",
        "path": "/spec/template/spec/containers/0/args/-",
        "value": "--kubelet-insecure-tls"
    }]'
```

Note: to let metric server bind to priviledged ports, add the `CAP_NET_ADMIN` security context

```bash
kubectl patch deployment metric-server \
    -n kube-system \
    --type json \
    -p '[{
        "op": "add",
        "path": "/spec/template/spec/containers/0/securityContext/capabilities/add/-",
        "value": "NET_ADMIN"
    }]'
```

## Kubernetes Dashboard

[Reference](https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/)

```bash
kubectl apply -f \
    https://raw.githubusercontent.com/kubernetes/dashboard/v2.2.0/aio/deploy/recommended.yaml
```

## Prometheus and Graphana

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

helm repo update

kubectl create ns prometheus

helm install -n prometheus prometheus prometheus-community/kube-prometheus-stack
```
