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


# Plugins

Signal handler offers two plugin interfaces to extend functionality: UI-plugins and script interpreter plugin.

## UI-plugins
Signal handler appearance may be customized with UI-plugins (User Interface). UI-plugins must provide implementation for abstract interfaces listed in the table below.

Interface | Description | Path
--- | --- | ---
SignalHandler::UiPlugin | Interface for the UI-plugin root object. The root object is responsiple for creating the ViewInterface object and an appropriate instance of QCoreApplication. | not confirmed yet
SignalHandler::ViewInterface | Interface for printing text. | Not confirmed yet

Both interface implementations must naturally provide implementation for all of the base class's abstract methods. Method specifications including pre- and postconditions are documented in the interface class header files. One could also use Doxygen to generate more readable documentation. There are some additional requirements for the UiPlugin interface implementation. These are specified in the following chapter.

### Requirements for the SignalHandler::UiPlugin implementation
Since signal handler uses the QPluginLoader to load plugins, plugin root class implementation must follow QtPlugin rules. In practice this means:

1. The implementation class must inherit the QObject. Then it also needs to use the Q_OBJECT macro at the beginning of the class definition.
2. The class must define QtPlugin metadata at the begining of the class definition using the Q_PLUGIN_METADATA macro. Metadata contains at liest the plugin interface identifier (IID). This unique identifier is defined in uiplugin.hh as the SIGNALHANDLER_UIPLUGIN_IID macro.
3. All realized interfaces that are registered to the Qt Meta Object System must be listed with the Q_INTERFACES macro at the beginning of the class class definition. The SignalHandler::UiPlugin interface is a registered interface, so at liest it must be listed.

See the [graphicaluiplugin.hh](https://github.com/coder4803/auxilo2/blob/master/source/core/SignalHandler/plugins/GraphicUI/graphicaluiplugin.hh) and [graphicaluiplugin.cc](https://github.com/coder4803/auxilo2/blob/master/source/core/SignalHandler/plugins/GraphicUI/graphicaluiplugin.cc) for an example of a SignalHandler::UiPlugin implementation.

### Naming conventions and deploying UI-plugins
Signal handler can find UI-plugins only from path: `build/plugins/userinterfaces/signalhandler`. This must be the destination folder for the plugin binary file.

Signal handler expects the UI-plugin's binary file to follow the pattern:
`ui<plugin_name> + system dependent specifiers`. For example on Linux, for an UI-plugin named 'graphic', binary file name would be `libuigraphic.so`.

If you are using QMake to compile your plugin-project, these requirements can be met most easily by setting the DESTDIR and TARGET parameters in the qt-project file. Since the compilation result is a plugin, you also need to add 'plugin' to the CONFIG parameters and set TEMPLATE as 'lib'. You also need to make your compiler support c++11 adding 'c++11' to the CONFIG parameters. See [GraphicalUI.pro](https://github.com/coder4803/auxilo2/blob/master/source/core/SignalHandler/plugins/GraphicUI/GraphicUI.pro) for an example.

Once you have implemented your UI-plugin and compiled it into the correct directory with an appropriate name, you can deploy the custom UI giving its name as a commandline parameter --ui (See chapter Commandline arguments).

##Script interpreter plugins

Behaviour connected to each signal is defined with scripts. Scripts are run by embedded script interpreters. To define actions connected to each signal, you do not have to use any specific script programming language. Signal handler has a plugin interface for script interpreters, which allows implementing support for any programming language. Signal handler supports running arbitrary number of script interpreters simultaniously, which means that when implementing and deploying new script interpreter plugin, you don't have to stop using other interpreters.

### Implementing interpreters.

All script plugins, independent from language, are provided with one C++ interface (ScriptAPI, found in [[core/SignalHandler/ScriptInterpreter/scriptapi.hh|https://github.com/coder4803/auxilo2/blob/master/source/core/SignalHandler/ScriptInterpreter/scriptapi.hh]]) which they can use to interact with the host application (Signal handler). The plugin's objective is to run scripts and provide them with language compatiple adapter for using ScriptAPI (C++ to target language).

How these objectives are gained, is up to the person implementing the plugin. Only requirement is, that script interpreters must implement two interfaces: [[InterpreterPlugin|https://github.com/coder4803/auxilo2/blob/master/source/core/SignalHandler/ScriptInterpreter/interpreterplugin.hh]] and [[ScriptInterpreter|https://github.com/coder4803/auxilo2/blob/master/source/core/SignalHandler/ScriptInterpreter/scriptinterpreter.hh]] (both found in core/SignalHandler/ScriptInterpreter/). The host application uses the InterpreterPlugin interface to load the plugin and instantiate the SctiptInterpreter object. The ScriptInterpreter interface allows the host application to feed interpreter scripts to be executed. Below is an example of one possible structure of script interpreter.

<Class diagram of QtScriptInterpreter>

Plugins are loaded using Qt's QPluginLoader. The InterpreterPlugin implementation must follow [[general principles of implementig Qt-compatible plugins|http://doc.qt.io/qt-5/plugins-howto.html]].

### Deploying interpreters

Signal handler loads a interpreter plugin when it needs it for the first time. Signal handler can only find interpreters plugins in a specific location in auxilo's build directory. This location is build/plugins/scriptinterpreters.  Plugins must be compiled as dynamic libraries in this location. In addition, binary name must follow following pattern: 

"'script language name'interpreter" + environment specific dynamic library specifiers. All letters are lowercase.

For example, binary file name of QtScript interpreter in Linux environment would be "libqtscriptinterpreter.lib".