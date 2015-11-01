This document describes the signal genearator core application.

# Commandline arguments
Signal generator may be provided with commandline arguments listed in table below. All parameters are optional. If parameter is not given, default behaviour occurs. Invalid commandline arguments cause program to exit.

Argument | Description | Default behaviour | Example
---|---|---|---
-v | Verbose mode: show debug and warning messages. | Non-verbose mode | 
--cleardb | Clear all previous events including dynamic events. | Only static events are cleared | 
--ui | Use custom ui specified in the following argument (see UI-plugins). | Default console-UI is used. | --ui graphic 
--help | Print instructions and exit. | Instructions are not printed. |


# Commands during execution
Following commands are accepted in default console user interface. They may not be present in UI-plugin implementations.

Command | Description
---|---
events | Show the whole event table.
list | Show next occuring events.
quit | Quit program.
help | Show commandlist.


