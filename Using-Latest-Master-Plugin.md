Download and Install Plugin
---------------------------

You first have to download and install the plugin:

**1. Download [here](https://cdn.subutai.io:8338/kurjun/rest/raw/download?id=cfdd6f8c-f4da-4f4e-a549-8f5140643cbb&token=5cd2fbc08b3c2d740abd660be332dcf42e04b81447af296bb474d49352db505e)**

**2. Install plugin:**

 `vagrant plugin install /path/downloaded/plugin`

Launching a Peer
----------------

This plugin works with the master branch boxes so you'll need to use those box names. 

* subutai/stretch-master
* subutai/xenial-master

You can use them with the following providers:

* virtualbox 
* libvirt
* vmware-desktop
* vmware-fusion
* parallels
* hyper-v

First initialize your Vagrantfile, then bring up the box for the default virtualbox provider:

```shell
vagrant init --minimal subutai/stretch-master
vagrant up
```

If you want to use another provider just add the provider switch like below for libvirt. Be aware that each provider requires its own installation and configuration in advance: 

```shell
vagrant init --minimal subutai/stretch-master
vagrant up --provider libvirt
```
