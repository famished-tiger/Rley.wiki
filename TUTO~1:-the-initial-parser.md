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
In other words, we retain for the moment a couple of TOML features and leave the rest - ahem ... that's most of the language - out:  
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
**Confusion Alert**: Do not confuse the phrase "(non)terminal symbol" with a Ruby symbol!\
Here, the terminology from the formal language theory is in use and a symbol represents a basic unit in grammar rules.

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
* I tried to use as much as possible the symbol names from the official [TOML specification](https://toml.io/en/v1.0.0).


### Specifying grammar rules
Grammar/syntax rules are declared with the `rule` method which takes a Hash, and more precisely, a key-value pair.\
The convention to use here is that:
* The key (a String) represents the **head** of a production rule,
* The value (a String) represents the **body** of that production rule. It consists of a (possibly empty) sequence of grammar symbols.

To make things clearer, let's take an example.
In the [TOML grammar](https://github.com/toml-lang/toml/blob/1.0.0/toml.abnf) from the official specification, there is a rule that determines the syntax of a TOML key/value pair:
```abnf
;; Key-Value pairs

keyval = key keyval-sep val
```
_Note: The official documentation uses the ABNF format defined in [RFC 5234](https://www.ietf.org/rfc/rfc5234.txt)._\
How would that same rule be recast in RGN (Rley Grammar Notation)?
```ruby
  # Key-Value pairs defined in RGN
  rule 'keyval' => 'key keyval-sep val'
```

In fact, that rule is present in our grammar (with one symbol name difference):
```ruby
  rule 'keyval' => 'key EQUAL val'
```
That rule can be translated informally in English as follows:\
_The syntax of a key/value pair in TOML consists of a key followed by an equal sign followed by a value._


#### What, no or-bar (|) !!!?
Looking back to the two last syntax rules from our grammar:
```ruby
  rule 'val' => 'BASIC-STRING'
  rule 'val' => 'BOOLEAN'
```
one detects that they have the same head ('val').\
This is the way in RGN to specify alternative rules. Here, for instance, the two rules can be read as _"a value can be a basic string or a boolean"_.\
In other words, RGN doesn't have the or-bar (|)  shorthand notation.\
This results in less compact, more verbose grammar specifications than for other parsing tools.\
But as we will learn later, there are very good reasons to stick to a simple, uniform syntax for rule declarations.

#### Recursive grammar rules
The alert reader had surely spotted another occurrence of two OR-ed rules:
```ruby
  rule 'expr-list' => 'expr-list expression'
  rule 'expr-list' => ''
```

That's correct. What makes these rules interesting are the following facts:
* The first rule is a left-recursive rule: the symbol being defined (expr-list) appears in the rule body.
* The second rule indicates that it succeeds without consuming an input token.

These two rules form a frequent pattern used to implement a repetition of zero or more elements.  
Therefore, they can be translated in plain English as _"an expression list consists of zero or more expressions"_.  
As we will discover later, RGN provides a convenient shorthand notation for repetition.

## Our first tokenizer
Yes, I've to admit: for years, I wrote tokenizers (lexers, scanners, ...) by hand.\
In Ruby, this is a relatively easy task thanks to the standard `StringScanner` library (more on this later).\
Therefore, I decided not to include lexical analysis functionality in the grammar DSL.

What? No built-in support for lexical rules in Rley?!!!\
Yep.\
This might come as a surprise for those that used PEG (Parsing Expression Grammar) library like Treetop, Parslet, Citrus, ...\
But Rley is not the only kid in town that makes a strict delineation between tokenizing and parsing.  
For instance, the most downloaded TOML library in Ruby is the `tomlrb` gem. That gem uses the Racc parsing library, and this parser generator assumes that the lexical analysis is performed elsewhere.\
_(By the way, the tokenizer (scanner) written in `tomlrb` gem is very clean and demonstrate that there's nothing magic in writing a tokenizer)_.\
While the lack of lexical analysis capability with RGN could be seen as a shortcoming, keeping tokenizing and parsing as separate phases has a number of advantages:
* Modularity,
* No "whitespace noise" in grammar rules,
* Scaleability.

#### Modularity
Consider the following scenario: TOML accepts additional string delimiters (say, like the %q or %Q string literals in Ruby). By keeping the tokenizer separate, one has just to change that part and leave the grammar and parser unchanged.
In the same vein, suppose that TOML now accepts C-style block comments /* Some comment... */, as the tokenizer is typically desgined to leave out comments and non-significant spaces, that new comment style won't break the grammar nor the parser.

#### No "whitespace noise" issue
Remember the grammar rule from the official TOML documentation that specified the syntax of key-value pairs?\

Here it is again:
```abnf
;; Key-Value pairs

keyval = key keyval-sep val
```
One may wonder what's behind the `keyval-sep` symbol?\
Well, the following rule:
```abnf
 keyval-sep = ws %x3D ws ; =
```
The `%x3D` entry is used in ABNF to represent the character with ASCII code 0x3D, that is the '=' sign.
More interesting are the two 'ws' symbols: they refer to yet another rule that stands for "zero or more whitespaces".
This kind of noise also appears in most PEG parsers because their "lexical" rules recognize whitespaces and happily propagate them to higher-level rules.
This ends up with grammars spoiled by these noisy entries put in many places.  
Indeed, think of a programming language and ask yourself where whitespaces could occur in the source code.  
Well, the reply is: almost everywhere. The situation is even worse if that language supports block comments, since they could occur in many places too...

#### Scaleability
With its capability to digest any context-free language, Rley was designed with potential use in NLP (Natural Language Processing) in mind. Given the sheer complexity of lexical analysis in that domain, it would be hopeless to combine the syntax rules with the ones from (morpho)lexical analysis.

Enough self-justification, let's join the road to tokenizer implementation.  
TODO


