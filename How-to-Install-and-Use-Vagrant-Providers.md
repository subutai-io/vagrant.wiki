You can launch your own peers through Subutai virtual machines using Vagrant, a tool for running virtual machines on different hypervisors. This guide shows you how to install and use Vagrant providers, presuming that you have configured the hypervisor of your choice and installed the [Vagrant Subutai plugin](https://github.com/subutai-io/vagrant). If you have not installed this plugin, see Vagrant Subutai Plugin. Some hypervisors may require additional configuration, which is outside the scope of this guide. 

Subutai has built Vagrant boxes, available on the Vagrant Cloud, for the following Vagrant providers:


| Vagrant provider (supported versions/editions) | | | Supported OS |
| --- | --- | --- | ----------- |
|  | Linux | Mac | Windows |
| VirtualBox (5.1.0 or higher) | ✅ | ✅ | ✅ |
| Libvirt | ✅ |  |  |
| Hyper-V (8.1 or higher) |  |  | ✅ |
| VMware Workstation (regular and Pro) | ✅ |  | ✅ |
| VMware Fusion (regular and Pro) |  | ✅ |  |
| Parallels Desktop (10 or higher; only Pro and Business editions) |  | ✅ |  |

You can choose from two boxes for each supported Vagrant provider. The boxes use a different Linux OS flavor for the guest virtual machine OS.

* Debian 9.x (Stretch) https://app.vagrantup.com/subutai/boxes/stretch
* Ubuntu 16.04 (Xenial) https://app.vagrantup.com/subutai/boxes/xenial  

Libvirt
Between Libvirt's QEMU and KVM hypervisors with remote management capabilities, the Vagrant Subutai plugin currently supports only the local KVM hypervisor.

Note: Vagrantfile modifications can be made to create remote KVM-based virtual machines, but that is beyond the scope of this guide.

To install and use the provider, on Linux variants only:

  1. Install the KVM hypervisor on your local machine.
* For instructions on Ubuntu, visit their [wiki](https://help.ubuntu.com/community/KVM/Installation) site.
* For instructions on Debian, visit their [wiki](https://wiki.debian.org/KVM) site. 

2. Install the Vagrant Libvirt Provider plugin.

    `vagrant plugin install vagrant-libvirt`

     For detailed instructions, see the documentation [here](https://github.com/vagrant-libvirt/vagrant-libvirt).

   Install the Vagrant Subutai plugin.

     `vagrant plugin install vagrant-subutai`

     For detailed instructions, see the documentation [here](https://github.com/subutai-io/vagrant).

3. Launch a Subutai Peer using the Stretch box for the Libvirt provider.

    `vagrant init subutai/stretch`

    `vagrant up --provider libvirt`


