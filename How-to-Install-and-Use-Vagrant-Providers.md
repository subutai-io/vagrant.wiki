You can launch your own peers through Subutai virtual machines using Vagrant, a tool for running virtual machines on different hypervisors. This guide shows you how to install and use Vagrant providers, presuming that you have configured the hypervisor of your choice and installed the [Vagrant Subutai plugin](https://github.com/subutai-io/vagrant). If you have not installed this plugin, see Vagrant Subutai Plugin. Some hypervisors may require additional configuration, which is outside the scope of this guide. 

Subutai has built Vagrant boxes, available on the Vagrant Cloud, for the following Vagrant providers:


| Box | Description |
| --- | ----------- |
| subutai/stretch | This creates a VM based on Debian 9.x. (Recommended) | 
| subutai/xenial | This creates a VM based on Ubuntu Server 16.04.3. |