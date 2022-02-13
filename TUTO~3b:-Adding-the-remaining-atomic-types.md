## Expanding the data type hierarchy

The [toml_datatype.rb](https://github.com/famished-tiger/Rley/blob/master/tutorial/TOML/iter_3/toml_datatype.rb) file starts with the following lines:
```ruby
# Re-use datatypes defined in iteration 2
require_relative '../iter_2/toml_datatype'
```

In other words, we reuse “as is” the data types already implemented in the previous iteration.  
That's a pretty good news.  
Furthermore, the new data classes fit neatly in the existing data type hierarchy:  
 
![Expanded data type hierachy](https://github.com/famished-tiger/Rley/blob/master/www/datatype_hierarchy_b.svg)
Legend:
* In light gray, the classes from iteration 2,
* In light yellow, the new class implemented for the present iteration.

### The QuotedKey class
Earlier, our TOML implementation supported only unquoted keys, this time we want to cover quoted keys as well:
```
"this is a quoted key" = true
```

A quoted key resembles closely to a string, one may be therefore tempted to represent it with a `TOMLString` instance.
This would be incorrect, although quoted keys and strings look similar they differ from a syntax point of view:
- A quoted key may appear on the left-hand side of a key-value pair,
- A string, as a data value, is allowed on the right side only.
Furthermore, they are semantically different: a quoted key is ... a key.




As TOML was designed as a configuration file format, it is not a surprise that it provides a relatively rich set of date and time data values.  

Here are the date / time data types implemented in this third iteration:
| TOML Data type | Examples                                       | Implementation |
|----------------|------------------------------------------------|----------------|
| Boolean        | false, true                                    | TOMLBoolean    |
| Integer        | -42, 0xface, 0o1234, 0b1101001                 | TOMLInteger    |
| Float          | 3.1415, 6.67e-11, +inf, nan                    | TOMLFloat      |
| String         | 'Hello', "world", '''cogito''', """ergo sum""" | TOMLString     |

Missing from TOML data types [spec](https://toml.io/en/v1.0.0) are the date, time data types.  
They will be covered in the next iteration.  
TOML compound data types such as arrays and tables will be fully supported in iteration 4.