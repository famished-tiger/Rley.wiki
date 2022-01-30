## TOML atomic data types

_Atomic_ data types are the ones that cannot be further decomposed into smaller units in TOML.  
Here are the atomic data types implemented in this second iteration:
| Data type | Examples                                       | Implementation |
|-----------|------------------------------------------------|----------------|
| Boolean   | false, true                                    | TOMLBoolean    |
| Integer   | -42, 0xface, 0o1234, 0b1101001                 | TOMLInteger    |
| Float     | 3.1415, 6.67e-11, +inf, nan                    | TOMLFloat      |
| String    | 'Hello', "world", '''cogito''', """ergo sum""" | TOMLString     |

Missing from TOML data types [spec](https://toml.io/en/v1.0.0) are the date, time data types.  
They will be covered in the next iteration.  
Finally, TOML compound data types such as arrays and tables will be supported in iteration 4.

## The TOML Datatype class hierarchy
As shown, in the above table, to each TOML data type corresponds a dedicated class.  
All these classes are descendent from the `TOMLDatatype` class; they form a hierarchy, depicted below.  

![TOMLDatatype hierarchy](https://github.com/famished-tiger/Rley/blob/master/www/datatype_hierachy_a.svg)

### The TOMLDatatype class
The next class diagram provides an overview of the `TOMLDatatype` class.

![TOMLDatatype class](https://github.com/famished-tiger/Rley/blob/master/www/toml_datatype_class.svg)

The class defines an attribute, `value`, that is initialized in its sub-classes by a core Ruby class that represents the corresponding TOML value.  
For instance, the `TOMLBoolean` class will initialize the `value` with the Ruby `true` or `false` according to its TOML counterpart.
