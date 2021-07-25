# Dynamic DNS

My ISP does not provide static IP's, nor do I want to pay for it. Your domain provider (hopefully) provides an endpoint to submit an IP address manually. Google Domains provides the endpoint `https://${USER}:${PASS}@domains.google.com/nic/update?hostname=${HOSTNAME}` which updates the field under DNS > Show Advanced Settings > Dynamic DNS.

```bash
kubectl apply -f ./ddns
```
