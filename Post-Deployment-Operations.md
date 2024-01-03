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

#### Create a users group

Groups are useful when assigning special roles or permissions to lots of users.

``` shell
kubectl --namespace openstack exec -ti openstack-admin-client -- openstack group create --domain rackspace_cloud_domain rackspace_users
```

#### Create the mapping for our identity provider

You're also welcome to generate your own mapping to suit your needs; however, if you want to use the example mapping (which is suitable for production) you can.

``` json
[
    {
        "local": [
            {
                "user": {
                    "name": "{0}",
                    "email": "{1}"
                }
            },
            {
                "projects": [
                    {
                        "name": "{2}_Flex",
                        "roles": [
                            {
                                "name": "member"
                            }
                        ]
                    }
                ]
            },
            {
                "group": {
                    "name": "rackspace_users",
                    "domain": {
                        "name": "rackspace_cloud_domain"
                    }
                }
            }
        ],
        "remote": [
            {
                "type": "RXT_UserName"
            },
            {
                "type": "RXT_Email"
            },
            {
                "type": "RXT_TenantName"
            }
        ]
    }
]
```

> Save the mapping to a local file before uploading it to keystone. In the examples, the mapping is stored at `/tmp/mapping.json`.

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

### Get Ubuntu

#### Ubuntu 22.04 (Jammy)

``` shell
kubectl --namespace openstack exec -ti openstack-admin-client -- curl -o /tmp/img.qcow2 -iL --retry 0 https://cloud-images.ubuntu.com/jammy/current/jammy-server-cloudimg-amd64.img
kubectl --namespace openstack exec -ti openstack-admin-client -- openstack image create \
                       --progress \
                       --disk-format qcow2 \
                       --container-format bare \
                       --public \
                       --file /tmp/img.qcow2 \
                       --property hw_scsi_model=virtio-scsi \
                       --property hw_disk_bus=scsi \
                       --property hw_vif_multiqueue_enabled=true \
                       --property hw_qemu_guest_agent=yes \
                       --property hypervisor_type=kvm \
                       --property img_config_drive=optional \
                       --property hw_machine_type=q35 \
                       --property hw_firmware_type=uefi \
                       --property os_require_quiesce=yes \
                       --property os_type=linux \
                       --property os_admin_user=ubuntu \
                       --property os_distro=ubuntu \
                       --property os_version=22.04 \
                       Ubuntu-22.04
```

#### Ubuntu 20.04 (Focal)

``` shell
kubectl --namespace openstack exec -ti openstack-admin-client -- curl -o /tmp/img.qcow2 -iL --retry 0 https://cloud-images.ubuntu.com/focal/current/focal-server-cloudimg-amd64.img
kubectl --namespace openstack exec -ti openstack-admin-client -- openstack image create \
                       --progress \
                       --disk-format qcow2 \
                       --container-format bare \
                       --public \
                       --file /tmp/img.qcow2 \
                       --property hw_scsi_model=virtio-scsi \
                       --property hw_disk_bus=scsi \
                       --property hw_vif_multiqueue_enabled=true \
                       --property hw_qemu_guest_agent=yes \
                       --property hypervisor_type=kvm \
                       --property img_config_drive=optional \
                       --property hw_machine_type=q35 \
                       --property hw_firmware_type=uefi \
                       --property os_require_quiesce=yes \
                       --property os_type=linux \
                       --property os_admin_user=ubuntu \
                       --property os_distro=ubuntu \
                       --property os_version=20.04 \
                       Ubuntu-20.04
```

### Get Debian

#### Debian 12

``` shell
kubectl --namespace openstack exec -ti openstack-admin-client -- curl -o /tmp/img.qcow2 -iL --retry 0 https://cloud.debian.org/cdimage/cloud/bookworm/latest/debian-12-genericcloud-amd64.qcow2
kubectl --namespace openstack exec -ti openstack-admin-client -- openstack image create \
                       --progress \
                       --disk-format qcow2 \
                       --container-format bare \
                       --public \
                       --file /tmp/img.qcow2 \
                       --property hw_scsi_model=virtio-scsi \
                       --property hw_disk_bus=scsi \
                       --property hw_vif_multiqueue_enabled=true \
                       --property hw_qemu_guest_agent=yes \
                       --property hypervisor_type=kvm \
                       --property img_config_drive=optional \
                       --property hw_machine_type=q35 \
                       --property hw_firmware_type=uefi \
                       --property os_require_quiesce=yes \
                       --property os_type=linux \
                       --property os_admin_user=debian \
                       --property os_distro=debian \
                       --property os_version=12 \
                       Debian-12
```

#### Debian 11

