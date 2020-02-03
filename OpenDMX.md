OpenDMX can be used using the `PLDeviceOpenDMX` class  

It can be initialized using `PlanktonLighting::PLDeviceOpenDMX::initDevice("[Device Number] [Frequency]");`

There is currently nothing implemented using sendMsg.

The Enttec Pro and Enttec Pro Mk2 have the identifier `opendmx` in `PLDevices`, but compatible devices will be flagged as `ftdi`.