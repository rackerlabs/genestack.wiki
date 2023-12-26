Create secret.

``` shell
kubectl --namespace openstack \
        create secret generic mariadb \
        --type Opaque \
        --from-literal=root-password="$(< /dev/urandom tr -dc _A-Z-a-z-0-9 | head -c${1:-32};echo;)" \
        --from-literal=password="$(< /dev/urandom tr -dc _A-Z-a-z-0-9 | head -c${1:-32};echo;)"
```

Deploy the mariadb config defaults.

``` shell
kubectl --namespace openstack apply -k /opt/genestack/kustomize/mariadb-defaults
```

Deploy the mariadb operator.

``` shell
kubectl kustomize --enable-helm /opt/genestack/kustomize/mariadb-operator | kubectl apply --namespace openstack -f -
```

Now deploy the MariaDB Cluster

``` shell
kubectl --namespace openstack apply -k /opt/genestack/kustomize/mariadb-cluster
```

Verify readiness with the following command.

``` shell
kubectl --namespace openstack get mariadbs -w
```
