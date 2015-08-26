Signal handler offers user's devices and the web user interface a way to interact with the Auxilo2 core.


# Configuration
Signal handler has two levels of configuration: General configuration and signal configuration.

## General configuration
General configuration determines signal handler's general parameters. These parameter's are stored by the configuration manager as a feature named 'signalHandler'. As signal handler starts, it starts sending the configuration manager ConfRequestMessages until a valid ConfResponseMessage is received. Signal handler expects the response message to carry certain key parameters. These parameters are listed in the table below.

Parameter name | Data type | Description | Is optional?
--- | --- | --- | ---
signalConfigurationFile | String | Relative path of signal configuration file. | No
scriptFolder | String | Relative path to the script folder. | No
workers | Positive integer | Number of scripts that can run concurrently | Yes, defaults to 5.

If any of the parameters is invalid or a mandatory parameter is missing, configuraration is cancelled, and signal handler falls back to its current configuration. If the initial configuration fails, signalhandler keeps sending ConfRequestMessages until a valid response message is received.

## Signal configuration
Script configuration determines key properties for each supported signal. Signal configuration is stored in its own xml-file. Signal handler'a general configuration determines the xml-file's path. Each signal-element has properties listed in the table below.

Property | Data type | Description | is optional?
--- | --- | ---| ---
name | String | Name of the signal | No
script | String | Script file path (Releated to general configuration's scriptFolder parameter). | No
language | String | Name of the script language. | No
priority | Unsigned integer | Signal priority (0-4, 0 is the highest). | Yes, defaults to 2.
readToMemory | Integer (Boolean) | If true (not 0), then script file contents are read to memory and held there until the program ends. Else script is read from file when needed. | Yes, defaults to True.

Below is an example of the signal configuration xml-file. This example demonstrates the xml-file structure.
```
<signals>
   <signal name="signal1" script="signal1.py" language="python" />
   <signal name="signal2" script="signal2.py" language="python" priority="0" />
   <signal name="signal3" script="signal3.js" language="javascript" readToMemory="0" />
   <signal name="signal4" script="signal4.txt" language="qtscript" priority="4" readToMemory="1" />
</signals>
```

If a mandatory property is missing, the xml-file is ill-formed or it does not exist, configuration fails, and signal handler falls back to its current configuration.


# Commandline arguments
Signal handler may be provided with commandline arguments listed in the table below. All arguments are optional. If argument is not provided, default behaviour occurs. Invalid commandline parameters cause signal handler to terminate.

Argument | Description | Default behaviour | Example
--- | --- | --- | --- | ---
-v | Enable debug and warning messages. | Debug and warning messages are muted. |
--server | Set Message broker server address. | Defaults to local host (127.0.0.1) | --server 192.168.1.115
--ui | Use custom user interface (UI-plugin). | Built-in simple console-ui is used. | --ui graphic
-h (--help) | Show instructions. | No instructions are showed. |
