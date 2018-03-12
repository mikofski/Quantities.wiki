Welcome to the Quantities wiki!

This will serve as source for documentation until `gh-pages` are generated.

# Contents
* [Introduction](#introduction)
* [API](#api)
* [Installation](../blob/master/README.md#installation)
* [Usage](../blob/master/README.md#usage)
* [Units Definition File](Units-Definition-File)

# Introduction
[Quantities](http://www.mathworks.com/matlabcentral/fileexchange/48988-mikofski-quantities) is an units and uncertainties package for MATLAB. It is inspired by [Pint](http://pint.readthedocs.org/en/0.6/), a Python package for quantities. Quantities can be used as doubles in any operation, and the units and uncertainty of the quantity will be propagated appropriately.

Please use the links in the sidebar or in the [Contents](#contents) to navigate this wiki. Start with the [installation](../blob/master/README.md#installation) and [usage](../blob/master/README.md#usage) links then refer to the [API](#api) as needed. Please feel free to report [issues](../issues) and pull requests are welcomed. 

# API
The API is consists of five user defined classes that subclass the [MATLAB builtin double class](http://www.mathworks.com/help/matlab/ref/double.html) and one [containers.Map](http://www.mathworks.com/help/matlab/ref/containers.map-class.html) that serves as a registry for instances of the Quantities classes. The API details the most used properties and methods of each of the Quantities classes.

* [Unit Registry](Unit-Registry)
* [Quantity](Quantity)
* [Unit](Unit)
* Dimension
* Constant
* Prefix
