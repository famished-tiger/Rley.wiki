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
In practice, it is much more convenient to rely on the **Builder** design pattern and its simple DSL to create our first grammar.\
In that option, the grammar construction is a two-step process:
1. Create a builder object with the `Rley::grammar_builder` method and provide it a block code that specifies the grammar to generate...
2. ... then ask the builder object to generate the desired grammar.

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
The DSL in use in the block relies on two principles:
1. Terminal symbols are declared first with the `add_terminal` method before one specifies syntax rules;
2. The first rule is considered as the main (i.e. top-level) rule.

### Declaring terminal symbols
The `add_terminals` method can take a variable number of arguments.\
So, the following line code:
```ruby
  add_terminals('UNQUOTED-KEY', 'EQUAL', 'BASIC-STRING')
```
could be equally be rewritten like this:
```ruby
  add_terminals('UNQUOTED-KEY')
  add_terminals('EQUAL')
  add_terminals(BASIC-STRING')
```
Good to know:
* The arguments of `add_terminals` method are String objects, each one being a nome of a terminal grammar symbol.
* Terminal symbols can be declared in any order (i.e. Rley doesn't impose some ordering)
* Terminal symbols can be any combination of upper or lower case characters. In the above example, we took the convention to write the terminal symbols with capital letters. There is nothing compulsory there, the purpose of this convention is to create a visual cue that helps us to distinguish between terminals and non-terminals. Feel free to follow any other style. Note however, like **Ruby**, Rley is case sensitive.
* Any symbol that occurs in a grammar rule and that was not declared previously with `add_terminals`, is categorized as a non-terminal.


### Specifying grammar rules
TODO