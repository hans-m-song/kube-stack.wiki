# DNS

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
DNS_IP=#the ip of an upstream dns provider
sudo sed -i.orig -E \
    -e "s/^#?DNSStubListener=yes/DNSStubListener=no/" \
    -e "s/^#?DNS=.*/DNS=$DNS_IP/" \
    /etc/systemd/resolved.conf

sudo ln -sf \
    /run/systemd/resolve/resolv.conf \
    /etc/resolv.conf

sudo systemctl reload-or-restart systemd-resolved
```

You can then direct your router to the node address (depending on how your networking works)
