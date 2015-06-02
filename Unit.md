A unit is a user defined class that represents a unit of measure.

#Properties
Units are composed of a name, dimensionality, a base system equivalent value, an offset, aliases, bases and the corresponding degree of each base.

* **`name`** *<`char`>* - The name of the unit.
* **`dimensionality`** *<`Quantities.dimension`> - An object that represents the dimensionality of the unit.
* **`value`** *<`Quantities.quantity`>* - This value is unity for base units, otherwise it is the equivalent value of the unit in base units.
* **`offset`** *<`Quantities.quantity`>* - A quantity that accounts for any offset from the base units. For example: `ureg.degC.offset = 273.15 ± 0 [kelvin];`
* **`aliases`** *<`cell`>* - A cell string of alternate names to reference the unit from the unit registry.
* **`bases`** *<`cell`>* - A cell string of names of the base units.
* **`degrees`** *<`double`>* - An array of degrees corresponding to the base units.

#Methods
