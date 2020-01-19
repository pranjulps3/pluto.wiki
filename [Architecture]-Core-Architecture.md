# Core Module Architecture
The core module includes a set of core abstractions required for
- Establishing connection between two (or more in future) devices.
- Providing communication ground for the devices to exchange messages.
- Processing streams (Inbound/Outbound) with proper security wrapping.

So accordingly the core module is divided into 3 sub-modules for the above three abstractions 
- Connector
- Messages
- Stream Processor

**NOTE:** Each of the sub-modules are intended to be event driven and non-blocking when implemented.

## Connector
Connector will take care of establishing connection with device(s) and providing a secure channel for communication. This sub-module will provide
- Key exchange
- Auto-connecting
- ~~Connections discovery~~ 

The architecture for this is further discussed on ~~[Possible Device Discovery Architectures](https://github.com/pranjulps3/pluto/wiki/%5BArchitecture%5D-Possible-Device-Discovery-Architectures)~~ [Connector Architecture](https://github.com/pranjulps3/pluto/wiki/%5BArchitecture%5D-Connector-Architecture) wiki. 

**NOTE: The [Possible Device Discovery Architectures](https://github.com/pranjulps3/pluto/wiki/%5BArchitecture%5D-Possible-Device-Discovery-Architectures) is replaced by a more sophisticated connection mechanism which is talked about in [this wiki.](https://github.com/pranjulps3/pluto/wiki/%5BArchitecture%5D-Connector-Architecture)**

## Messages
Messages sub-module will provide message passing between devices for communication and action requests. This sub-module will primarily provide development abstractions for
- Sending messages
- Receiving messages
- Configuring message pipelines (Encryption/Decryption/Actions for Incoming/Outgoing messages)

## Stream Processor
Stream processor sub-module intends to provide a structure for PLUTO streams where generic data can be converted into a PLUTO stream that can be sent and received by PLUTO devices connected using a connector. The streams will handle
- Stream generation
- Stream consumption
- Stream processing (Encryption, Decryption, Encoding, Decoding etc)

There are a lot of things left to figure out like and a lot of the terms might not make sense later when implementing the same. This is still an unexplored part about which, at the time of writing this, I don't have any idea of. 

## Considerations
As this is far from final, there are some considerations with the current architecture as well. 
For security, Should we add another sub-module to core that provides encryption and decryption for streams and messages, stripping away the need for implementing it their own separate sub-modules. 


**NOTE:** The scopes are still very vague and not yet finalized. As of now the basic entities discovered for the sub-modules have been listed and may be subject to heavy changes in the future. This wiki is just an initial discussion starter to collect ideas and thoughts.
