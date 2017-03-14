Auxilo II is designed to be easily expandable. Therefore it has simple plugin interfaces to integrate 3rd party devices or services.

There are two plugin types:

1. **Protocol plugin** - handles communication protocol with device.
2. **Communication plugin** - handles connection to the device.

These protocol plugins are meant to be used in series. In other words the same protocol can be used over different communication (i.e. TCP can be changed to UDP). Usual benefit of separate communication plugin is that user doesn't have to implement TCP-communication over and over again for every device but he or she can use ready implementation through simple general interface.

There are two plugin interfaces:
1. **CoreToProt** - between core and protocol plugin.
2. **ProtToCom** - between protocol and communication plugin.

Plugins are related to each other as follows:

_Interface instance_ **<--CoreToProt-->** _Protocol plugin_ **<--ProtToCom-->** _Communication plugin_ **<--link-->** _3rd party device_

1. [Implementing a protocol plugin](https://github.com/coder4803/auxilo2/wiki/Implementing-a-protocol-plugin)
2. Implementing a communication plugin