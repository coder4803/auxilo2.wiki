Configuration handler is used to provide centralized place for all configurations in the system. There are of course some exceptions — signal handler and state holder have their own extra configuration files.

# Architecture
Below is an UML diagram of configuration manager application.

...Picture goes here...

...Short description of the picture goes here...

# Message groups
## Input
Configuration handler listens for following messages. Name of group name constant is in brackets.
* ConfRequestMessage (CONF_REQUEST_GROUP)

## Output
Configuration handler sends following messages.
* ConfResponseMessage

# Configuration files
Configuration handler has two configuration files: _coreconf.xml_ and _deviceconf.xml_. _coreconf.xml_ contains parameters for core components. _deviceconf.xml_ contains parameters for external devices and components outside the core.

## coreconf.xml
Core configuration file contains parameters for all core components. Detailed list of parameters is described on components documentation page. This page only describes format of core configuration file.

Below is an example of coreconf.xml which explains the format.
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

The idea is that each feature describes one parameter set. Usually on feature contains parameters for one application (e.g. state holder). Parameters are returned with _ConfResponseMessage_. If configuration manager is asked to return parameters for _feature2_, following parameters are returned if _coreconfig.xml_ is as above.

```
group1.group2_1.param2
group1.group2_1.param3
group1.group2_2.param4
```

Group names are included to parameter name and separated with '.'.

## deviceconf.xml