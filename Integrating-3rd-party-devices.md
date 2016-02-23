Auxilo II is designed to be easily expandable. Therefore it has simple plugin interfaces to integrate 3rd party devices or services.

There are two plugin types:

1. Protocol plugin which handles communication protocol with device.
2. Communication plugin which handles connection to the device.

These protocol plugins are meant to be used in series. In other words the same protocol can be used over different communication (i.e. TCP can be changed to UDP). Usual benefit of separate communication plugin is that user doesn't have to implement TCP-communication over and over again for every device but he can use ready implementation through simple interface.

There are two plugin interfaces (if1 and if2). Plugins are related to each other as follows:

Auxilo core <--if1--> Protocol plugin <--if2--> Communication plugin <--ifc--> 3rd device

1. [Implementing a protocol plugin](https://github.com/coder4803/auxilo2/wiki/Implementing-a-protocol-plugin)
2. Implementing a communication plugin