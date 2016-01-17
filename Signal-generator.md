This document describes the signal genearator core application.

# Events
Signal generation requests are called events in this documentation. Events are stored in a persistent SQLite-database named signalGenerator.db. The database is automatically created in signal generator's execution path. The database contains the 'events' table, which is defined as follows:
```
CREATE TABLE IF NOT EXISTS events(
  id         INTEGER    PRIMARY KEY,
  signal     TEXT       NOT NULL,
  timestamp  TEXT       NOT NULL,
  interval   TEXT,
  repeat     INTEGER,
  static     INTEGER    NOT NULL,
  UNIQUE(signal, timestamp, interval, repeat)
);
```
The attributes in table are:

Attribute | Description
---|---
id | Event's unique identifier. This is only an implementation detail.
signal | Signal name associated with the event.
timestamp | Event's first time of occurance. Format is "yyyy-MM-dd hh:mm:ss".
interval | Time interval between repetive events.
repeat | Number of times the event is to be repeated.
static | Is the event a static event (1) or dynamic event (0)

There are two kinds of events: static and dynamic events. Static events are determined by signal generator's configuration and are cleared at program startup. Dynamic events can be added sending EventMessages in group 'signalGenerator'. Dynamic events can be cleared with commandline argument --cleardb.


# Configuration
Signal generator requests its configuration parameters from Confmanager at program startup. Signal generator requests parameters using feature name 'signalGenerator'. Confmanager holds path to xml-file listing signal generator's static events. Signal generator expects responce message in group 'SignalGeneratorConf'. Signal generator's configuration can be changed on runtime any time later sending a new response message in the same group.

Signal generator expects the response message to have a single parameter in its parameterlist:

Parameter name | Description
---|---
configurationFile | Relative path to the xml-file listing all static events. For example: ../parameters/events.xml

The xml-file listing static events could look like as below:
```
<signalGenerator>
   <event signal="s1" timestamp="01-11-2015 12:00:00"/>
   <event signal="s2" timestamp="01-11-2015 14:00:00" interval="1 hour"/>
   <event signal="s3" timestamp="02-11-2015 00:00:00" interval="1 weeks" repeat="52"/>
   <event signal="nextChristmas" timestamp="25-12-2015 00:00:00" interval="1 year" repeat="0"/>
   <event signal="newYear2016" timestamp="01-01-2016 00:00:00" interval="" repeat="0"/>
</signalGenerator>
```
The xml-file consists of event-elements inside the 'signalGenerator' main element. Event elements may have following properties:

Property | Description | is optional
---|---|---
signal | Signal name. This signal will be sent to the signal handler when event occurs. | No
timestamp | Event's first time of occurance. The format is "dd-MM-yyyy hh:mm:ss" | No
interval | Time interval between repetive events. | Yes. If interval is not specified or it is set empty, event occurs only once.
repeat | How many times event is repeated. 0 means eather a single-time event or infinite repeat depending on whether interval is specified or not. | Yes. Repeat defaults to 0. If interval is empty or not specified, repeat should be 0 or left unspecified.

The interval property in event-element consists of two fields seperated with a single space. The first field is the interval's quantity and it has to be a positive integer. The second field is the time unit. Accepted time units are: second(s), minute(s), hour(s), day(s), week(s), month(s) and year(s). Plural forms are accepted independently from quantity.

If the xml-file is invalid, signal generator keeps its current configuration. Signal generator prints out a descreptive error message about errors in the xml-file.

# Commandline arguments
Signal generator may be provided with commandline arguments listed in table below. All parameters are optional. If parameter is not given, default behaviour occurs. Invalid commandline arguments cause program to exit.

Argument | Description | Default behaviour | Example
---|---|---|---
-v | Verbose mode: show debug and warning messages. | Non-verbose mode | 
--cleardb | Clear all previous events including dynamic events. | Only static events are cleared | 
--ui | Use custom ui specified in the following argument (see UI-plugins). | Default console-UI is used. | --ui graphic 
--address | Set server address | Local host (127.0.0.1) | --address 123.123.123.123
--port | Set server port | Default port (13803) is used. | --port 12345
--help | Print instructions and exit. | Instructions are not printed. |


# Commands during execution
Following commands are accepted in default console user interface. They may not be present in UI-plugin implementations.

Command | Description
---|---
events | Show the whole event table.
list | Show next occuring events.
quit | Quit program.
help | Show commandlist.

# Plugin interfaces
Signal generator has one plugin interface: SignalGenerator::UiPlugin. This can be used to implement custom user interfaces. To implement an UI-plugin, one must create the implementation for the plugin interface, compile it as a shared library and save the binary in the build-directory in sub-directory plugins/userinterfaces/signalgenerator.

The binary-file's name must follow the pattern: ui+plugin_name+environment-dependent specifiers. For example, the binary-file of an ui-plugin named "graphic" would be "libuigraphic.so" in Linux-systems. After this, custom UI can be used giving a commandline argument "--ui plugin_name" (For example: --ui graphic).
