## What's in the box?

_“There are no solutions. There are only trade-offs.”_  
Thomas Sowell  

In this first iteration, we'll learn how:
* Create a grammar in Rley,
* Write a first tokenizer (aka lexer, scanner); then
* Build a parser and visualize its results.

As this is quite some ground to cover, something has to yield. The trade-off is that we'll deal first with a very limited subset of TOML.

Our objective regarding **TOML** in this iteration will be quite modest: to be able to parse the (very) simple TOML document:

```toml
# This is a TOML document

title = "TOML Example"
enabled = true
```
In other words, we retain for the moment a couple of TOML features and leave the rest out:  
:white_check_mark: Comments \
:white_check_mark: Key-value pairs (single)\
:white_check_mark: Boolean type \
:white_check_mark: Basic strings without escape chars \
:x: Key-value pairs (dotted)\
:x: Table sections (single and dotted) \
:x: Integer type \
:x: Float type \
:x: String type (escaped, multi-line,...) \
:x: Float type \
:x: Simple Arrays\
:x: Arrays: nested; multiline; of Different Types \
:x: Inline Tables \
:x: Array of Tables \
:x: Offset Date-Time, Local: Date-Time; Date; Time 

## Before we start
The source code for this first iteration is located [here](https://github.com/famished-tiger/Rley/tree/master/tutorial/TOML/iter_1).

## Initial grammar
On paper, one could build a `Rley` grammar by hand with provided classes like `Grammar`, `Production`, `NonTerminal` and `Terminal`.\
In practice, it is much more convenient to rely on the `Builder` design pattern and its simple DSL to create our first grammar.
Such a builder object can be created with the `Rley::grammar_builder` method. That new builder object takes a block code for its initialization and with it a grammar can be constructed.

So here's our first TOML grammar (construction):

```ruby
require 'rley'

builder = Rley::grammar_builder do
  # Define first the terminal symbols...
  add_terminals('UNQUOTED-KEY', 'EQUAL', 'BASIC-STRING')
  add_terminals('BOOLEAN')

  # ... then with syntax rules
  rule 'toml' => 'expr-list'
  rule 'expr-list' => 'expr-list expression'
  rule 'expr-list' => ''
  rule 'expression' => 'keyval'
  rule 'keyval' => 'key EQUAL val'
  rule 'key' => 'UNQUOTED-KEY'
  rule 'val' => 'BASIC-STRING'
  rule 'val' => 'BOOLEAN'
end

# Let's build a TOML grammar object
TOMLGrammar = builder.grammar
```

