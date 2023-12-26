
## Get the code

Because we've sold our soul to the submodule devil you're going to need to recursively clone the repo.

``` shell
git clone --recurse-submodules -j4 https://github.com/cloudnull/genestack /opt/genestack
```


## Basic Setup

Install some base packages needed by OSH

``` shell
apt update
apt install jq make python3-venv -y
```

The basic setup is using venv, make sure you have the required packages installed to facilitate that need.

``` shell
export LC_ALL=C.UTF-8
mkdir ~/.venvs
python3 -m venv ~/.venvs/kubespray
.venvs/kubespray/bin/pip install pip  --upgrade
source ~/.venvs/kubespray/bin/activate
pip install -r /opt/genestack/submodules/kubespray/requirements.txt
```

The inventory defaults are in the root of this repo and can be symlinked into your kubspray environment.

``` shell
cd /opt/genestack/submodules/kubespray/inventory
ln -s /opt/genestack/openstack-flex
```