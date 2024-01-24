# Lab Build Demo

[![asciicast](https://asciinema.org/a/629776.svg)](https://asciinema.org/a/629776)

The information on this page is only needed when building an environment in Virtual Machines.

## Create a Test Environment

> This is used to deploy new infra on an existing OpenStack cloud. If you're deploying on baremetal this document can be skipped.

If deploying in a lab environment on an OpenStack cloud, you can run the `infra-deploy.yaml` playbook which will create all of the resources needed to operate the test environment.

Before running the `infra-deploy.yaml` playbook, be sure you have the required ansible collections installed.

``` shell
ansible-galaxy collection install -r ansible-collection-requirements.yml
```

Move to the ansible playbooks directory within Genestack.

``` shell
cd ansible/playbooks
```

Run the test infrastructure deployment.

``` shell
ansible-playbook -i localhost, infra-deploy.yaml
```

Here's an example where all of the cloud defaults have been overridden to use known options within my OpenStack Cloud environment.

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

![image](https://github.com/rackerlabs/genestack/assets/2066292/7fdff10b-f147-425b-88a6-9689e53f30f6)

* The first three nodes within the build playbook will be assumed as controllers
* The last three nodes will be assumed to be storage nodes with 3 volumes attached to them each
* All other nodes will be assumed to be compute nodes.

### Running the deployment

The lab deployment playbook will build an environment suitable for running Genestack, however, it does not by itself run the full deployment. Once your resources are online, you can login to the "launcher" node and begin running the deployment. To make things fairly simple, the working development directory will be sync'd to the launcher node, along with keys and your generated inventory.

> If you're wanting to inspect the generated inventory, you can find it in your home directory.

## Post Build

Once the environment is online, proceed to login to the environment and begin the deployment normally. You'll find the launch node has everything needed, in the places they belong, to get the environment online.

### Retrieve the kube config

Install the `kubectl` tool.

``` shell
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo mv kubectl /usr/local/bin/
sudo chmod +x /usr/local/bin/kubectl
```

Retrieve the kube config from our first controller.

> In the following example, X.X.X.X is expected to be the first controller.

> In the following example, ubuntu is the assumed user.

``` shell
mkdir -p ~/.kube
rsync -e "ssh -F ${HOME}/.ssh/openstack-flex-keypair.config" \
      --rsync-path="sudo rsync" \
      -avz ubuntu@X.X.X.X:/root/.kube/config "${HOME}/.kube/config"
```

Edit the kube config to point at the first controller.

``` shell
sed -i 's@server.*@server: https://X.X.X.X:6443@g' "${HOME}/.kube/config"
```
