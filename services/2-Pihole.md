# Pihole

This only applies if you wish to run `pihole` on the same machine as your kubernetes cluster.

Apply the pihole manifest

```bash
kubectl apply -f ./pihole
```

Test that Pihole can resolve DNS requests

```bash
DNS_IP=$(kubectl get svc -n pihole pihole-svc-dns-udp \
    -o jsonpath="{.status.loadBalancer.ingress[0].ip}")

dig @$DNS_IP google.com
```

You may or may not have to do additional work to expose Pihole's port 53 to external traffic, whether by directly binding by adding `hostNetwork: true` to the deployment or by [changing the OS specific DNS implementation](https://github.com/hans-m-song/kube-stack/wiki/extra/DNS).

Get and populate adlists and blocklist

```bash
./pihole/4-update.sh
```