``` shell
kubectl --namespace openstack exec -ti openstack-admin-client -- curl -o /tmp/img.qcow2 -iL --retry 0 https://cloud.debian.org/cdimage/cloud/bullseye/latest/debian-11-genericcloud-amd64.qcow2
kubectl --namespace openstack exec -ti openstack-admin-client -- openstack image create \
                       --progress \
                       --disk-format qcow2 \
                       --container-format bare \
                       --public \
                       --file /tmp/img.qcow2 \
                       --property hw_scsi_model=virtio-scsi \
                       --property hw_disk_bus=scsi \
                       --property hw_vif_multiqueue_enabled=true \
                       --property hw_qemu_guest_agent=yes \
                       --property hypervisor_type=kvm \
                       --property img_config_drive=optional \
                       --property hw_machine_type=q35 \
                       --property hw_firmware_type=uefi \
                       --property os_require_quiesce=yes \
                       --property os_type=linux \
                       --property os_admin_user=debian \
                       --property os_distro=debian \
                       --property os_version=11 \
                       Debian-11
```

### Get CentOS

#### Centos Stream 9

``` shell
kubectl --namespace openstack exec -ti openstack-admin-client -- curl -o /tmp/img.qcow2 -iL --retry 0 http://cloud.centos.org/centos/9-stream/x86_64/images/CentOS-Stream-GenericCloud-9-latest.x86_64.qcow2
kubectl --namespace openstack exec -ti openstack-admin-client -- openstack image create \
                       --progress \
                       --disk-format qcow2 \
                       --container-format bare \
                       --public \
                       --file /tmp/img.qcow2 \
                       --property hw_scsi_model=virtio-scsi \
                       --property hw_disk_bus=scsi \
                       --property hw_vif_multiqueue_enabled=true \
                       --property hw_qemu_guest_agent=yes \
                       --property hypervisor_type=kvm \
                       --property img_config_drive=optional \
                       --property hw_machine_type=q35 \
                       --property hw_firmware_type=uefi \
                       --property os_require_quiesce=yes \
                       --property os_type=linux \
                       --property os_admin_user=centos \
                       --property os_distro=centos \
                       --property os_version=9 \
                       CentOS-Stream-9
```

#### Centos Stream 8

``` shell
kubectl --namespace openstack exec -ti openstack-admin-client -- curl -o /tmp/img.qcow2 -iL --retry 0 http://cloud.centos.org/centos/8-stream/x86_64/images/CentOS-Stream-GenericCloud-8-latest.x86_64.qcow2
kubectl --namespace openstack exec -ti openstack-admin-client -- openstack image create \
                       --progress \
                       --disk-format qcow2 \
                       --container-format bare \
                       --public \
                       --file /tmp/img.qcow2 \
                       --property hw_scsi_model=virtio-scsi \
                       --property hw_disk_bus=scsi \
                       --property hw_vif_multiqueue_enabled=true \
                       --property hw_qemu_guest_agent=yes \
                       --property hypervisor_type=kvm \
                       --property img_config_drive=optional \
                       --property hw_machine_type=q35 \
                       --property hw_firmware_type=uefi \
                       --property os_require_quiesce=yes \
                       --property os_type=linux \
                       --property os_admin_user=centos \
                       --property os_distro=centos \
                       --property os_version=8 \
                       CentOS-Stream-8
```

### Get openSUSE Leap

#### Leap 15

``` shell
kubectl --namespace openstack exec -ti openstack-admin-client -- curl -o /tmp/img.qcow2 -iL --retry 0 https://download.opensuse.org/distribution/leap/15.5/appliances/openSUSE-Leap-15.5-Minimal-VM.x86_64-kvm-and-xen.qcow2
kubectl --namespace openstack exec -ti openstack-admin-client -- openstack image create \
                       --progress \
                       --disk-format qcow2 \
                       --container-format bare \
                       --public \
                       --file /tmp/img.qcow2 \
                       --property hw_scsi_model=virtio-scsi \
                       --property hw_disk_bus=scsi \
                       --property hw_vif_multiqueue_enabled=true \
                       --property hw_qemu_guest_agent=yes \
                       --property hypervisor_type=kvm \
                       --property img_config_drive=optional \
                       --property hw_machine_type=q35 \
                       --property hw_firmware_type=uefi \
                       --property os_require_quiesce=yes \
                       --property os_type=linux \
                       --property os_admin_user=opensuse \
                       --property os_distro=opensuse \
                       --property os_version=15 \
                       openSUSE-Leap-15
```
 
## Create Shared Provider Networks

## Add Octavia Roles to our groups / users

Before users can "use" octavia they'll need to have been given a role. In the following example we're assigning the role `load-balancer_member` to the group `rackspace_users` and ensuring that the role is inherited.

``` shell
kubectl --namespace openstack exec -ti openstack-admin-client -- openstack role add --domain rackspace_cloud_domain --group-domain rackspace_cloud_domain --group rackspace_users load-balancer_member
```

> You can validate that the role has been assigned to the group and domain using the `openstack role assignment list`