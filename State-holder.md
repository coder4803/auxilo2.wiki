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
Below is a list of parameters that can be used to configure State holder. Parameters are defined _coreconfig.xml_ that is managed by Configuration handler.

...Table goes here...

## State configurations
