Configuration parameters can be used in multiple places. Values for them may be set in four different ways:

1. As **Smart Defaults**: default values for parameters based on the most common user use cases
2. As **Project Overrides**: overrides specified by projects in a `vagrant-subutai.yml` file (next to the Vagrantfile)
3. As **User Overrides**: overrides specified by users in a `vagrant-subutai.yml` file in the `$HOME/.vagrant-subutai` folder
4. As **Env Overrides**: overrides provided on the CLI when invoking Vagrant commands

Usage Examples
--------------

Here's what a `vagrant-subutai.yml` file might look like:

```yaml
SUBUTAI_PEER: false
SUBUTAI_ENV: 'dev'
ALLOW_INSECURE: true
DESIRED_CONSOLE_PORT: 19999
SUBUTAI_CPU: 4
SUBUTAI_RAM: 8192
DISK_SIZE: 100
```

Here's what an invocation of vagrant up might look like with environment overrides:

```console
SUBUTAI_RAM=768 SUBUTAI_PEER=false SUBUTAI_ENV=sysnet vagrant up --provider libvirt
```

Override Precedence
-------------------

All parameters have smart defaults. These are automatically set in a hash on startup. Next, if present, a `vagrant-subutai.yml` file is loaded from the project next to the Vagrantfile. Configuration parameters with non-null values override the smart defaults in the hash. Users can further override these values by specifying global overrides in their personal `$HOME/.vagrant-subutai/vagrant-subutai.yml` or by specifying per run overrides directly on the CLI when invoking the vagrant up command.

Configuration by `vagrant-subutai.yml` or from the CLI is great for automation, developers, testers and project contributor. It will most likely not be used by the most common users.

Some parameter values are only applied when performing the first `vagrant up` to build the machine. This is the case for parameters like the SUBUTAI_CPU, SUBUTAI_RAM, and SUBUTAI_ENV settings.  

Personal user settings can in `$HOME/.vagrant-subutai/vagrant-subutai.yml` override values used by all project's but command line run parameters override them. 

So the precedence to override from 'strongest' first to 'weaker' is as follows: 

1. CLI Run Overrides
2. Personal Global Overrides
3. Per Project Settings
4. Smart Defaults


<!--
PARENT_PATH: Guides
ORIGIN: github
-->
