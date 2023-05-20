# Welcome to the OxConfig wiki!

OxConfig is a modular and flexible utility for automatically setting up a YAML based config file and tuning over networktables.

_This package and wiki are in very early stages. Please let me know of any changes you think should be made._

It works by using two major structures: Configurable Classes and Configurable Parameters. 

Configurable parameters have a type and YAML key associated with them. When the config file changes and it is reloaded, the parameters value will automatically change (no program restart needed! You don't even have to disable the robot.) They are registered and handled automatically, you just need to create them.

Configurable Classes are similar, they represent a group of configurable parameters that can be easily tuned by the Tuner. You can make your own using our interfaces, or use some of our samples which are stable.

You can easily edit both of these live using [AdvantageScope-3044](https://github.com/FRCTeam3044/AdvantageScope-3044) which makes it easy to tune your robot.

To get started, check out [Configurable Classes](https://github.com/FRCTeam3044/OxConfig/wiki/Configurable-Classes) and [Configurable Parameters](https://github.com/FRCTeam3044/OxConfig/wiki/Configurable-Parameters). 

Once you create one of these parameters or classes, everything will be handled automatically, **except the NT4 interface**. If you want to use the tuner or config editor over networktables, you must call `AutoConfig.runNTInterface()` in `robotPeriodic`.

## Viewing and editing values
Once OxConfig is in your project, it will generate a config.yml file. When you add any configurable parameters or configurable classes, the config file will populate with them. OxConfig is non-destructive, so there should be no cases where it deletes values automatically from the config file. You can edit the values in the config, and when reloadFromFile() is called or on program startup they will be loaded.

## Reloading values

OxConfig provides three ways to reload ConfigurableClasses/Parameters:
* `OxConfig.reloadFromDisk()` Will reload all values from the config.yml file.
* Using the tuner (which will be linked here later) to live update
* `OxConfig.reload()` Will reload all values from the YAML Mapping stored in memory. There aren't many cases where you should need this.


### Handling comments
Comments are handled automatically by OxConfig. Any comments in the yaml should remain even after auto-generation. Auto-generated fields will have an "Auto-generated" comment letting you know it hasn't been configured yet and is at its default value.