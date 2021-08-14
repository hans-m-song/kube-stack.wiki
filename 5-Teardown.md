# Teardown

Stop control plane

```bash
sudo kubeadm reset
```

Cleanup files

```bash
sudo rm -rf /etc/cni/net.d
sudo rm -rf /etc/kubernetes
rm -rf $HOME/.kube
```

Restore original DNS

```bash
sudo sed -i.orig -E \
    -e "s/^DNSStubListener=no/#DNSStubListener=yes/" \
    -e "s/^DNS=.*/#DNS=/" \
    /etc/systemd/resolved.conf

sudo ln -sf \
    /run/systemd/resolve/stub-resolv.conf \
    /etc/resolv.conf

sudo systemctl restart systemd-resolved
```

Clean up `iptable` rules

```bash
sudo iptables --flush
```

Remove network interfaces

```bash
sudo ip link del cni0
sudo ip link del flannel.1

# if you created a vlan
sudo ip link del eno1.1
```
