Welcome to the foreman_salt wiki!

# Installation

Dependencies:
  - [Smart Proxy Plug-In](https://github.com/theforeman/smart_proxy_salt) configured on Salt Master

See [How_to_Install_a_Plugin](http://projects.theforeman.org/projects/foreman/wiki/How_to_Install_a_Plugin)
for how to install Foreman plugins

# Features

## Provisioning

Hosts assigned a Salt Master will provision and register as minions automatically.  The default Foreman templates support this.

## Key Management

**Status**: :grinning: Complete

### Autosign

Foreman manages the lifecycle of a salt minion's keys.  When the minion provisions, the autosign record will be added automatically, and when the build finishes it is removed.

### Key Management

Upon host deletion or rebuilding, the existing key is deleted.  Additionally, a full management UI for Salt Keys is available in Foreman under Infrastructure / Smart proxies, and select 'Salt Keys' from the button menu on the Salt Master.

## Highstate

**Status**: :grinning: Complete

"Run Salt" button is on the hosts page to run state.highstate.

## Run other commands

**Status**: :frowning: Not Done

Support running additional commands on hosts or groups of host

## Reports & Facts

**Status**: :grin: In Progress

A basic PoC for grains -> facts uploading is available. 

Salt supports returners which provide an alternate path for clients to send their results.  This could be used to bring the reports and facts (grains) into Foreman.

Docs:
  - http://docs.saltstack.com/en/latest/ref/returners/index.html

A default returner can be specified using ext_job_cache:
  - http://docs.saltstack.com/en/latest/ref/configuration/master.html#ext-job-cache

The idea is for clients to send their reports to the salt smart proxy via REST, to a url such as `/salt/returner/:host`, but there's a few problems to overcome:

- Authenticating clients - sign the results w/ the minion's key?
- Bypassing Foreman Smart Proxy auth for /salt/returner URL, or providing some other middleware betwen Salt minion and the Smart Proxy

## External Node Classifier

**Status**: :frowning: Not Done

http://docs.saltstack.com/en/latest/ref/tops/all/salt.tops.ext_nodes.html
