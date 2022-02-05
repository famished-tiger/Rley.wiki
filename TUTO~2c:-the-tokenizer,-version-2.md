## Two challenging details
The implementation of the previous version of the tokenizer was reasonably simple. 
With the bunch of data types introduced in this iteration, the support for arrays and tables, the new tokenizer is somewhat more complex.  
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

### Multi-line strings, so what...?
Consider the following TOML key-value pair:
```
str1 = """
       To be or not to be, 
       that is the question.
       """ 
```

The string `str1`should consist of two sentences, one per text line.  
To achieve this, the tokenizer shouldn't treat newlines inside a multi-line string as white space(s) to ignore.
One way to cope with different behavior of the behavior with respect to new lines is to resort to a state machine.  
The key idea is that in its `default` state, the tokenizer considers new lines as white spaces to ignore. Otherwise, inside a multi-line string, newlines are part of the string text.  
This is rendered in the following statechart:

![Machine state for multi-line strings (v1)](https://github.com/famished-tiger/Rley/blob/master/www/multiline_states_v1.svg)

Once initialized, the tokenizer is in `default` state. In that state, the tokenizer skips the encountered newlines: this is represented with the `newline/skip` transition.  
When it detects the start of a multiline string (''' or """), this causes a state transition to the `multiline` state.

TODO:

* How to cope with weird key-value pairs like: false = true