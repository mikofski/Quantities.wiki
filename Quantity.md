A quantity is a new user defined class that overloads [MATLAB builtin double class](http://www.mathworks.com/help/matlab/ref/double.html). Quantities have additional units and uncertainty properties and overload many double methods to propagate units and uncertainty.

Methods
=======

Constructor
-----------
The constructor can be used to include uncertainty either as variance or standard-deviation. Otherwise the common way to create a quantity is to propagate it with a unit.

###Examples
Create units from the unit definitions in the [unit registry](Unit-Registry).

    >> ureg = Quantities.unitRegistry;

Using the constructor.

    >> x = Quantities.quantity(3.21,0.456,ureg.m)
    x = 3.21 ± 0.456 [meter];

Using propagation.

    >> y = 3.21 * ureg.m
    y = 3.21 ± 0 [meter];

Using arbitrary dimension and unit definitions.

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

As Quantity
-----------
Static method to represent units and doubles as quantities if necessary.

To Base
-------
Converts quantities to their base units.

Convert
-------
Convert the quantity to the specified units.

    converted_quantity = old_quantity(new_units)

**`new_units`** <*Quantities.unit*> Specify units to convert old quantity into.

Overloaded Methods
==================
Some basic operations and functions have been overloaded to propagate units and uncertainty.

Operations
----------
Units must retain dimensionality or be dimensionless as necessary.

`plus`, `minus`, `times`, `mtimes`, `power`, `mpower`, `sqrt`, `rdivide`, `mrdivide`, `ldivide`, `mldivide`, `uplus`, `uminius`, `sin`, `cos`, `tan`, `log`, `log2` and `log10`

    >> sqrt(3*ureg.m*ureg.m)
    ans = 1.73205 ± 0 [meter];

For example, transcendental functions must be dimensionless.

    >> sin(45 * ureg.degree)
    ans = 0.707107 ± 0 [dimensionless];

    >> sin(0.125 * ureg.turn)
    ans = 0.707107 ± 0 [dimensionless];

    >> sin(3 *ureg.m)
    Error using Quantities.quantity/sin (line 284)
    Sine argument must be a dimensionless unit, IE: radians, degrees, etc.

Reference
---------
Many overloaded functions provided added functionality for referencing and manipulating arrays of quantities.

`char`, `disp`, `transpose`, `ctranspose`, `subsref`, `subsasgn`, `horzcat`, `vertcat` and `cat`


