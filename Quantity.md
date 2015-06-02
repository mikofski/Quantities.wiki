A quantity is a new user defined class that overloads the [MATLAB builtin double class](http://www.mathworks.com/help/matlab/ref/double.html). A quantity is represented by an average value, a measure of uncertainty and units. Quantities overload many double methods to propagate units and uncertainty.

#Properties

* **`average`** <*`double`*> - The mean value of the quantity.
* **`variance`** <*`double`*> - A measure of the uncertainty of the quantity.
* **`stdev`** <*`double`*> - The square root of the variance.
* **`relative`** <*`double`*> - Standard deviation relative to the average.
* **`units`** <*[`Quantities.unit`](Unit)*> - The units of the quantity.

#Methods

##Constructor
The constructor can be used to include uncertainty either as variance or standard-deviation. Otherwise the common way to create a quantity is to propagate it with a unit.

    Quantities.quantity(average[,stdev][,units][,variance])

* **`average`** <*`double`*> - The mean value of the quantity.
* **`stdev`** <*`double`*> - The standard deviation of the quantity.
* **`units`** <*[`Quantities.unit`](Unit)*> - The units of the quantity.
* **`variance`** <*`double`*> - If variance is given, it will trump `stdev`.

A quantity can be initiated with either a standard deviation or a variance. If both are given the variance will be used, and the argument input provided for the standard deviation will be ignored.

###Examples
Create units from the unit definitions in the [unit registry](Unit-Registry):

    >> ureg = Quantities.unitRegistry;

Use the constructor to specify uncertainty:

    >> x = Quantities.quantity(3.21,0.456,ureg.m)
    x = 3.21 ± 0.456 [meter];

Create a quantity from a double by propagating units:

    >> y = 3.21 * ureg.m
    y = 3.21 ± 0 [meter];

Define arbitrary dimensions and units and add them to the unit registry:

    >> bar_dim = Quantities.dimension('bar',1)
    bar_dim = dimension with properties:
              name: 'bar'
             value: 1
        dimensions: {'bar'}
           degrees: 1
       double data: 1
    >> ureg('bar_dim') = bar_dim % add to unit registry

    >> foo_unit = Quantities.unit('foo',bar_dim,1,0)
    foo_unit = foo [bar] = 1 [foo]
    >> ureg('foo_unit') = foo_unit % add to unit registry

    >> foobar = Quantities.quantity(3.21,0.456,foo_unit)
    foobar = 3.21 ± 0.456 [foo];

##As Quantity
Static method to represent units and doubles as quantities if necessary.

    Quantities.quantity.as_quantity(value)

* **`value`** <*`unit`*, *`double`*> - Value to be represented as a quantity.

##To Base
Converts quantities to their base units.

    Quantities.quantity.to_base

###Example

    >> d = 3*ureg.km
    >> d.to_base
    ans = 3000 ± 0 [meter];

Quantities are always converted to base during operations.

    >> t = 0.5*ureg.hour
    >> speed = x/t
    speed = 1.66667 ± 0 [meter*second^-1];

##Convert
Convert the quantity to the specified units.

    converted_quantity = old_quantity(new_units)

**`new_units`** <*[`Quantities.unit`](Unit)*> Specify units to convert old quantity into.

###Example

    >> speed.convert(ureg.mile/ureg.hour)
    ans = .72823 ± 0 [hour^-1*mile];

#Overloaded Methods
Some basic operations and functions have been overloaded to propagate units and uncertainty.

##Operations
The following operations are currently overloaded.

|bitwise  |matrix    |transcendental|unary    |
|---------|----------|--------------|---------|
|`plus`   |          |`sin`         |`uplus`  |
|`minus`  |          |`cos`         |`uminius`|
|`times`  |`mtimes`  |`tan`         |         |
|`power`  |`mpower`  |`log`         |         |
|`sqrt`   |          |`log2`        |         |
|`rdivide`|`mrdivide`|`log10`       |         |
|`ldivide`|`mldivide`|              |         |

> `plus`, `minus`, `times`, `mtimes`, `power`, `mpower`, `sqrt`, `rdivide`, `mrdivide`, `ldivide`, `mldivide`, `uplus`, `uminius`, `sin`, `cos`, `tan`, `log`, `log2` and `log10`

Units must retain dimensionality or be dimensionless as necessary.

    >> sqrt(3*ureg.m*ureg.m)
    ans = 1.73205 ± 0 [meter];

Transcendental functions must be dimensionless.

    >> sin(45 * ureg.degree)
    ans = 0.707107 ± 0 [dimensionless];

    >> sin(0.125 * ureg.turn)
    ans = 0.707107 ± 0 [dimensionless];

    >> sin(3 *ureg.m)
    Error using Quantities.quantity/sin (line 284)
    Sine argument must be a dimensionless unit, IE: radians, degrees, etc.

##Reference
Other overloaded functions provided functionality for referencing and manipulating arrays of quantities.

> `char`, `disp`, `transpose`, `ctranspose`, `subsref`, `subsasgn`, `horzcat`, `vertcat` and `cat`

