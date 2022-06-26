# Setup

## Hardware

- `@pi` - Raspberry Pi 1B running Raspian Lite
- `@server` - Dell Optiplex 9020 (i5 4570s, 8GB RAM) running Ubuntu Server 20.04
- `@nas` - Synology DS214Play (2x 3TB drives in RAID1)

## Software

### `@pi`

Set up the networking if Raspian wasn't able to automatically detect it.

```bash
STATIC_IP=192.168.1.2
BROADCAST_ADDR=192.168.1.255
sudo ifconfig eth0 inet $STATIC_IP
sudo ifconfig eth0 broadcast $BROADCAST_ADDR
# etc ...
```

### `@server`

```bash
sudo apt-get update && sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg \
    lsb-release
```

#### Install Docker ([reference](https://docs.docker.com/engine/install/ubuntu/))

```bash
# remove old version of docker if any
sudo apt-get remove \
    docker \
    docker-engine \
    docker.io \
    containerd \
    runc

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
    sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] \
    https://download.docker.com/linux/ubuntu \
    $(lsb_release -cs) stable" | \
    sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update && sudo apt-get install \
    docker-ce \
    docker-ce-cli \
    containerd.io
```

#### Install Helm ([reference](https://helm.sh/docs/intro/install/))

```bash
curl https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3 | bash
```

#### Setup a VLAN for Kubernetes to have it's own IP

```bash
# set your values here
NIC=eno1
VNIC=$NIC.vlan
STATIC_IP=192.168.1.3
IP_RANGE=192.168.1... # cidr block that encapsulates your static ip
MAC_ADDRESS=some mac address

sudo ip link add $VNIC address $MAC_ADDRESS link $NIC type macvlan mode bridge
sudo ip addr add $STATIC_IP/32 dev $VNIC
sudo ip link set $VNIC up
sudo ip route add $IP_RANGE dev $VNIC
# this is important to ensure the nic picks up traffic to the vnic
sudo ifconfig $NIC promisc
```

#### Install Kubernetes with `k3s` ([reference](https://rancher.com/docs/k3s/latest/en/installation/))

```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="--node-ip=$STATIC_IP --flannel-iface=$VNIC"  sh -
```

#### OR Install Kubernetes with `kubeadm` ([reference](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/))

```bash
cat <<EOF | sudo tee /etc/modules-load.d/containerd.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

# Setup required sysctl params, these persist across reboots.
cat <<EOF | sudo tee /etc/sysctl.d/99-kubernetes-cri.conf
net.bridge.bridge-nf-call-iptables  = 1
net.ipv4.ip_forward                 = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF

# Apply sysctl params without reboot
sudo sysctl --system

# swap can mess with kubelet
sudo swapoff -a

sudo curl -fsSLo \
    /usr/share/keyrings/kubernetes-archive-keyring.gpg \
    https://packages.cloud.google.com/apt/doc/apt-key.gpg

echo "deb [signed-by=/usr/share/keyrings/kubernetes-archive-keyring.gpg] \
    https://apt.kubernetes.io/ kubernetes-xenial main" | \
    sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update

sudo apt-get install kubeadm kubelet kubectl

# prevent kubernetes dependencies to update out of sync
sudo apt-mark hold kubeadm kubelet kubectl
```

##### Optional: set container runtime to `containerd`

[Setting containerd as the runtime](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)

###### Configure cgroup

Do this step to use containerd as the container runtime instead of docker

[Configuring a cgroup driver](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/configure-cgroup-driver/)

Add the following flags to `KUBELET_KUBEADM_ARGS` in `/var/kub/kubelet/kubeadm-flags.env`

```bash
--container-runtime=remote
--container-runtime-endpoint=/run/containerd/containerd.sock
```

###### Set container runtime

```bash
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo systemctl daemon-reload
sudo systemctl restart containerd
sudo systemctl restart kubelet
```

##### Initialise the Cluster [reference](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)

Note: set the pod CIDR to `10.244.0.0/16` for Flannel or `192.168.0.0/16` for Calico

Note: you must have a range of IP addresses free for Metallb to allocate AND the service CIDR must match.
For example if the router has `192.168.1.1`-`192.168.1.128`, the service CIDR should be `192.168.1.128/25` to give Metallb `192.168.1.128`-`192.68.1.255`

```bash
POD_CIDR=192.168.0.0/16
SERVICE_CIDR=192.168.1.128/25
ENDPOINT=192.168.1.2
sudo kubeadm init \
    --pod-network-cidr $POD_CIDR \        # internal ip range
    --service-cidr $SERVICE_CIDR \        # ip range for node to claim
    --control-plane-endpoint $ENDPOINT    # node ip
    --authentication-token-webhook=true \ # for kube-prometheus
    --authorization-mode=Webhook \        # for kube-prometheus

mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# Allow master node to schedule pods
kubectl taint nodes --all node-role.kubernetes.io/master-
```

##### Install [Ranchers Local Path Provisioner](https://github.com/rancher/local-path-provisioner)

```bash
kubectl apply -f \
    https://raw.githubusercontent.com/rancher/local-path-provisioner/master/deploy/local-path-storage.yaml
```

Apply storageclass manifest

```bash
kubectl apply -f \
    https://raw.githubusercontent.com/hans-m-song/kube-stack/master/storageclass.yaml
```
