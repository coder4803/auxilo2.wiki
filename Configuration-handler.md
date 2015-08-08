Configuration handler is used to provide centralized place for all configurations in the system. There are of course some exceptions — signal handler and state holder have their own extra configuration files.

# Architecture
Below is an UML diagram of configuration manager application.

...Picture goes here...

...Short description of the picture goes here...

# Messages
## Input
Configuration handler listens for following messages. Name of group name constant is in brackets.
* [ConfRequestMessage](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/confrequestmessage.cpp) (CONF_REQUEST_GROUP)

## Output
Configuration handler sends following messages.
* [ConfResponseMessage](https://github.com/coder4803/auxilo2/blob/master/source/utils/messages/confresponsemessage.h)

# Configuration files
Configuration handler has two configuration files: _coreconfig.xml_ and _deviceconfig.xml_. _coreconfig.xml_ contains parameters for core components. _deviceconfig.xml_ contains parameters for external devices and components outside the core.

## coreconfig.xml
Core configuration file contains parameters for all core components. This page only describes format of core configuration file. Detailed list of parameters is described on components documentation page.

Below is an example of coreconfig.xml which explains the format.
```
<features>
  <feature name="feature1">
    <parameter name="param1" value="value1" />
  </feature>
  <feature name="feature2">
    <group1>
      <group2_1>
        <parameter name="param2" value="value2" />
        <parameter name="param3" value="value3" />
      </group2_1>
      <group2_2>
        <parameter name="param4" value="value4" />
      </group2_2>
    </group1>
  </feature>
</features>
```

Each feature describes one parameter set that can be asked from configuration manager. Usually on feature contains parameters for one application (e.g. state holder). Parameters are returned with _ConfResponseMessage_. If configuration manager is asked to return parameters for _feature2_, following parameters are returned if _coreconfig.xml_ is as above.

```
group1.group2_1.param2
group1.group2_1.param3
group1.group2_2.param4
```

Group names are included before parameter name and separated with '.'.

## deviceconfig.xml
Device configuration file contains parameters for all components and devices outside the core. File format is described below.

```
<features>
  <feature name="device1">
    <parameter name="param1" value="value1" />
  </feature>
  <feature name="device2">
    <parameter name="param2" value="value2" />
    <settings>
      <parameter name="param3" value="value3" />
      <advanced>
        <parameter name="param4" value="value4" />
      </advanced>
    </settings>
  </feature>
</features>
```

Each feature element contain parameters for one device. Name attribute of feature element tells device's name. Feature element can contain any number of sub elements. These elements can also be nested. If Configuration manager is asked to return configurations for device2, following parameters are returned:

```
param2
settings.param3
settings.advanced.param4
```

#Command line parameters
Possible command line parameters are described in table below.

Name | Description | Example
--- | --- | ---
-v | Enable debug and warning messages. |
--core | Set core configuration file. | --core ../myparams/coreconfig.xml
--device | Set device configuartion file. | --device ../myparams/deviceconfig.xml
--server | --server | Defines Message broker server address. Default address is local host (127.0.0.1). | --server 192.168.1.115