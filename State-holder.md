State holder takes care of storing all states of the whole system. These states can be read and edited by other components (e.g. signal handler and interface). Below are few examples of possible states:

* Kitchen light is on
* Temperature of living room
* Number of residents in a room

Requirement for storing states into a centralized place derives from the fact that some devices may not always be online. States can not be updated to the device while it is offline. Therefore all states are first updated and stored to the state holder which takes care of sending them to actual device(s) once they appear online.

State holder supports persisting states to database. This way values are stored if system is restarted (or if it crashes for some reason). Note that not all states are worth of persisting.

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
State holder sends following messages:
* [SetStateAckMessage](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/setstateackmessage.h)
* [StateResponseMessage](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/stateresponsemessage.h)

# Configuration
## General parameters
There is one general parameter that can be used to configure State holder. Parameter is defined in _coreconfig.xml_ which is managed by Configuration handler.

* **confPath** - Defines location of state configuration file.
  * Type: string
  * Default value: "../parameters/stateholder.xml"

## State configurations
All system states are defined in stateholder.xml file (name can be changed in coreconfig.xml). Below is an example of stateholder.xml.
```
<stateholder>
  <state name="bedroom.light" type="boolean" persisted="true">
    <default>false</default>
    <device name="bedroom_light" label="state" updateInterval="3" />
    <device name="webui" updateInterval="2" />
  </state>
  <state name="bedroom.temperature" type="integer">
    <default>42</default>
    <device name="thermostat" label="temperature" updateInterval="30" />
    <signal name="temperatureCheck" />
  </state>
</stateholder>
```

All states must be defined inside stateholder element. Below is detailed description about elements and attributes.

### State element
Each _state_ element defines one state. Mandatory parameters are defined in table below.

Attribute | Type | Unit | Possible values | Description
--- | --- | --- | --- | ---
name | string | | | Defines state name. This is used by scripts and devices when referring to this state.
type | string | | See [state types](#state-types) | Defines state type. State type defines what kind of values state can store.

State element can also have following optional attributes.

Attribute | Type | Unit | Possible values | Description
--- | --- | --- | --- | ---
persisted | boolean | | true / false | Defines if value should be written on disk so it is stored also over reboot. Default value is false.

### Device element
Every state element can contain one or more device elements. Device element is used to link state to physical device state. There must be one device element for each physical device.

Device element must contain following attributes.

Attribute | Type | Unit | Possible values | Description
--- | --- | --- | --- | ---
name | string | | | Name of the device to link.

Device element can contain also following optional attributes.

Attribute | Type | Unit | Possible values | Description
--- | --- | --- | --- | ---
label | string | | | Defines state name on physical device. Default value is same as state name.
updateInterval | integer | s | | Defines how often physical device state is tried to update if state change is not acknowledged. Default value is 5.

### Signal element
State elements can contain also signal elements which can be used to run scripts when state value is changed. Signal is triggered when state value is set (whether the value changes or not). Emitted signal will have two parameters. First parameter is state's new value and second is it's value before set.

Signal element has one mandatory attribute which is described in table below.

Attribute | Type | Unit | Possible values | Description
--- | --- | --- | --- | ---
name | string | | | Name of the signal.

### Other elements
State element can also contain other elements depending on state type. See [state types](#state-types) for more info.

<a name="state-types"></a>
## State types
Right now there are only two state types but more will be coming. This section describes different state types in detail.

### Boolean
Boolean state can have two values: true or false. Default value can be set with default-element inside state element.
Example:
```
<state name="door.locked" type="boolean">
  <default>true</default>
</state>
```

### Integer
Integer state can contain any signed 64-bit whole number (-9,223,372,036,854,775,808 to 9,223,372,036,854,775,807). Default value can be set with default-element inside state element.
Example:
```
<state name="livingroom.brightness" type="integer">
  <default>300</default>
</state>
```

### Double
Double state can contain any decimal value between 2.2E-308 and 1.8E+308. Default value can be set with default-element inside state element.
Example:
```
<state name="livingroom.targetTemperature" type="double">
  <default>22.5</default>
</state>
```

# String
String state can contain any string. Default value can be set with default-element inside state element.
Example:
```
<state name="livingroom.goodMorningGreeting" type="double">
  <default>It's time to wake up!</default>
</state>
```

# Command line parameters
Possible command line parameters are defined in table below.

Name | Description | Example
--- | --- | ---
-v | Prints also all debug and warning messages. |
--server | Defines Message broker server address. Default address is local host (127.0.0.1). | --server 192.168.1.115
