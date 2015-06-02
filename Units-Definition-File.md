Quantities ships with a default units definition file for English. It is copied from the [Python Pint package defaults](https://github.com/hgrecco/pint/blob/master/pint/default_en.txt).

#Format
The markup language is XML. There are four main elements:

##Elements
* `<unit></unit>` - Represents a unit definition and may also define a dimension.
* `<dimension></dimension>` - Represents a dimension definition.
* `<prefix></prefix>` - Defines a prefix.
* `<constant></constant>` - Defines a constant.

##Attributes
Elements have sub-elements and attributes.

###`<unit></unit>`
* `name` - The name of the unit.
* `dimensionality` - The dimensionality of the unit.
* `<alias></aliases>` - An alternate name for the unit, list as many as needed.

###`<dimension></dimension>`
* `name` - The name of the unit.
* `value` - Definition of the dimension if it is derived from other dimensions.

###`<prefix></prefix>`
* `name` - The name of the prefix.
* `value` - The value of the prefix. This is the factor the prefix applies.
* `<alias></aliases>` - Alternate names for the prefix, list as many as needed.

###`<constant></constant>`
* `name` - The name of the constant.
* `value` - The value of the constant.
* `<alias></aliases>` - Alternate names for the constant, list as many as needed.

For examples of each please see the XML files in the [master branch](../blob/master).