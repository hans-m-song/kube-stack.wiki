# DNS

This only applies if you wish to run `pihole` on the same machine as your kubernetes cluster.

## Overriding Ubuntu's Internal DNS system

If your system uses `systemd`, it likely has a stub dns resolver called `systemd-resolved` which listens on port 53 by default.

WARNING: the following commands will stop DNS lookups from working on the node until Pihole's DNS works. This includes pulling images and downloading manifests.

Check if systemd-resolved is using port 53

```bash
sudo lsof -i :53
# and/or 
sudo netstat -lnp
```

If it is, it can be disabled by setting `DNSStubListener` to `no` in `/etc/systemd/resolved.conf` and redirect it to point to the pihole services external IP

```bash
# disables stub resolver
sudo systemctl disable systemd-resolved
sudo systemctl stop systemd-resolved

DNS_IP=#the ip of your dns or pihole instance
sudo sed -i.orig -E \
    -e "s/^#?DNSStubListener=yes/DNSStubListener=no/" \
    -e "s/^#?DNS=.*/DNS=$DNS_IP/" \
    /etc/systemd/resolved.conf

sudo ln -sf \
    /run/systemd/resolve/resolv.conf \
    /etc/resolv.conf
```

You can then direct your router to the node address (depending on how your networking works)
