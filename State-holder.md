State holder takes care of storing all states of the whole system. These states can be read and edited by other components (e.g. signal handler and interface). Below are few examples of possible states:

* Kitchen light is on
* Temperature of living room
* Number of residents in a room

# Architecture
...Architecture diagram goes here...

...Description goes here...

# Messages
## Input
State holder listens for following messages (Name of group name constant is in brackets).
* [SetStateMessage](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/setstatemessage.h) ([SET_STATE_GROUP](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/message.h#L25))
* [RequestStateMessage](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/requeststatemessage.h) ([REQUEST_STATE_GROUP](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/message.h#L32))
* [ConfResponseMessage](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/confresponsemessage.h) ([CONF_RESPONSE_GROUP](https://github.com/coder4803/auxilo2/blob/master/source/core/stateholder/stateholder.h#L83))

## Output
State holder sends following messages
* [SetStateAckMessage](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/setstateackmessage.h)
* [StateResponseMessage](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/stateresponsemessage.h)

# Configuration
## General parameters
There is one general parmeter that can be used to configure State holder. Parameter is defined in _coreconfig.xml_ which is managed by Configuration handler.

* **confPath** - Defines location of state configuration file.
  * Type: String
  * Default value: ../parameters/stateholder.xml

## State configurations
All system states are defined in stateholder.xml file (name can be changed in coreconfig.xml). Below is an example of stateholder.xml.
```
<stateholder>
  <state name="bedroom.light" type="boolean" persisted="true">
    <default>false</default>
    <device label="state" updateInterval="3">bedroom_light</device>
    <device label="bedroom.light" updateInterval="3">webui</device>
  </state>
  <state name="bedroom.temperature" type="integer">
    <default>42</default>
    <device label="temperature" updateInterval="30">thermostat</device>
  </state>
</stateholder>
```

All states must be defined inside stateholder element. Below is detailed description about elements and attributes.

### State element
Each _state_ element defines one state. Mandatory parameters are defined in table below.

Attribute | Type | Possible values | Description
--- | --- | --- | ---
name | String | | Defines state name. This is used by scripts and devices when referring to this state.
type | String | see state types | Defines state type. State type defines what kind of values state can store.

State element can also have following optional attributes.

Attribute | Type | Possible values | Description
--- | --- | --- | ---
persisted | boolean | true / false | Defines if value should be written on disk so it is stored also over reboot. Default value is false.

### Device element
Every state element can contain one or more device elements. Device element is used to link state to physical device state. There must be one device element for each physical device.

Device element must contain following attributes.

Attribute | Type | Possible values | Description
--- | --- | --- | ---
label | String | | Defines state name on physical device. In future, this attribute will be optional and state name is used as default value.

Device element can contain also following optional attributes.

Attribute | Type | Possible values | Description
--- | --- | --- | ---
updateInterval | Integer | | Defines how often physical device state is tried to update if state change is not acknowledged.

### Other elements
State element can contain also other elements depending on state type. See **State types** for more info.

## State types
This section describes different state types in detail.

### boolean

### integer