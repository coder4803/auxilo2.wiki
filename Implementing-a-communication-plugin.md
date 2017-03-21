# Interface to protocol plugin

This chapter describes interface between communication and protocol plugin.

**Protocol -> communication**  
- [Replying if connection is up](#reply-if-connection-is-up)  
- [Handling data poll](#handling-data-poll)  
- [Delivering data to device](#delivering-data-to-device)
- [Report when connection is established](#report-when-connection-is-established)
- [Report when connection breaks](#report-when-connection-breaks)
- [Delivering data from device](#delivering-data-from-device)

***
## Replying if connection is up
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
## Handling data poll

***
## Delivering data to device

***
## Report when connection is established

***
## Report when connection breaks

***
## Delivering data from device
