Interface is a gateway between core and other components and devices. System can have one or more interface applications running. Each interface application can handle one or more connections to devices/components. Following picture tries to describe the idea.

... Picture goes here...

... Description goes here...

# Architecture

... Diagram goes here...

... Description goes here...

# Messages
## Input
Interface application listens for one group. Name of group name constant is in brackets.
* [ConfResponseMessage](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/confresponsemessage.h) ([INTERFACE_CONF_RESPONSE_GROUP](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/message.h#L67))

Each device listens for following groups. Group names have device name as a prefix. Name of group name constant is in brackets.
* [ConfResponseMessage](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/confresponsemessage.h) ([CONF_RESPONSE_POST_FIX](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/message.h))
* [StateResponseMessage](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/stateresponsemessage.h) ([STATE_RESPONSE_POST_FIX](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/message.h))
* [SignalMessage](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/signalmessage.h) ([SIGNAL_POST_FIX](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/message.h))
* [StateChangedMessage](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/statechangedmessage.h) ([STATE_CHANGED_POST_FIX](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/message.h))
* [SignalAckMessage](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/signalackmessage.h) ([SIGNAL_ACK_POST_FIX](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/message.h))
* [SetStateAckMessage](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/setstateackmessage.h) ([SET_STATE_ACK_POST_FIX](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/message.h))

## Output
Interface application sends following messages.
* [ConfRequestMessage](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/confrequestmessage.h)

Each device sends following messages.
* [ConfRequestMessage](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/confrequestmessage.h)
* [RequestStateMessage](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/requeststatemessage.h)
* [SetStateMessage](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/setstatemessage.h)
* [SignalMessage](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/signalmessage.h)
* [LogMessage](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/logmessage.h)

# Configuration
Each instance of interface application has own feature element in coreconfig.xml. Each feature element can contain one or more elements that each describes a device connection. Each device connection element must contain connection and protocol elements. Those elements contain parameters for actual connection and protocol. Below is an example.

```
<features>
  <feature name="mainstation">
    
    <webui>
      <connection>
        <parameter name="type" value="tcpserver" />
        <parameter name="localPort" value="5000" />
      </connection>
      <protocol>
        <parameter name="type" value="webui" />
      </protocol>
    </webui>

    <socket1>
      <connection>
        <parameter name="type" value="udp" />
        <parameter name="localPort" value="10000" />
        <parameter name="remotePort" value="10000" />
        <parameter name="remoteIpAddress" value="192.168.0.101" />
      </connection>
      <protocol>
        <parameter name="type" value="orvibosockets20" />
        <parameter name="mac" value="accf234bb366" />
        <parameter name="stateName" value="bedroom.light" />
        <parameter name="sendToggleSignal" value="true" />
      </protocol>
    </socket1>

  </feature>
</features>
```
Example defines parameters for one instance of interface application named _mainstation_. This instance handles two devices which are named _webui_ and _socket1_. Each device must contain _connection_ and _protocol_ elements that define protocol and connection used by the device. _Connection_ and _protocol_ elements must both contain at least parameter element named _type_ which defines _connection_ or _protocol_ type. Other required parameter elements depend on _protocol_ or _communication_ in use.

In the example _webui_ uses tcpserver connection type and listens for port 5000. It uses _protocol_ named _webui_. This protocol type doesn't require other parameters.

Socket1 uses UDP communication and listens packets sent to port 10000. It also defines that packets are sent to 10000@192.168.0.101. Socket1 is defined to use _protocol_ named _orvibosockets20_. Device's MAC address and two optional parameters are also defined.

# Command line parameters
In order to run interface application, name of the interface must be given with --feature flag. Name is used to request parameters from configuration manager so feature with that name must exist in coreconfig.xml. In example below name is set as _station1_.
```
./interface --feature station1
```

Table below describes all possible command line parameters.

Name | Description | Example
--- | --- | ---
-v | Prints also all debug and warning messages. |
--server | Defines Message broker server address. Default address is local host (127.0.0.1). | --server 192.168.1.115
--feature | Defines which configuration set is used from coreconfig.xml. | --feature station1