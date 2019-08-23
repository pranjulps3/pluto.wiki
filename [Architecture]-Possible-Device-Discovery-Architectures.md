# Device Discovery requirements

**NOTE:** Two devices who want to communicate and share streams or chunks of data need to be on the same network to do so. This is for security purposes only and additional private networks only checks can also be imposed.

Device discovery means two (or more in future) should be able to connect and be discoverable to each other when on same network with proper security mechanisms in place. The auto connect feature should also be provided if enabled if they happen to be on the same network and have the applications running (in background/foreground). As of now I am thinking of having a key exchange as a part of connection success which will be used for future communication. 
After some brainstorming I have two primary ways we can have this discovery and connection architecture. 

##  Server Client Handshake

This architecture requires presence of a server and client configuration between the two devices. One of the devices when running will expose an endpoint on the local network with some proprietary configurations which make it distinctly identifiable from other applications on the network. This will allow the other device (client) to scan the network and search for all the available devices with PLUTO server running. Now the client can display the available devices (servers) for connection and allow the user to choose a device to connect to. Now the handshake protocol similar to TCP handshake can be performed along with a simple communication key exchange facilitated by the server device. Now with the connection in place the devices can stream data between the devices.

![Client server architecture diagram](http://tiny.cc/si1lbz)

##  Online Broker configuration

This architecture needs a central broker server to facilitate connection between devices. The broker server will have a account management service which will keep track of all the devices connected to the account. All devices registered on the broker server will send their network metadata, device metadata and device connection information to the broker server on every change of network event. The network metadata will be used to identify whether two devices are on the same network or not (It's not completely deterministic as per my knowledge). The user will see all other devices on his network and chose the one to connect to. The device connection information along with device metadata and network metadata will be shared between devices so that they can establish a secure connection. The key exchange can be done through the broker server itself.

![Online Broker configuration diagram](http://tiny.cc/1g2lbz)