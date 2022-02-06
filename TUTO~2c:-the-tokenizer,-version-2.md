## Two challenging details
The code of the second version of the tokenizer follows the same general pattern than its predecessor.  
Of course, the support for additional data types, arrays and tables makes the implementation somewhat more complex.  

Two language features complicates the tokenizer and requires extra care:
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
One way to cope with different behavior of the behavior with respect to new lines is to use states.  
The key idea is that in its `default` state, the tokenizer considers new lines as white spaces to ignore. Otherwise, inside a multi-line string, newlines are part of the string text.  
This is rendered in the following statechart:

![Machine state for multi-line strings (v1)](https://github.com/famished-tiger/Rley/blob/master/www/multiline_states_v1.svg)

At initialization, the tokenizer is in the `default` state. In this state, the tokenizer skips -discards- encountered newlines: this is represented by the `newline/skip` transition.  
The detection of the start of a multiline string (''' or """), causes a state transition to the `multiline` state (arrow labelled `start_ml_str`).  
In the state `mutiline`, newlines are scanned as genuine text (`newline/scan` transition).  
The tokenizer leaves that state only it encounters the end of the string (''' or """ delimiter). In that case the tokenizer returns to its `default` state.

We're not yet done: what about a multi-line string like this?
```
str1 = """
       To be or not to be, \
       that is the question.
       """ 
```
TOML specifies that inside a multi-line string a backslash (\\) located just before a newline means that newline must be ignored.  
Hence, the previous string is totally equivalent to:
```
str1 = "To be or not to be, that is the question."
```
This spoils the logic of our state machine. So, here is an improved version:

![Statechart for multi-line string v2](https://github.com/famished-tiger/Rley/blob/master/www/multiline_states_v2.svg)

We added a conditional node that checks whether the character preceding a newline was a backslash (\\) or not.
  
We're not yet done: the text in a multi-line string can be indented. The indentation isn't part of the text and should therefore be removed.  
That's not a big deal, but all this explains the rather long code for just handling multiline strings.

---

__Tip__: If the tokenizer must treat the same input differently, introduce states to delineate these different "modes".

---

## Unquoted keys: an unpleasant surprise
According to the TOML specifications, an unquoted key may consists of:
* ASCII letters,
* ASCII digits,
* underscore and hyphen.

At first, this looks similar to lexical rules for identifiers in programming languages.  
Well ... not really: consider the following valid examples:

```
false = true
-3 = 4
3.14 = 2
___ = "underscores"
```

Besides their awkward look, these key-value pairs are perfectly legit TOML.  
Now the questions is: how can the tokenizer distinguish between `false` as a key and `false` as a data value?
The quick answer is: let's introduce a new state, say `expecting_value`




