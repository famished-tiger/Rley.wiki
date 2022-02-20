## The challenges
Since our goal is to cover the complete TOML language, this tokenizer version will fill the remaining gaps:
* Recognizing date and time data types,
* Quoted keys,
* Dotted keys; and,
* Inline tables.

## Tokenizing dates and times

A difficulty with the recognition of date datatypes is that they can start the same way.  
Take for instance the three following date literals:
| TOML Data type  | Examples                  |
|-----------------|---------------------------|
| Offset Date-Time| 1979-05-27T00:32:00-07:00 |
| Local Date-Time | 1979-05-27T07:32:00       |
| Local Date      | 1979-05-27                |

The issue is even greater when one realizes that the T delimiter can be replaced by a space character.  
In other words, the literal __1979-05-27 07:32:00__ is a TOML Local Date-Time literal, not a sequence of a Local Time followed by a Local Time.

One way to cope with such potential ambiguities is to use the following heuristic:

---
__Tip__: In case of an ambiguous prefix, match longest possible lexeme first.  
In case of a lexeme that may be the prefix of different tokens, try to match the longest possible lexeme in the first place.  
Example:  
Assume that the tokenizer scans the following characters: `2001`; can we deduce that this is an integer literal?  
Not if it is followed by the sequence `.42`, in that case it is the prefix of the real number `2001.42` (longer literal).  
Therefore, the ordering of match tests in the tokenizer counts: test first that the current input matches a real/float number, then an integer literal.

---

In the case of date literals, the tokenizer should check first whether the input matches an Offset Date-Time; if not, then try to match a Local Date-Time; if not then a Local Date.

## Quoted keys
TOML allows keys to be quoted:
```toml
  "greeting" = "Hello, world!"
 'optimize all' = true
 """triple""" = "quotes"
```

Quoted keys look very closely to string literals, how does the TOML tokenizer make the difference?  
Luckily, we solved a similar situation with [unquoted keys](https://github.com/famished-tiger/Rley/wiki/TUTO~2c:-Tokenizer,-version-2#unquoted-keys-an-unpleasant-surprise) by introducing `default` and `expecting_value` states.  
If in `default` state and the tokenizer encounters a quoted literal, it will categorize the input as a quoted key.

## Dotted keys
Dotted keys are used to define nested keyvals. The dot can be preceded or followed by space characters.  
A dotted key can combine both unquoted and quoted keys.
So the following examples are perfectly valid TOML dotted keys:
```
a.b.c = 1
a. b . d = 2
a."b"  .   "e" = 3
a.".b"."f" = 4
```

The fact that the dot has a special meaning for keys leads to funny consequences.  
Take for instance the following keyval pair:
```
3.14 = "pi"
```
At first sight, the key is the real number __3.14__ ... Wrong!  
The key is __3__ with a sub-key __14__ that is associated with the string "pi".  
In JSON, the equivalent case could be written as:
```json
{
  "3": {
  "14": "pi"
  }
}
```

## Inline tables
TOML allows a shorthand notation for nested key-value pairs.  
The following line:
```toml
origin = { x = 10, y = 23 }
```
breaks the [@keyval logic](https://github.com/famished-tiger/Rley/wiki/TUTO~2c:-Tokenizer,-version-2#keyval-handling-final-version) we devised in the previous version.
As a reminder, the purpose of the `@keyval` instance variable was to separate situations where the tokenizer expects a key from the ones where it expects a value (simple or compound).  
The last example demonstrates that within an inline table, the tokenizer can switch from one mode to another multiple times in the same line.
To further complicate matters, inline tables can be nested; and this calls for a significant alteration of the keyval logic.

This can solved by making use of a __stack__ that keeps track of the keyval values.
In short:
* The instance variable `@keyval` is replaced by the variable `keyval_stack`.
* The top of the stack works like the older `@keyval` variable
* At initialization, the stack has one integer value set to zero (the equivalent of `default` state)
* When the tokenizer finds an opening brace '{', a new zero value is pushed on the stack.
* When it finds a closing brace '}', the current integer value is popped and the previous one becomes the top again.
* Else, the value taken by the top of stack follows the same rules as for the `@keyval` variable.

Having tackled the challenges for the tokenizer, we can jump to the last installment for this iteration.


