Welcome to the foreman_salt wiki!

# Installation

Dependencies:
  - [Smart Proxy Plug-In](https://github.com/theforeman/smart_proxy_salt) configured on Salt Master

See [How_to_Install_a_Plugin](http://projects.theforeman.org/projects/foreman/wiki/How_to_Install_a_Plugin)
for how to install Foreman plugins

# Features

## Autosign

**Status**: :grinning: Complete

When a host with a Salt master defined requests a provisioning URL, we add the autosign record automatically.

When the build finishes or the host is deleted, the autosign record is deleted.

Upon host deletion, the salt key is deleted as well.

## Highstate

**Status**: :grinning: Complete

"Run Salt" button is on the hosts page to run state.highstate.

## Run other commands

**Status**: :frowning: Not Done

Support running additional commands on hosts or groups of host

## Reports & Facts

**Status**: :frowning: Not Done

Salt supports returners which provide an alternate path for clients to send their results.  This could be used to bring the reports and facts (grains) into Foreman.

Docs:
  - http://docs.saltstack.com/en/latest/ref/returners/index.html

A default returner can be specified using ext_job_cache:
  - http://docs.saltstack.com/en/latest/ref/configuration/master.html#ext-job-cache

The idea is for clients to send their reports to the salt smart proxy via REST, to a url such as `/salt/returner/:host`, but there's a few problems to overcome:

- Authenticating clients, should we sign the results w/ the minion's key?
- Bypassing Foreman Smart Proxy auth for /salt/returner URL.

## External Node Classifier

**Status**: :frowning: Not Done

http://docs.saltstack.com/en/latest/ref/tops/all/salt.tops.ext_nodes.html
