# Interface to protocol plugin

This chapter describes interface that communication plugin provides for protocol plugin.
Every communication plugin must implement several methods and provide few signals to fulfill interface requirements. Requirements are listed below:

**Methods:**  
- [isConnected()](#isconnected) - Returns if connection is up.  
- [readData()](#readdata) - Triggers data reading.  
- [sendData](#senddata) - Sends data to device.

**Signals:**  
- [connected()](#connected) - Reports when connection is established.  
- [disconnected()](#disconnected) - Reports when connection breaks.  
- [dataReceived()](#datareceived) - Reports about data received from the device.

***
## isConnected()
```
bool isConnected(qint32 connectionId = -1) const;
```
**Description:**  

This function should return true if connection is valid and up for specific connectionId. Otherwise method should return false. connectionId should not have effect if -1 is passed.

**Parameters:**  
1. connectionId: Connection ID.

**Return value:**  

True if connection id is valid and connection is established. Otherwise method should return false.
**Example:**
```
bool MyCommunicationPlugin::isConnected(qint32 connectionId)
{
   if (m_connections.contains(connectionId)) {
      return m_connections.value(connectionId).online;
   }

   return false;
}
```
***
## readData()
```
void readData(qint32 connectionId = -1);
```
**Description:**  

This method should trigger data reading from the device. Data must be returned with [dataReceived()](#datareceived) signal. Note that this method might be deprecated soon!

**Parameters:**  
1. connectionId: Connection ID.

**Example:**
```
void MyCommunicationPlugin::readData(qint32 connectionId)
{
   if (m_connections.contains(connectionId)) {
      QByteArray data = m_connections.value(connectionId).readFromDevice();
      emit dataReceived(data, connectionId);
   }
}
```
***
## sendData()
```
bool sendData(const QByteArray& data, qint32 connectionId = -1);
```
**Description:**  

This method should send data to the device. Plugins does not have to ensure that data is transferred to the device. Although method should return false if error occurs.

**Parameters:**  
1. data: Data to send.
2. connectionId: Connection ID.

**Example:**
```
bool MyCommunicationPlugin::sendData(const QByteArray& data,
                                     qint32 connectionId)
{
   if (m_connections.contains(connectionId)) {
      return m_connections.value(connectionId).sendToDevice();
   }

   return false;
}
```
***
## connected()
```
void connected(qint32 connectionId);
```
**Description:**  

This signal must be emitted whenever a connection establishes (or re-establishes). This must be done separately for each connection id.

**Parameters:**  
1. connectionId: Connection ID.

**Example:**
```
emit connected(connectionId);
```
***
## disconnected()
```
void disconnected(qint32 connectionId);
```
**Description:**  

This signal must be emitted whenever a connection breaks. This must be done separately for each connection id.

**Parameters:**  
1. connectionId: Connection ID.

**Example:**
```
emit disconnected(connectionId);
```
***
## dataReceived()
```
void dataReceived(QByteArray data,
                  qint32 connectionId);
```
**Description:**  

This signal must be emitted whenever data is received from a device. Received data is passed through data-parameter.

**Parameters:**  
1. data: Received data.
2. connectionId: Connection ID.

**Example:**
```
emit dataReceived(data, connectionId);
```