After deploying the cloud operating environment, you're cloud will be ready to do work. While so what's next? Within this page we've a series of steps you can take to further build your cloud environment.

## Setup the Keystone Federation Plugin

### Create the domain

``` shell
kubectl --namespace openstack exec -ti openstack-admin-client -- openstack domain create rackspace_cloud_domain
```

### Create the identity provider

``` shell
kubectl --namespace openstack exec -ti openstack-admin-client -- openstack identity provider create --remote-id rackspace --domain rackspace_cloud_domain rackspace
```

#### Create the mapping for our identity provider

You're welcome to generate your own mapping to suit your needs; however, if you want to use the example mapping (which is suitable for production) you can. Get the mapping with the following command.

``` shell
kubectl --namespace openstack exec -ti openstack-admin-client -- curl -s https://raw.githubusercontent.com/cloudnull/keystone-rxt/main/files/mapping.json -o /tmp/mapping.json
```

Now register the mapping within Keystone.

``` shell
kubectl --namespace openstack exec -ti openstack-admin-client -- openstack mapping create --rules /tmp/mapping.json rackspace_mapping
```

### Create the federation protocol

``` shell
kubectl --namespace openstack exec -ti openstack-admin-client -- openstack federation protocol create rackspace --mapping rackspace_mapping --identity-provider rackspace
```

## Create Flavors

These are the default flavors expected in an OpenStack cloud. Customize these flavors based on your needs. See the upstream admin [docs](https://docs.openstack.org/nova/latest/admin/flavors.html) for more information on managing flavors.

``` shell
kubectl --namespace openstack exec -ti openstack-admin-client -- openstack flavor create --private m1.extra_tiny --id auto --ram 512 --disk 0 --vcpus 1 --ephemeral 0 --swap 0 
kubectl --namespace openstack exec -ti openstack-admin-client -- openstack flavor create --private m1.tiny --id auto --ram 1024 --disk 10 --vcpus 1 --ephemeral 0 --swap 0
kubectl --namespace openstack exec -ti openstack-admin-client -- openstack flavor create --private m1.small --id auto --ram 2048 --disk 20 --vcpus 2 --ephemeral 0 --swap 0
kubectl --namespace openstack exec -ti openstack-admin-client -- openstack flavor create --private m1.medium --id auto --ram 4096 --disk 40 --vcpus 4 --ephemeral 8 --swap 2048
kubectl --namespace openstack exec -ti openstack-admin-client -- openstack flavor create --private m1.large --id auto --ram 8192 --disk 80 --vcpus 6 --ephemeral 16 --swap 4096
kubectl --namespace openstack exec -ti openstack-admin-client -- openstack flavor create --private m1.extra_large --id auto --ram 16384 --disk 160 --vcpus 8 --ephemeral 32 --swap 8192
```

## Download Images

## Create Shared Provider Networks

