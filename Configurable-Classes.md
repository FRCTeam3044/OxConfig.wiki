# Configurable Classes
Configurable classes is a very useful feature of OxConfig. It allows for any class to able to be sent as a controller to the Tuner. This allows for these classes to be easily tuned in real-time.
## Pre-made configurable Classes

OxConfig comes with two pre-made configurable classes for WPILib/RevLib (and may ship with more in the future):

* `ConfigurablePIDController` (for `PIDController` from WPILib)
* `ConfigurableSparkPIDController` (for `SparkMaxPIDController` from RevLib)

### Declaring pre-made controllers
To declare a new `ConfigurablePIDController`, you can use the constructor as follows:
```java
ConfigurablePIDController controller = new ConfigurablePIDController(kP, kI, kD, 
key, /* Key of the controller itself, where the p, i, and d terms will be sub-objects (supports nesting with /) */
prettyName, /* Optional, the display name of the controller in the tuner. */
simRealSpecific /* Optional Boolean that determines whether or not the controller should have different values for real or simulation, defaults to true */
)
```

ConfigurableSparkPIDControllers are similar:


### Using pre-made controllers

## Making your own configurable class
### Creating the class

### Registering the class