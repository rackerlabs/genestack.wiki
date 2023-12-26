Genestack assumes Kubernetes is present and available to run workloads on. We don't really care how your Kubernetes was deployed
or what flavor of Kubernetes you're running. For our purposes we're using Kubespray, but you do you. We just need the following
Systems in your environment.

* Kube-OVN
* Persistent Storage
* MetalLB

If you have those three things in your environment, you should be fully compatible with Genestack.

## Deployment Kubespray

Before running the Kubernetes deployment, make sure that all hosts have a properly configured FQDN.

``` shell
ansible -m shell -a 'hostnamectl set-hostname {{ inventory_hostname }}' --become -i openstack-flex/inventory.ini all
```

> NOTE in the above command I'm assuming the use of `cluster.local` this is the default **cluster_name** as defined in the
  group_vars k8s_cluster file. If you change that option, make sure to reset your domain name on your hosts accordingly.

> NOTE before you deploy the kubernetes cluster you should define the `kube_override_hostname` option in your inventory.
  This variable will set the node name which we will want to be an FQDN. When you define the option it should have the
  same suffix defined in our `cluster_name` variable.

Run the cluster deployment

> This is used to deploy kubespray against infra on an OpenStack cloud. If you're deploying on baremetal you will need to setup an inventory that meets your environmental needs.
  Checkout the `openstack-flex/prod-inventory-example.yaml` file for an example of a production target environment.

``` shell
cd /opt/genestack/submodules/kubespray
ansible-playbook -i inventory/openstack-flex/inventory.ini -u ubuntu -b cluster.yml
```