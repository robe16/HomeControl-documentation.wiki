#### TV Listings
- [ ] [SERVER] Allow for repeat of existing listing source items through +1 lookups.

#### Device: TiVo
- [ ] [WEB SERVER] TiVo GUI to include now-next and/or tv listing UI for changing channel.
- [x] [SERVER] Add new command for 'Input PIN' that will submit the PIN as a series of four numerical commands to the device.
- [x] [WEB SERVER] New command for 'Input PIN' that will request server to submit the PIN to the device.

#### Device LG TV
- [ ] [SERVER] Setup/config to include input (HDMI, VGA, etc.) and input device name
- [ ] [WEB SERVER] Use device config for inputs (HDMI, VGA, etc.) and have 'shortcut' buttons to change input.

#### Web UI general design
- [ ] [WEB SERVER] Include inactivity timer to redirect to home page.

#### Publish and subscribe pattern for 'cache' items (bundle config, users, etc.)
- [x] [SERVER] Create API to receive subscriptions for 'cache' information when updated.
- [ ] [SERVER] Create a process that will push the 'cache' information to systems that have subscribed for updates.
- [x] [WEB SERVER] Create API to receive published 'cache' items.
- [x] [WEB SERVER] Change request for 'cache' items to only run on startup and then pub/sub thereafter.

#### ~~Sunrise and Sunset~~
- [x] [SERVER] Add sunrise and sunset times to weather info bundle.
- [x] [WEB SERVER] Use sunrise and sunset times from server in HTML rendered GUI.
- [x] [MIRROR UI] Use sunrise and sunset times from server in HTML rendered GUI.

#### ~~News~~
- [x] [SERVER] Info-service to retrieve news articles from online sources.
- [x] [WEB SERVER] Use news articles from server in HTML rendered GUI.
- [x] [MIRROR UI] Use news articles from server in HTML rendered GUI.