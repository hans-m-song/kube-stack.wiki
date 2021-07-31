# Cert Manager

In order to get valid SSL certificates, [cert-manager](https://github.com/jetstack/cert-manager/) is used to automatically request and verify certificates for registered domains.

Any domains and subdomains to be registered should be added to the `custom.list` ConfigMap under `pihole/0-config.yaml` in the form `<cluster ip> <domain>`, e.g.

```yaml
data:
  custom.list: |
    192.168.1.128 example.tld
    192.168.1.128 sub.example.tld
```

Note: pihole does not support wildcard domains (yet?)

Install cert-manager

```bash
kubectl apply -f \                                                                                                ~
    https://github.com/jetstack/cert-manager/releases/download/v1.4.0/cert-manager.yaml
```
