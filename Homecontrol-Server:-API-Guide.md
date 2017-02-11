## Server configuration requests

**GET** `/cache/setup`

Request data to get server and device configuration in json format.

**GET** `/cache/users`

Request data to get user configuration in json format.

**GET** `/cache/tvchannels`

Request data to get TV channel configuration in json format.


## Data requests

**GET** `data/device/{room_id}/{device_id}/{resource_requested}`

Request data for/from a particular device as requested by the {room_id} and {device_id} variables. {resource_requested} indicates the resource requested from the device.

**GET** `/data/account/{account_id}/{resource_requested}`

Request data for/from a particular account as requested by the {account_id} variable. {resource_requested} indicates the resource requested from the device.

**GET** `/data/info/{service}/{resource_requested}`

Request data for/from a particular information service as requested by the {service} variable. {resource_requested} indicates the resource requested from the device.


## Handle commands

**POST** `/command/device/{room_id}/{device_id}`

Submit commands to the server for relaying to the particular device as requested by the {room_id} and {device_id} variables.

**POST** `/command/account/{account_id}`

Submit commands to the server for relaying to the particular account as requested by the {account_id} variable.


## Image requests

**GET** `/img/{category}/{filename:re:.*\.png}`

Returns image as available in the the 'img' directory.