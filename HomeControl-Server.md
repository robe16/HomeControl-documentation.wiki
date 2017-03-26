# Overview

Being the core of the HomeControl project, the HomeControl-server acts as a service bus for the end to end design, connecting all other modules with the bundles as configured in the `config_bundles.json` file.

# Components and Terminology
In keeping with established, the HomeControl project is currently being developed to adopt the same base components and principles used within the [[OpenHAB project|https://www.openhab.org/]]. The following is adopted from the [[OpenHAB website|http://docs.openhab.org/configuration/index.html]]:

* Bindings - The numerous Add-ons to communicate with your devices
* Things - Your devices represented in HomeControl
* Items - properties and capabilities of your Things
* Groups - collections or categories containing Items
* Persistence - Services to store data over time

Note: legacy code is being updated to reflect the new principle being adopted.

# Interfaces

![server-interfaces](https://github.com/robe16/HomeControl-documentation/blob/master/images/interfaces/img_interfaces_server-devices.jpg)
**Figure: HomeControl-server interfaces**

# Internal Components/Class View

![server-components-bundles](https://github.com/robe16/HomeControl-documentation/blob/master/images/inner-components/img_inner-components_server-devices.jpg)
**Figure: HomeControl-server class interactions relating to bundles (devices and info services)**

# Prerequisite python packages

The following python packages require installation on the target system:

* bottle: http://bottlepy.org/docs/dev/index.html
* requests: http://docs.python-requests.org/en/master/
* pyicloud: https://pypi.python.org/pypi/pyicloud