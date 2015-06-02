Unit Registry is a [MATLAB containers.Map](http://www.mathworks.com/help/matlab/map-containers.html) that contains all of the definitions of units, constants, prefixes and dimensions that can be used to create quantities.

#Methods

##Constructor
The constructor accepts optional variable argument inputs.

    ureg = unitRegistry([xmlfile='default_en.xml',verbosity=2])

* **`xmlfile`** <*`char`*> - Full path to an XML file with unit, dimension, prefix and constant definitions. The format for this file is described in a different section. [`'default_en.xml'`]
* **`verbosity`** <*`double`*> - Level of verbosity desired: 0=none, 1=info, 2=debug, 3=warning. [debug]

##`subsref`
Subscript referencing is overloaded so that items can be referenced using either the primary key or aliases and combinations of prefixes and prefix aliases. Dot notation references can also be used.

### Examples
Equivalent referencing for meter units:

    >> ureg('meter')
    >> ureg('m')
    >> ureg.meter
    >> ureg.m
    meter [length] =
    1 [meter]
    (m, metre)

Equivalent referencing for centimeter units:

    >> ureg('centimeter')
    >> ureg('cm')
    >> ureg.centimeter
    >> ureg.cm
    centimeter [length] =
    0.01 ± 0 [meter];
