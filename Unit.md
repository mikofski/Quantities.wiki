A unit is a user defined class that represents a unit of measure. Units are composed of a name, dimensionality, a base system equivalent value, an offset, aliases, bases and the corresponding degree of each base.

#Properties

* **`name`** <*`char`*> - The name of the unit.
* **`dimensionality`** <*`Quantities.dimension`*> - An object that represents the dimensionality of the unit.
* **`value`** <*[`Quantities.quantity`](Quantity)*> - This value is unity for base units, otherwise it is the equivalent value of the unit in base units.
* **`offset`** <*[`Quantities.quantity`](Quantity)*> - A quantity that accounts for any offset from the base units. For example: `ureg.degC.offset = 273.15 ± 0 [kelvin];`
* **`aliases`** <*`cell`*> - A cell string of alternate names to reference the unit from the unit registry.
* **`bases`** <*`cell`*> - A cell string of names of the base units.
* **`degrees`** <*`double`*> - An array of degrees corresponding to the base units.
* **`DIMENSIONLESS`** <*`Quantities.unit`*> - Constant, default value of `Quantity.unit`.

#Methods

##Constructor
A unit is defined by a name, dimensionality, equivalent value in base units, offset from base units and any aliases.

    Quantities.unit([name,dimensionality,value][,offset][,aliases])

* **`name`** <*`char`*>  - Name of the unit.
* **`dimensionality`** <*`Quantities.dimension`*>  - Dimensions of the units.
* **`value`** <*`Quantities.quantity`*>  - Equivalent value of units in base units.
* **`offset`** <*`Quantities.quantity`*>  - Offset from base units.
* **`aliases`** <*`cell`*>  - Cell string of aliases.

If no arguments are given, then `Quantities.unit.DIMENSIONLESS` is returned. If dimensionality is given as empty, `[]` then the dimensionality is dimensionless. The value of all base units is the one. If offset is given as empty, then it will be set to zero. Aliases are optional. If aliases are given as empty then there are no aliases.

##Comparisons
Comparisons are used to determine whether units have the same dimensionality.

###Greater-Than and Less-Than
Use greater-than or less-than to test if units have same dimensionality but are not exactly the same.

    >> ureg.m>ureg.cm
    true
    >> ureg.kg<ureg.g
    true
    >> ureg.second>ureg.amp
    false

###Equal
Equality indicates that units are identical.

    >> ureg.meter==ureg.centimeter
    false

###Greater-Than-Or-Equal and Less-Than-Or-Equal
Combining comparisons tests both dimensionality and identity.

    >> ureg.meter>=ureg.m
    true
    >> ureg.kg<=ureg('kg')
    true

