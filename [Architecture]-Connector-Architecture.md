# Connector Architecture
This wiki discusses about the new Connector module architecture in details. The connector module facilitates connection of two devices over the same network allowing for features such as 
 - Key Exchange (Encryption/Decryption)
 - Remember Connection

The connector establishes context during the initiation of any connection and then this context is used application wide by different modules to communicate with the other device. The specifics of the context are yet to be finalized.

## Connection Initiation
The Connection initiation process PC and mobile device will involve the PC preparing a connection meta data for its configurations on the current network along with some connection security data all bundled in QR code, which when scanned by the mobile device will send a connection request to the PC. Once the connection request is accepted from the PC, both devices establish the above described context regarding the connection and are ready to communicate with each other. This main step can be broken down into 3 major parts 
 - Create connection data QR
 - Scanning QR and making a connection request
 - Establish connection context to initialize connection

The auto connect or remember connection functionality is also to be supported by connector sub-module but is something to be looked into.
## Creating connection data QR
For creating connection data we first define the values the connection data will have. As of now I am keeping the data to the bare bones of what is required to establish a connection. This can be modified at later point of time.
 - IP of the host
 - Port for socket connection
 - Device name
 - Encryption key

As a QR code can hold up to 3Kb of data so encapsulating this information into QR codes should not be an issue. 
For generation of QR codes we can use multiple libraries based on java such as [zxing](https://github.com/zxing/zxing), [barcode4j](http://barcode4j.sourceforge.net/) etc. A JavaScript based library for the same is [qrcode.js](https://davidshimjs.github.io/qrcodejs/). 
## Scanning QR and making a Connection Request
For scanning the QR we can use android play services' native [barcode scanner API](https://android-developers.googleblog.com/2015/08/barcode-detection-in-google-play.html). Once the scanning is complete and we have the connection details for the other device, we can now send a simple socket connection request to the IP and port and wait for the connection to get accepted. 
## Establish connection context to initialize connection
Now the final part of the job is to create a connection context with the connection data on both sides having information about the network and the connected device for further reference and the socket instance for the communication. This context will be passed along to the communication handlers or stream handlers to communicate with the other device. With the end of this step the connector's job is complete. Re-connections are natively handled in most socket libraries. This part can be modified later if things don't work out the way intended in this wiki.
