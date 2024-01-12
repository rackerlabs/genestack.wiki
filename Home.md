# Welcome to the Genestack Wiki

Welcome to the Genestack wiki! The following documents will breakdown a full end-to-end deployment and highlight how we can run a hybrid cloud environment, simply.

## Getting Started

Before you can do anything we need to get the code. Because we've sold our soul to the submodule devil, you're going to need to recursively clone the repo into your location.

> Throughout the all our documentation and examples the genestack code base will be assumed to be in `/opt`.

``` shell
git clone --recurse-submodules -j4 https://github.com/rackerlabs/genestack /opt/genestack
```

## Basic Setup

Install some base packages that will be needed in our environment.

``` shell
apt update
apt install jq make python3-venv -y
```


## Create a Working virtual environment

The basic setup is using venv, make sure you have the required packages installed to facilitate that need.

``` shell
export LC_ALL=C.UTF-8
mkdir ~/.venvs
python3 -m venv ~/.venvs/kubespray
~/.venvs/kubespray/bin/pip install pip  --upgrade
source ~/.venvs/kubespray/bin/activate
pip install -r /opt/genestack/submodules/kubespray/requirements.txt
```

### Optional - Link the `openstack-flex` inventory into the `kubespray` submodule

The inventory defaults are in the root of this repo and can be symlinked into your kubspray environment. The inventory and group variable examples are used to deploy Kubespray which is the foundation of our Kubernetes environment. This is not needed if you have provided Kubernetes through other means.

``` shell
cd /opt/genestack/submodules/kubespray/inventory
ln -s /opt/genestack/openstack-flex
```

## Build The OpenStack-Helm Charts

> To build helm charts you're going to need `helm`. If you don't have that installed on your local system run the install following the [upstream guide](https://helm.sh/docs/intro/install) for other OS outside Ubuntu:

``` shell
curl https://baltocdn.com/helm/signing.asc | gpg --dearmor | sudo tee /usr/share/keyrings/helm.gpg > /dev/null
sudo apt-get install apt-transport-https --yes
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/helm.gpg] https://baltocdn.com/helm/stable/debian/ all main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
sudo apt update
sudo apt install helm
```

Assuming the code is in the place you will run the deployment from, and execute `kubectl`, run the following commands to build the helm charts in place.

> These commands will build everything OSH provides. However, if you don't need everything under the sun you could also build charts as needed.

``` shell
# Export OSH variables
export CONTAINER_DISTRO_NAME=ubuntu
export CONTAINER_DISTRO_VERSION=jammy
export OPENSTACK_RELEASE=2023.1
export OSH_DEPLOY_MULTINODE=True

# Run make for everything.
cd /opt/genestack/submodules/openstack-helm
make all

cd /opt/genestack/submodules/openstack-helm-infra
make all
```