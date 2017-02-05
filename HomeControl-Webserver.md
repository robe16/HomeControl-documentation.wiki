# Overview

The HTML user interface of the HomeControl project. The HomeControl-webserver is defaulted to run locally to the HomeControl-server (same Raspberry Pi) and presents APIs over the local network. HTML pages are created on demand using information from HomeControl-server and commands to devices, etc. are relayed to HomeControl-server for action.

<kbd>![Home Screen](https://github.com/robe16/HomeControl-documentation/blob/master/images/screenshots/webserver/img_screenshot_webserver_desktop_generic_home.png)</kbd>
**Figure: HomeControl-webserver user interface - Home screen**

# Interfaces

![server-interfaces](https://github.com/robe16/HomeControl-documentation/blob/master/images/interfaces/img_interfaces_webserver-server.jpg)
**Figure: HomeControl-webserver interfaces (including links to HomeControl-server)**

# Prerequisite python packages

The following python packages require installation on the target system:

* bottle: http://bottlepy.org/docs/dev/index.html
* requests: http://docs.python-requests.org/en/master/