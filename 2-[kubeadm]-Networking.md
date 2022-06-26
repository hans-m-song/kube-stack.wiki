# Networking

This only applies if you use `kubeadm`, this is set up for you with `k3s`

## Cluster Networking Interface

[Calico reference](https://docs.projectcalico.org/getting-started/kubernetes/self-managed-onprem/onpremises#install-calico-with-kubernetes-api-datastore-50-nodes-or-less)

```bash
kubectl apply -f \
    https://docs.projectcalico.org/manifests/calico.yaml
```

## Load Balancer

[MetalLB reference](https://metallb.universe.tf/installation/)

```bash
kubectl get configmap kube-proxy -n kube-system -o yaml | \
    sed -e "s/strictARP: false/strictARP: true/" | \
    kubectl apply -f - -n kube-system

kubectl apply -f \
    https://raw.githubusercontent.com/metallb/metallb/v0.10.2/manifests/namespace.yaml

kubectl apply -f \
    https://raw.githubusercontent.com/metallb/metallb/v0.10.2/manifests/metallb.yaml

kubectl create secret generic \
    -n metallb-system memberlist \
    --from-literal=secretkey="$(openssl rand -base64 128)"
```

Also apply a configmap to give metallb an address pool. This should be specific to your network configuration and should be within the service CIDR allocated before/when calling `kubeadm init`. [Reference](https://metallb.universe.tf/configuration/).

```bash
kubectl apply -f ./metallb
```

## Ingress Controller

[Kubernetes Ingress Nginx reference](https://kubernetes.github.io/ingress-nginx/deploy/)

Note: use cloud version for a loadbalancer implementation

```bash
kubectl apply -f \
    https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v0.48.1/deploy/static/provider/cloud/deploy.yaml
```

## Routing traffic

Since the router has no knowledge of the cluster, the host node must redirect traffic accordingly. A simple port-forward using socat can be used to redirect ports `80` and `443` to the cluster.

Note: make sure `DESTINATION` in `portforward-config` is set to your cluster IP address

```bash
kubectl apply -f ./portforward
```

With this in place, all HTTP(s) traffic directed at the host node is redirected to the cluster. You can test with the `hello-world` deployment

```bash
kubectl apply -f ./hello-world

# example where 192.168.1.2 is the host node IP and 192.168.1.128 is the cluster IP
curl 192.168.1.2 # redirects to 192.168.1.128 and returns "Hello World!"
```

Metallb provisions an IP for the ingress controller using ARP to advertise. Since some routers only support port-forwarding by MAC address instead of IP, a virtual mac is required for direct port-forwarding. This will need to be done for each exposable ingress IP.

```bash
NIC=eno1 # your network interface
VNIC=eno1.1 # name of virtual mac
VMAC=ee:ee:ee:ee:ee:ee # virtual mac address
INGRESS_IP=192.168.1.128

# create them virtual network interface with a fake mac address
sudo ip link add link $NIC address $VMAC $VNIC type macvlan
# enable it
sudo ifconfig $VNIC up
# assign it the ingress ip
sudo ifconfig eno1.1 inet $INGRESS_IP netmask 255.255.255.0
```

The new address should now be available to port-forward in the router settings.
