Configurable classes is a very useful feature of OxConfig. It allows for any class to able to be sent as a controller to the Tuner. This allows for these classes to be easily tuned in real-time.
## Pre-made configurable Classes

OxConfig comes with two pre-made configurable classes for WPILib/RevLib (and may ship with more in the future):

* `ConfigurablePIDController` (for `PIDController` from WPILib)
* `ConfigurableSparkPIDController` (for `SparkMaxPIDController` from RevLib)

Feel free to suggest more classes to be built into OxConfig
### Declaring pre-made controllers
To declare a new `ConfigurablePIDController`, you can use the constructor as follows:
```java
ConfigurablePIDController controller = new ConfigurablePIDController(kP, kI, kD, /* Default Values */
key, /* Key of the controller itself (supports nesting with /, e.g. "drive/left") */
prettyName, /* Optional, the display name of the controller in the tuner. */
simRealSpecific /* Optional Boolean that determines whether or not the controller should have different values for real or simulation, defaults to true */
)
```

The `ConfigurableSparkPIDController` class is similar:
```java
ConfigurableSparkPIDController controller = new ConfigurableSparkPIDController(controller /* The SparkMaxPIDController (sparkmax.getPIDController())*/
key, /* Key of the controller itself (supports nesting with /, e.g. "drive/left") */
prettyName, /* Optional, the display name of the controller in the tuner. */
simRealSpecific /* Optional Boolean that determines whether or not the controller should have different values for real or simulation, defaults to true */
)
```
Currently the `ConfigurableSparkPIDController` class doesn't support default values, they will all be 0. This may change in the future if I can find I good way of handling them.

### Using pre-made controllers
The `ConfigurablePIDController` class extends WPILib PIDControllers, meaning they work functionally the same way. You can call `.calculate()` or whatever other methods you may need. Note it is not recommended to call setP, I, or D functions as it could mess with OxConfig. 

The `ConfigurableSparkPIDController` class takes in a SparkMaxPIDController, and will maintain its values automatically. You can continue to use the regular SparkMaxPIDController like you would normally after passing it into the configurable class.

## Making your own configurable class
OxConfig provides an interface for creating a custom configurable class. Check out [ConfigurablePIDController](https://github.com/FRCTeam3044/OxConfig/blob/main/src/main/java/me/nabdev/oxconfig/ConfigurablePIDController.java) for an example.

### Creating the class
Simply create a normal class that implements the ConfigurableClass interface. Your IDE will auto fill the interface methods for you. You will need to impliment 4 methods:
* ArrayList<ConfigurableClassParam<?>> getParameters();
* String getKey();
* String getPrettyName();
* boolean isSimRealSpecific();

```java
public class ConfigurableClassExample implements ConfigurableClass {
}

```
### Creating parameters

### Registering the class