## Two challenging details
Given the very limited language covered in iteration, the implementation of the previous tokenizer was reasonably simple.  
With the growing number of data types, the introduction of arrays and tables, the new tokenizer is, without surprise, somewhat more complex.  
But there are especially two features in TOML that complicates the tokenizer implementation:
* Multi-line strings; and,
* Unquoted keys that look like literal values.

## Multi-line strings
TOML supports four kinds of strings, each one with its specific delimiter:
|             | literal | basic |
|:-----------:|:-------:|:-----:|
| single-line |    '    |   "   |
|  multi-line |   '''   |  """  |

* __Literal__ strings have delimiters consisting of one or three simple quotes ('). The text enclosed between the delimiters can read, stored "as is".
* __basic__ strings have delimiters consisting of quotation marks ("). The text enclosed between the delimiters may contain code escape sequences.

Literal and basic strings can be further divided into single-line or multi-line strings.





Explain:
* How to cope with multi-line strings => introduce states
* How to cope with weird key-value pairs like: false = true