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

## The TOML Datatype class hierarchy
As shown, in the above table, to each TOML data type corresponds a dedicated class.  
All these classes are descendent from the `TOMLDatatype` class; they form a hierarchy, depicted below.  

![TOMLDatatype hierarchy](https://github.com/famished-tiger/Rley/blob/master/www/datatype_hierarchy_a.svg)

### The TOMLDatatype class
The next class diagram provides an overview of the `TOMLDatatype` class.

![TOMLDatatype class](https://github.com/famished-tiger/Rley/blob/master/www/toml_datatype_class.svg)

The class defines an attribute, `value`, that is initialized in its sub-classes by a core Ruby class that represents the corresponding TOML value.  
For instance, the `TOMLBoolean` class will initialize the `value` with the Ruby `true` or `false` according to its TOML counterpart.

Let's look quickly to some methods of `TOMLDatatype`:
* `initialize` method takes two arguments: a String that is the TOML representation of a literal value and an optional Symbol argument that helps to cope with different formats (say, a integer in hexadecimal format).\
Internally, that method calls the protected method `validated_value` that can be overidden in sub-classes.
* `==` method, useful to test the equality between two TOML data values.
* `to_str` returns a text representation of the data value.
* `accept` method, used to implement the `Visitor` design pattern. More on this in iteration 4.

As an example, here is a code snippet that illustrates the initialization of `TOMLInteger` objects:

```ruby
dec_value = TOMLInteger.new('42', :dec)
hex_value = TOMLInteger.new('0xfaded', :hex)
oct_value = TOMLInteger.new('0o755', :oct)
bin_value = TOMLInteger.new('00101010', :bin)
```
Remark; the string parameter is the literal value in TOML.


### [Design note] Is this worth?
Defining a class for every TOML data type that is close its Ruby counterpart, is that not overkill?  
In the context of a TOML parser, it is indeed true that the datatype classes bring limited added value.  
We could live without them...  
But this is less true if your goal is to build a full-fledged programming language interpreter or compiler.  
So, what are pros and cons of using a Datatype class hierarchy?

On the downside, we have:
* More classes to implement
* Some classes may add little functionality compared to the Ruby built-in data types.

Op the advantage side:
* Simplifies tokenizer implementation by hiding transformation details of TOML data literal representation into a Ruby value object. 
* Modularity: improves testability
* Room for adding specific behavior required by your programming language interpreter / compiler. In fact, the `TOMLDatatype` hierarchy can be seen 
as an implementation of the [Adapter](https://github.com/davidgf/design-patterns-in-ruby/blob/master/adapter.md) design pattern.  

This concludes the implementation of the TOML data types.  
For the curious, the source file can be reached [here](https://github.com/famished-tiger/Rley/blob/master/tutorial/TOML/iter_2/toml_datatype.rb).  
In the next installment, we'll see how to implement a beefier tokenizer that is able to swallow all the data types mentioned here.