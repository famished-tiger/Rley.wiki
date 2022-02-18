## TOML atomic data types

_Atomic_ data types are the ones that cannot be further decomposed into smaller units in TOML.  
Here are the atomic data types implemented in this second iteration:
| TOML Data type | Examples                                       | Implementation |
|----------------|------------------------------------------------|----------------|
| Boolean        | false, true                                    | TOMLBoolean    |
| Integer        | -42, 0xface, 0o1234, 0b1101001                 | TOMLInteger    |
| Float          | 3.1415, 6.67e-11, +inf, nan                    | TOMLFloat      |
| String         | 'Hello', "world", '''cogito''', """ergo sum""" | TOMLString     |

Missing from TOML data types [spec](https://toml.io/en/v1.0.0) are the date, time data types.  
They will be covered in the next iteration.  
TOML compound data types such as arrays and tables will be fully supported in iteration 4.

## The updated TOML Datatype class hierarchy
As shown, in the above table, to each TOML data type corresponds a dedicated class.  
All these classes are descendent from the `TOMLDatatype` class; they form a hierarchy, depicted below.  

![TOMLDatatype hierarchy](https://github.com/famished-tiger/Rley/blob/master/www/datatype_hierarchy_b.svg)

The TOMLDatatype class was intoduced in [iteration 1](https://github.com/famished-tiger/Rley/wiki/TUTO~1b:-On-key-value-pairs#the-toml-datatype-class-hierarchy)

The next class diagram provides an overview of the `TOMLDatatype` class.

Here is a code snippet that illustrates the initialization of `TOMLInteger` objects:

```ruby
dec_value = TOMLInteger.new('42', :dec)
hex_value = TOMLInteger.new('0xfaded', :hex)
oct_value = TOMLInteger.new('0o755', :oct)
bin_value = TOMLInteger.new('00101010', :bin)
```
Remark; the string parameter is the literal value in TOML.

This concludes the implementation of the TOML data types.  
For the curious, the source file can be reached [here](https://github.com/famished-tiger/Rley/blob/master/tutorial/TOML/iter_2/toml_datatype.rb).  
In the next installment, we'll see how to implement a beefier tokenizer that is able to swallow all the data types mentioned here.