### To control your VMs using Multipass and virsh

```
# use the equivalent for your distribution
$ sudo apt install libvirt-daemon-system
Allow Multipass to use your local libvirt:

# connect the libvirt interface/plug
$ snap connect multipass:libvirt
You can then switch the driver

# you'll need to stop all the instances first
$ multipass stop --all

# and tell Multipass to use libvirt
$ sudo multipass set local.driver=libvirt

```
### Using virsh
After launching an instance, you can see it show up in virsh 

```
root@spvl-server1:/opt/kvm# multipass list
Name                    State             IPv4             Image
primary                 Running           192.168.122.77   Ubuntu 20.04 LTS
nonchalant-racer        Stopped           --               Ubuntu 18.04 LTS

root@spvl-server1:/opt/kvm# virsh list
 Id   Name      State
-------------------------
 1    primary   running

root@spvl-server1:/opt/kvm# virsh list --all
 Id   Name               State
-----------------------------------
 1    primary            running
 -    nonchalant-racer   shut off
```


### Switching back

To switch back to the default, use the qemu driver:
```
# stop all instances again
$ multipass stop --all

# and switch back to the qemu driver
$ sudo multipass set local.driver=qemu
```
