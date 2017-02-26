# Overview

A web interface in HTML that updates via Javascript within a web browser. White on black interface to be displayed on a screen mounted behind a [[one-way mirror|https://en.wikipedia.org/wiki/One-way_mirror]].

Inspiration taken from [[Magic Mirror|https://magicmirror.builders/]].

# Interfaces

![server-interfaces](https://github.com/robe16/HomeControl-documentation/blob/master/images/interfaces/img_interfaces_mirrorui-server.jpg)
**Figure: HomeControl-mirrorUI interfaces to HomeControl-server**

# Customisation

### Main screen

In order to customise the modules and their respective locations on the rendered page, the following section of the [[main.html|https://github.com/robe16/HomeControl-mirrorUI/blob/master/main.html]] should be updated accordingly.

```javascript
window.onload=function() {
    startClock('top-left');
    startWeather('top-right');
    startNews('bottom-left');
}
```

### News module

A rudimentary configuration has ben put in place for the news sources. To change this, add to the array the id of the news source(s) required from the https://newsapi.org/sources website. Example shown below:

```javascript
var sources = new Array("bbc-news")
var sources = new Array("bbc-news", "associated-press")
var sources = new Array("new-scientist", "the-verge", "national-geographic")
```