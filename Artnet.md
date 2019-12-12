Artnet is implemented using the `PLArtnetDevice` class

It can be initialized using:  
`PlanktonLighting::PLDeviceArtnet::initDevice("[IP Address] [Port] [Physical] [Subnet] [Net] [Send Sequence]");`  
Default port for Artnet is: 6454

There is currently nothing implemented using sendMsg.

Artnet has the identifier `artnet` in `PLDevices`