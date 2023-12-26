``` shell
kubectl kustomize --enable-helm /opt/genestack/kustomize/memcached | kubectl apply --namespace openstack -f -
```

Verify readiness with the following command.

``` shell
kubectl --namespace openstack get horizontalpodautoscaler.autoscaling memcached -w
```
