# Overview

Being the core of the HomeControl project, the HomeControl-server acts as a service bus for the end to end design, connecting all other modules with the bundles as configured in the `config_bundles.json` file.

# Interfaces

![server-interfaces](https://github.com/robe16/HomeControl-documentation/blob/master/images/interfaces/img_interfaces_server-devices.jpg)
**Figure: HomeControl-server interfaces**

# Prerequisite python packages

The following python packages require installation on the target system:

* bottle: http://bottlepy.org/docs/dev/index.html
* requests: http://docs.python-requests.org/en/master/
* pyicloud: https://pypi.python.org/pypi/pyicloud