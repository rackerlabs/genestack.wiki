# Lab Build Demo

[![asciicast](https://asciinema.org/a/629776.svg)](https://asciinema.org/a/629776)

The information on this page is only needed when building an environment in Virtual Machines.

# Create a Test Environment

If deploying in a lab environment on an OpenStack cloud, you can run the `infra-deploy.yaml` playbook which will create all of the resources needed to operate the test environment.

Before running the `infra-deploy.yaml` playbook, be sure you have the ansible `openstack.cloud` collection installed.

``` shell
ansible-galaxy collection install openstack.cloud --force
```

Run the test infrastructure deployment.

> This is used to deploy new infra on an existing OpenStack cloud. If you're deploying on baremetal this step can be skipped.

``` shell
ansible-playbook -i localhost, infra-deploy.yaml
```

Here's an example where all of the cloud defaults have been overriden to use known options within my OpenStack Cloud environment.

``` shell
ansible-playbook -i localhost, infra-deploy.yaml -e os_image_id=Ubuntu-22.04 \
                                                 -e os_cloud_name=rxt-dfw \
                                                 -e os_launcher_flavor=m1.medium \
                                                 -e os_node_flavor=m1.extra_large
```

The test infrastructure will create the following OpenStack resources.

* Neutron Network/Subnet
  * Assign a floating IP
* Cinder Volumes
* Nova Servers

The result of the playbook will look something like this.

<img width="828" alt="image" src="https://github.com/cloudnull/genestack/assets/2066292/264d56c3-a37c-4f22-9cb9-e84f1fc8e390">

* The first three nodes within the build playbook will be assumed as controllers
* The last three nodes will be assumed to be storage nodes with 3 volumes attached to them each
* All other nodes will be assumed to be compute nodes.