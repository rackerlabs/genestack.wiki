Deploy the RabbitMQ operator.

``` shell
kubectl apply -k /opt/genestack/kustomize/rabbitmq-operator
```

Deploy the RabbitMQ topology operator.

``` shell
kubectl apply -k /opt/genestack/kustomize/rabbitmq-topology-operator
```

Deploy the RabbitMQ cluster.

``` shell
kubectl apply -k /opt/genestack/kustomize/rabbitmq-cluster
```

Validate the status with the following

``` shell
kubectl --namespace openstack get rabbitmqclusters.rabbitmq.com -w
```

