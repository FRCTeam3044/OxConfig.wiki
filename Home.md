# Welcome to the OxConfig wiki!

## This is documentation for Beta v0.0.11. For the most recent documentation, visit [the online wiki.](https://github.com/FRCTeam3044/OxConfig/wiki)

OxConfig is a modular and flexible utility for automatically setting up a YAML based config file and tuning over networktables.

_This package and wiki are in very early stages. Please let me know of any changes you think should be made._

It works by using two major structures: Configurable Classes and Configurable Parameters. 

Configurable parameters have a type and YAML key associated with them. When the config file changes and it is reloaded, the parameters value will automatically change (no program restart needed! You don't even have to disable the robot.) They are registered and handled automatically, you just need to create them.

Configurable Classes are similar, they represent a group of configurable parameters that can be easily tuned by the Tuner. You can make your own using our interfaces, or use some of our samples which are stable.

You can easily edit both of these live using [AdvantageScope-3044](https://github.com/FRCTeam3044/AdvantageScope-3044) which makes it easy to tune your robot.

To get started, check out [Configurable Classes](https://github.com/FRCTeam3044/OxConfig/wiki/Configurable-Classes) and [Configurable Parameters](https://github.com/FRCTeam3044/OxConfig/wiki/Configurable-Parameters). 

**Once you create all of your parameters or classes, you need to call `OxConfig.initialize()`.** This should be done at the **very end** of your robotInit method, after all configurable parameters and classes have been initialized. _(Note: To be tested: Creating Configurable Parameters/Classes after initialization might work if you manually call reload)_ If you want to use the tuner or config editor over networktables, you also must call `OxConfig.runNTInterface()` in `robotPeriodic`.

## Viewing and editing values
Once OxConfig is in your project, it will generate a config.yml file. When you add any configurable parameters or configurable classes, the config file will populate with them. OxConfig is non-destructive, so there should be no cases where it deletes values automatically from the config file. You can edit the values in the config, and when reloadFromFile() is called or on program startup they will be loaded.

## Modes
OxConfig supports storing several values for the same parameter, to have different "modes" for the robot to run in. This is useful for having the robot be able to switch between competition, presentation, simulation, etc modes without code changes. To change the mode, you can change it in the yaml file and reload, or use AdvantageScope-3044. If you launch the robot in simulation, the mode will be in simulation, but it will not be saved to the config file. You can change it through AdvantageScope-3044 and the new mode will be changed in the config file if you do this.

OxConfig has four modes by default, Presentation, Testing, Competition, and Simulation, but you can specific your own list of modes if you'd like. Before calling `OxConfig.initialize()`, call `OxConfig.setModeList(modes...)`. Simulation will automatically be appended if not in the list already, and all modes will be converted to lowercase if not already.

Example:
```java
@Override
public void robotInit() {
    // The rest of your robotInitCode
    //...
    OxConfig.setModeList("Mode 1", "Mode 2", "Mode 3");
    OxConfig.initialize();
}
```

## Reloading values

OxConfig provides three ways to reload ConfigurableClasses/Parameters:
* `OxConfig.reloadFromDisk()` Will reload all values from the config.yml file.
* Using [AdvantageScope-3044](https://github.com/FRCTeam3044/AdvantageScope-3044) to live update
* `OxConfig.reload()` Will reload all values from the YAML Mapping stored in memory. There aren't many cases where you should need this.


## Handling comments
Comments are handled automatically by OxConfig. Any comments in the yaml should remain even after auto-generation. Auto-generated fields will have an "Auto-generated" comment letting you know it hasn't been configured yet and is at its default value.