Protocol plugin has two interfaces. One is for communicating with Auxilo core and the other is for communicating with communication plugin.

- [Interface to Auxilo core](#interface-to-Auxilo-core)  
- [Interface to communication plugin](#interface-to-communication-plugin)

# Interface to Auxilo core

This chapter describes interface between protocol plugin and Auxilo core.

**Communication from protocol to core is done by emitting signals:**  
- [Requesting device parameters](#requesting-device-parameters)  
- [Request a state value](#request-a-state-value)  
- [Set state value](#set-state-value)  
- [Sending signal](#sending-signal)  
- [Acknowledging state change message](#acknowledging-state-change-message)  
- [Sending log message](#sending-log-message)

**Handling messages sent by Auxilo core is done by overloading few methods:**  
- [Handling parameter message](#handling-parameter-message)  
- [Handling state response messages](#handling-state-response-messages)  
- [Handling signal messages from core](#handling-signal-messages-from-core)  
- [Handling state change messages from core](#handling-state-change-messages-from-core)  
- [Handling signal acknowledge messages from core](#handling-signal-acknowledge-messages-from-core)  
- [Handling set state acknowledge messages](#handling-set-state-acknowledge-messages)

***
## Requesting device parameters
```
void requestDeviceParameters();
```
**Description:**  

This signal is used to request parameters that are defined (in deviceconfig.xml) for this device instance. Reply is received by overloading [handleParameters()](#handling-parameter-message) method.

**Example:**
```
emit requestDeviceParameters();
```
***
## Request a state value
```
void requestStateValue(QString stateName);
```
**Description:**  

This signal is used to request single state value from Auxilo core. Response message is handled by overloading [handleStateResponse()](#handling-state-response-messages) method.

**Parameters:**  
1. _stateName:_ Name of state to request.

**Example:**
```
emit requestStateValue("bedroom_light.status");
```
***
## Set state value
```
void setStateValue(QString stateName,
                   QVariant value,
                   bool ackRequired);
```
**Description:**  

This signal is used to set single state value in Auxilo core. If _ackRequired_ flag is set, ack message can be handled by overloading [handleSetStateAck()](#handling-set-state-acknowledge-messages) method. Acknowledge id is used to separate different set state acknowledge messages. User has to call _getLastAckId()_ method immediately after emitting _setStateValue_ signal to get the id (which is eventually compared with _handleSetStateAck()_ method's _ackId_ parameter).

**Parameters:**  
1. _stateName:_ Name of state to set.  
2. _value:_ Value of state.  
3. _ackRequired:_ Determines if acknowledge message is expected for this message.

**Example:**
```
emit setStateValue("bedroom_light.status", "true", true);
quint32 ackId = getLastAckId(); // Call to get the acknowledge id!
```
***
## Sending signal
```
void sendSignal(QString name,
                QStringList parameters,
                bool ackRequired = false);
```
**Description:**  

This signal is used to send a signal to Auxilo core. If _ackRequired_ flag is set, ack message can be handled by overloading [handleSignalAck()](#handling-signal-acknowledge-messages-from-core) method. Acknowledge id is used to separate different signal acknowledge messages. User has to call _getLastAckId()_ method immediately after emitting sendSignal signal to get the id (which is eventually compared with _handleSignalAck()_ method's _ackId_ parameter).

**Parameters:**  
1. _name:_ Name of signal.  
2. _parameters:_ List of parameter values.  
3. _ackRequred:_ Determines if acknowledge message is expected for this message.

**Example:**
```
QStringList parameters;
parameters << "true";
emit sendSignal("moving", parameters, false);
```
***
## Acknowledging state change message
```
void acknowledgeStateChange(Utils::StateChangedAckMessage::Result result,
                            QVariant value);
```
**Description:**  

This signal is used to acknowledge state change messages from Auxilo core. Acknowledging is done by emitting a signal instead of just returning a value. This way user doesn't have to send acknowledge in the [handleStateChange()](#handling-state-change-messages-from-core) method because it can be done later.

**Parameters:**  
1. _result:_ Result of handling state change ack message.  
2. _value:_ Current state value on device.

**Example:**
```
emit acknowledgeStateChange(Utils::StateChangedAckMessage::SUCCEEDED, true);
```
***
## Sending log message
```
void sendLog(QString message,
             Utils::LogMessage::LogType type);
```
**Description:**  

This signal is used to send log messages. Log messages are stored into Auxilo core log files. This is preferred way of reporting errors, warnings and store debug info.

**Parameters:**  
1. _message:_ Log message.  
2. _type:_ Type of log message (INFO, WARNING, ERROR, FATAL).

**Example:**
```
emit sendLog("Moving detected", Utils::LogMessage::INFO);
```
***
## Handling parameter message
```
void handleParameters(const Utils::ParameterSet& parameters);
```
**Description:**  

This method can be overloaded to handle response to [device parameter request](#requesting-device-parameters).

**Parameters:**  
1. _parameters:_ Set of received parameters.

**Example:**
```
void MyProtocolPlugin::handleParameters(const Utils::ParameterSet& parameters)
{
   // Example code here
}
```
***
## Handling state response messages
```
void handleStateResponse(const QString& stateName,
                         const QVariant& stateValue,
                         bool available);
```
**Description:**  

This method can be overloaded to handle response to [state value request](#request-a-state-value).

**Parameters:**  
1. _stateName:_ Name of received state.  
2. _stateValue:_ Value of received state.  
3. _available:_ Information if state is available.

**Example:**
```
void MyProtocolPlugin::handleStateResponse(const QString& stateName,
                                           const QVariant& stateValue,
                                           bool available)
{
   if (available) {
      qDebug() << "Received value for" << stateName << "Value:" << stateValue;
   } else {
      qDebug() << stateName << "is not available!";
   }
}
```
***
## Handling signal messages from core
```
Utils::SignalAckMessage::Result handleSignal(const QString& name,  
                                             const QStringList& parameters);
```
**Description:**  

This method can be overloaded to handle signals from Auxilo core.

**Parameters:**  
1. _name:_ Name of signal.  
2. _parameters:_ List of parameter values.

**Example:**  
```
Utils::SignalAckMessage::Result
MyProtocolPlugin::handleSignal(const QString& name,
                               const QStringList& parameters)
{
   qDebug() << "Received signal" << name << "with parameters" << parameters;
}
```
***
## Handling state change messages from core
```
void handleStateChange(const QString& label,
                       const QVariant& value);
```
**Description:**  

This method can be overloaded to handle state change messages from Auxilo core.

**Parameters:**  
1. _label:_ Name of state changed (label name of state name for this device).  
2. _value:_ New value of the state.

**Example:**  
```
void MyProtocolPlugin::handleStateChange(const QString& label,
                                         const QVariant& value);
{
   qDebug() << "State" << label << "has changed! New value is" << value;
}
```
***
## Handling signal acknowledge messages from core
```
void handleSignalAck(Utils::SignalAckMessage::Result result,
                     quint32 ackId);
```
**Description:**  

This method can be overloaded to handle acknowledge for signal sent with [sendSignal()](#sending-signal).

**Parameters:**  
1. _result:_ Result of handling signal.  
2. _ackId:_ Acknowledge id of handled signal.

**Example:**
```
void MyProtocolPlugin::handleSignalAck(Utils::SignalAckMessage::Result result,
                                       quint32 ackId)
{
   if (result == Utils::SignalAckMessage::SUCCEEDED) {
      qDebug() << "Signal was delivered succesfully ( ackId:" << ackId << ")";
   } else {
      qDebug() << "Signal was not delivered ( ackId:" << ackId << "result:" << result << ")";
   }
}
```
***
## Handling set state acknowledge messages
```
void handleSetStateAck(Utils::SetStateAckMessage::Result result,
                       quint32 ackId);
```
**Description:**  

This method can be overloaded to handle acknowledge for state value set sent with [setStateValue()](#set-state-value).

**Parameters:**  
1. _result:_ Result of set state message handling.  
2. _ackId:_ Acknowledge id of set state message.

**Example:**
```
void MyProtocolPlugin::handleSetStateAck(Utils::SetStateAckMessage::Result result,
                                         quint32 ackId)
{
   if (result == Utils::SignalAckMessage::SUCCEEDED) {
      qDebug() << "State was changed succesfully ( ackId:" << ackId << ")";
   } else {
      qDebug() << "Failed to change state value ( ackId:" << ackId << "result:" << result << ")";
   }
}
```
***
***
# Interface to communication plugin

This chapter describes interface between protocol and communication plugin.

**Note about connectionId:** Some communication plugins can handle multiple connections and this ID is used to refer to specific connection. If communication plugin doesn't support multiple connections, -1 should be used (default value).

**Protocol -> communication**  
- [Verifying connection](#verifying-connection)  
- [Sending data](#sending-data)  
- [Reading data](#reading-data)

**Protocol <- communication**  
- [Handling received data](#handling-received-data)  
- [Handling connected-signal from communication](#handling-connected-signal-from-communication)  
- [Handling disconnected-signal from communication](#handling-disconnected-signal-from-communication)

***
## Verifying connection
```
bool isConnected(qint32 connectionId = -1) const;
```
**Description:**

It is possible to manually ask from communication plugin if connection is established with this method.

**Parameters:**  
1. connectionId: Connection ID.

**Return value:**  

True if connection id is valid and connection is established. Otherwise method returns false.

**Example:**
```
if (isConnected()) {
   // Connection is established.
}
```
***
## Sending data
```
bool sendData(const QByteArray& data,
              qint32 connectionId = -1);
```
**Description:**  

Sends data through connection.

**Parameters:**  
1. _data:_ Payload to send.  
2. _connectionId:_ Connection ID.

**Return value:**

True if all data was sent successfully, otherwise false. Successful sending means that sender was able to send the data. It doesn't mean that data was delivered to receiver.

**Example:**
```
QByteArray payload("turnon");
sendData(payload);
```
***
## Reading data
```
void readData(qint32 connectionId = -1);
```
**Parameters:**  
1. _connectionId:_ Connection ID.

**Description:**  

Some connections may require polling data. This method is for that purpose. Note that actual data is received asynchronously through dataReceived() slot (see [Handling received data](#handling-received-data)). This method only triggers reading.

**Example:**
```
readData();
```
***
## Handling received data
```
void dataReceived(QByteArray data,
                  qint32 connectionId);
```
**Description:**

Received data can be handled by overloading this slot.

**Parameters:**  
1. _data:_ Received data.  
2. _connectionId:_ Connection ID.

**Example:**
```
void MyProtocolPlugin::dataReceived(QByteArray data,
                                    qint32 connectionId)
{
   qDebug() << "Received data:" << data << "from connection" << connectionId;
}
```
***
## Handling connected-signal from communication
```
void connected(qint32 connectionId);
```
**Description:**

Communication plugins emit connected-signal when connection establishes. This signal can be handled by overloading following this slot.

**Parameters:**  
1. _connectionId:_ Connection ID.

**Example:**  
```
void MyProtocolPlugin::connected(qint32 connectionId)
{
   qDebug() << "Connection" << connectionId << "established";
}
```
***
## Handling disconnected-signal from communication
```
void disconnected(qint32 connectionId);
```
**Description:**

Communication plugins emit disconnected-signal when connection breaks. This signal can be handled by overloading following this slot.

**Parameters:**  
1. _connectionId:_ Connection ID.

**Example:**  
```
void MyProtocolPlugin::disconnected(qint32 connectionId)
{
   qDebug() << "Connection" << connectionId << "broke";
}
```