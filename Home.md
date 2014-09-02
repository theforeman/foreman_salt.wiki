# Installation

Both the Smart Proxy and the Foreman plug-in require Foreman 1.6.

See [How_to_Install_a_Plugin](http://theforeman.org/manuals/1.6/index.html#6.1InstallaPlugin)
for more info.

You will need to install the Smart Proxy Plug-In, `smart_proxy_salt`, as well as the Foreman plugn, `foreman_salt`.


## Smart Proxy

Install the Salt Smart Proxy package for your operating system (see install a plugin above).

The Salt smart proxy needs to run on the same server as your Salt master, and the foreman-proxy user needs to be able to run the 'salt' and 'salt-key' commands via sudo.  You'll need to add something like this to /etc/sudoers:

    Cmnd_Alias SALT = /usr/bin/salt, /usr/bin/salt-key
    foreman-proxy ALL = NOPASSWD: SALT

Next, configure Salt to use the Foreman external node classifier, edit `/etc/salt/master` and add:

    master_tops:
      ext_nodes: /usr/bin/foreman-node

While in /etc/salt/master, also enable the autosign file, which the smart proxy will manage:

    autosign_file: /etc/salt/autosign.conf

Set group ownership to `foreman-proxy` and allow group writing:

    touch /etc/salt/autosign.conf
    chgrp foreman-proxy /etc/salt/autosign.conf
    chmod g+w /etc/salt/autosign.conf

You'll also need to copy `/etc/salt/foreman.yaml.example` to `/etc/salt/foreman.yaml`, and fill in the appropriate settings (if you're already using Puppet in Foreman, consult /etc/puppet/foreman.yaml or /etc/puppet/node.rb).

Make sure to restart the foreman-proxy service at this point.

## Foreman

Add the Smart Proxy to Foreman, and you should see it has the `Salt` feature.  When provisioning a new host, simply select the 'Salt master' from the dropdown.

# Features

## Provisioning

Hosts assigned a Salt Master will provision and register as minions automatically.  The default Foreman templates support this.  If you are installing on an existing Foreman installation, you may need to update your [templates to the latest](https://github.com/theforeman/foreman_templates).

Provisioning works as follows on a host with a salt master defined:

  - When the host requests it's template, foreman temporarily adds a record to Salt's autosign file
  - At the end of the provisioning process (e.g. kickstart %post)
       - salt-minion package is installed
       - `/etc/salt/minion` is configured
       - `salt-call --grains` is run in order to trigger key signing
  - When the host finishes the build, Foreman removes the autosign entry

## Node Classification

Foreman provides an interface for adding salt modules to either a Foreman host group or a host.  Salt will know to apply these modules through the external node classification feature (this is done in addition to top.sls).

In the example below, the inherited modules are coming from the host's host group, and you may add additional modules specifically to this new host:

![](https://bitbin.de/images/modules.png)

Note that Foreman parameters become pillars inside of Salt.

## Key Management

This plug-in provides a UI interface to both Salt Keys and the Autosign entries.  Navigate to the Smart Proxy's page, and click on 'Salt Keys' or 'Salt Autosign' next to 

### Autosign

Foreman manages the lifecycle of a salt minion's keys.  When the minion provisions, the autosign record will be added automatically, and when the build finishes it is removed.  You may also manually enter an autosign entry, for example, to support automatically signing an entire domain managed outside foreman (e.g. '*.example.com').

![](https://bitbin.de/images/autosign.png)

### Key Management

Foreman genreally manages the lifecycle of your salt keys for you, but it also provides an interface for managing keys.

![](https://bitbin.de/images/key_management.png)

## Highstate

"Run Salt" button on the hosts page will trigger a state.highstate run.

![](https://bitbin.de/images/runsalt.png)

## Grains

Currently, we will upload the cached grains to Foreman when an external node classifier is run (e.g. when running state.highstate).  You can view them in Foreman's Fact browser.  Structured facts are navigable by clicking on the name and drilling down in child values.

![](https://bitbin.de/images/grains.png)

# Help

If you find a bug, please file it in [Redmine](http://projects.theforeman.org/projects/salt/issues/new).  You can find us on freenode on #theforeman as well.

# Future Ideas

## Run other commands

**Status**: :frowning: Not Done

Support running additional commands on hosts or groups of host, maybe through some kind of command console


## Reports

**Status**: :grin: In Progress

Salt supports returners which provide an alternate path for clients to send their results.  This could be used to bring the reports and facts (grains) into Foreman. 

Docs:
  - http://docs.saltstack.com/en/latest/ref/returners/index.html

A default returner can be specified using ext_job_cache:
  - http://docs.saltstack.com/en/latest/ref/configuration/master.html#ext-job-cache

The idea is for clients to send their reports to the salt smart proxy via REST, to a url such as `/salt/returner/:host`, but there's a few problems to overcome:

- Authenticating clients - sign the results w/ the minion's key?
- Bypassing Foreman Smart Proxy auth for /salt/returner URL, or providing some other middleware betwen Salt minion and the Smart Proxy

The `node.rb` may be a place to retrieve reports and grains and upload them, because it has the advantage of being able to use both the Foreman proxy SSL infrastructure, and we let the Salt master handle authenticaiton of hosts.
