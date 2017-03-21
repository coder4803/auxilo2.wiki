Auxilo II is designed to be easily expandable. Therefore it has simple plugin interfaces to integrate 3rd party devices or services.

There are two plugin types:

1. **Protocol plugin** - handles communication protocol with device.
2. **Communication plugin** - handles connection to the device.

These protocol plugins are meant to be used in series. In other words the same protocol can be used over different communication (i.e. TCP can be changed to UDP). Usual benefit of separate communication plugin is that user doesn't have to implement TCP-communication over and over again for every device but he or she can use ready implementation through simple general interface.

Chain from Auxilo core to 3rd party device is as follows:

_Auxilo Core_ <-> _Interface instance_ <-> **Protocol plugin** <-> **Communication plugin** <-> _3rd party device_

1. [Implementing a protocol plugin](https://github.com/coder4803/auxilo2/wiki/Implementing-a-protocol-plugin)
2. [Implementing a communication plugin](https://github.com/coder4803/auxilo2/wiki/Implementing-a-communication-plugin)