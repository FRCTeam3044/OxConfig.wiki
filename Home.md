# Welcome to the OxConfig wiki!

OxConfig is a modular and flexible utility for automatically setting up a YAML based config file and tuning over networktables.

To get started, check out [Configurable Classes](https://github.com/FRCTeam3044/AutoConfig/wiki/Configurable-Classes) and [Configurable Parameters](https://github.com/FRCTeam3044/AutoConfig/wiki/Configurable-Parameters). 

Once you create one of these parameters or classes, everything will be handled automatically, **except the NT4 interface**. If you want to use the tuner or config editor over networktables, you must call `AutoConfig.runNTInterface()` in `robotPeriodic`.

_This package and wiki are in very early stages. Please let me know of any changes you think should be made._