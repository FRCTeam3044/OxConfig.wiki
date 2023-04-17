# NT4 Interface

When `OxConfig.runNTInterface()` is called in periodic, a root networktable entry of OxConfig will appear. It contains 3 keys:
* Classes - Used for the Tuner, sends configurable classes and it's parameters
* KeySetter - Also used for the Tuner, keys and values will be set here and consumed by OxConfig.
* Raw - The entire yaml in string form. Currently not used, but will be used later.

## Creating your own tuner/config editor
### Reading from Classes
WIP
### Using the KeySetter
WIP