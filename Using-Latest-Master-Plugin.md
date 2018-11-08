Download and Install Plugin
---------------------------

You first have to download and install the plugin:

**1. Download [here](https://ipfs.subutai.io/ipfs/QmawaSrbgCx4xhfMUm6M56StvtcA8DVvKfyrQZfe526WXL/vagrant-subutai-7.0.8.gem)**

**2. Install plugin:**

 `vagrant plugin install /path/downloaded/plugin`

Launching a Peer
----------------

This plugin works with the master branch boxes so you'll need to use those box names which have the `-master` suffix:

* subutai/stretch-master

You can use them with the following providers:

* virtualbox 
* libvirt
* vmware_desktop
* parallels
* hyperv

> **WARNING**: These boxes and the plugin will not use the `MASTER` staging environment by default. They will still use production, in which case they might malfunction. To use the `MASTER` staging environment you must make sure to set the SUBUTAI_ENV parameter to master. 

First initialize your Vagrantfile, then bring up the box for the default virtualbox provider:

```shell
vagrant init --minimal subutai/stretch-master
SUBUTAI_ENV=master vagrant up
```

If you want to use another provider just add the provider switch like below for libvirt. Be aware that each provider requires its own installation and configuration in advance: 

```shell
vagrant init --minimal subutai/stretch-master
SUBUTAI_ENV=master vagrant up --provider libvirt
```


Update box and plugin
---------------------
To update box, run:

    vagrant box update --box subutai/stretch-master --provider virtualbox

To update plugin, run:

    vagrant plugin update vagrant-subutai
