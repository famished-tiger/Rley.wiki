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
Well ... not really: consider the following valid and odd looking TOML keyvals:

```
false = true
-3 = 4
3.14 = 2
___ = "underscores"
```
  
Now the question is: how can the tokenizer distinguish between `false` as a key and `false` as a data value?  
The quick answer is: let's introduce a new state, say `expecting_value`.  
When the tokenizer is in the `default` state, it treats `false` as an unquoted key; whereas in `expecting_value` state the lexeme `false` is categorized as a boolean.  
A first implementation attempt could be based on the following rules:  
(*version 1*)
* Tokenizer is in `default` state at initialization
* When it encounters an equal sign (=) then it jumps to the `expecting_value` state
* When a data literal is scanned, the tokenizer returns to its `default` state.

## Enter the arrays
The above logic works fine with the snippet above but fails with the following key-value pair:
```
ports = [ 8000, 8001, 8002 ]
```
As an array may contain multiple data values, the tokenizer must maintain the `expecting_value`state until the closing square bracket `]`.  
Let's attempt a second implementation with an instance variable called `@keyval` and the following rules:  
(*version 2*)
* Tokenizer is in `default` state at initialization  
  @keyval = 0
* When it encounters an equal sign (=) then:  
  @keyval = 1
* When it encounters a left bracket ([) then:  
  @keyval = 2
* When it encounters a right bracket (]) then:  
  @keyval = 0
* When a literal value is scanned then:  
  if @keyval == 1 then @keyval = 0 else do nothing

The next diagram illustrates how the value `@keyval` should change when the tokenizer processes the following key-value pair:
```toml
ports = [ 8000, 8001, 8002 ]
```

```
@keyval evolution
2              +------------------+     
               |                  |
1            +-+                  |
             |                    |
0      ------+                    +-
input: ports = [ 8000, 8001, 8002 ]
```

### @keyval handling: final version

The last rule set works for all the above examples, but fail with the next one:
```
nested_array_of_ints = [ 1, [2, 3] ]
```

To solve the case of nested arrays, the `@keyval` variable should vary as follows:
```
@keyval evolution
3                                  +----+
                                   |    |
2                             +----+    +-+     
                              |           |
1                           +-+           |
                            |             |
0      ---------------------+             +-
input: nested_array_of_ints = [ 1, [2, 3] ]
```

This evolution can be captured with an amended set of rules:  
(*version 3*)
* Tokenizer is in `default` state at initialization  
  @keyval = 0
* When it encounters an equal sign (=) then:  
  @keyval = 1
* When it encounters a left bracket ([) then:  
  @keyval += 1 # increment keyval
* When it encounters a right bracket (]) then:  
  if @keyval > 2 then @keyval =- 1 else @keyval = 0
* When a literal value is scanned then:  
  if @keyval == 1 then @keyval = 0 else do nothing

This rule set can be translated into the following statechart:

![Keyval scanning states](https://github.com/famished-tiger/Rley/blob/master/www/expecting_value_states_v1.svg)

The complexity for supporting genuine-looking unquoted keys demonstrates the huge impact on the tokenizer of lexemes that could be put in more than one lexical category.

---

__Tip__: When designing a language, minimize the use of lexemes common to more than one lexical category.

---

This concludes the presentation of the tokenizer -version 2-. The next installment with cover the parser for iteration 2.