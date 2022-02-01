## Goal of this iteration
In the previous iteration, we learned:
* How to create a grammar,
* How to write a tokenizer,
* Then we concluded with a parser that generated (CST) Concrete Syntax Trees.

As this was a rather heavy menu, the decision was made to cover only a tiny subset of TOML.  
Now, we raise our ambitions and aim to cover more TOML data types.

Here are the TOML features that will be covered here:   
:white_check_mark: Comments\
:white_check_mark: Boolean type\
:white_check_mark: Basic single-line strings\
✔️ : Single-line literal strings\
✔️ : Multi-line basic strings\
✔️ : Multi-line literal strings\
:x: Escaped strings\
:white_check_mark: Key-value pairs\
:white_check_mark: Unquoted Keys\
:x: Quoted Keys\
:x: Dotted Keys\
✔️ : Table sections (simple key)\
:x: Table sections (dotted key)\
✔️ : Integer type\
✔️ : Float type \
✔️ : Simple Arrays\
✔️ : Arrays: nested; multiline; of Different Types \
:x: Inline Tables \
:x: Array of Tables \
:x: Offset Date-Time, Local: Date-Time; Date; Time 

__Legend__:  
:white_check_mark: Covered in iteration 1\
✔️ : Covered in this iteration 2\
:x: For future iterations

### Source code
The source code for this iteration can be found [here](https://github.com/famished-tiger/Rley/tree/master/tutorial/TOML/iter_2).

### Plan for iteration 2
As for iteration 1, We'll touch:
* The grammar in the first place (this installment),
* The TOML data types implementation,
* The tokenizer; and then,
* The parser.

## Upgrading the grammar..

### Supporting more data types
The [TOML Spec](https://toml.io/en/v1.0.0) gives details on the integer and float data types we aim to implement.  
In fact, TOML has surprisingly rich set of datatypes and formats for such a small language. For instance, it supports four distinct string formats.

A side-by-side comparison between the terminals supported in iteration 1 and 2 shows a steep increase in complexity:
| Supported Terminal         | Iteration 1           | Iteration 2                                         |
| ---------------------------|:---------------------:| ---------------------------------------------------:|
| Special signs              | =                     | , = [ ]                                             |
| Single line basic string   | without escaped code  | Escape code supported                               |
| Single line literal string |         :x:           | 'Hello workd'                                       |
| Multi-line basic string    |         :x:           | """Python-style triple quotation marks"""           | 
| Multi-line literal string  |         :x:           | '''triple simple quotation marks'''                 |
| Boolean datatype           | ✔️                    | ✔️                                                  |
| Integer datatype           |         :x:           | ✔️  (decimal, hexadecimal, octal and binary formats)|
| Float datatype             |         :x:           | ✔️                                                  |
| Float infinity             |         :x:           |  ✔️ (inf, +inf, -inf)                               |
| Float Not a Number (NaN)   |         :x:           |  ✔️ (nan, +nan, -nan)                               |
| Unquoted key               | ✔️                    | ✔️                                                 |         

The question that pops to the mind: shall this richness of input tokens have a huge impact on the grammar?
As we shall discover later, the grammar will be mildly impacted.

Let's go for the new grammar (file `toml_grammar.rb`).  
In the previous [iteration](https://github.com/famished-tiger/Rley/wiki/TUTO~1a:-our-first-grammar), we learned that a Rley grammar by declaring first  terminal symbols with the `add_terminals` method.\
So the first lines of our revised grammar look like this:

```ruby
builder = Rley::grammar_builder do
  # Define first the terminal symbols...
  add_terminals('COMMA', 'EQUAL', 'LBRACKET', 'RBRACKET')
  add_terminals('STRING', 'BOOLEAN', 'FLOAT', 'INTEGER')
  add_terminals('UNQUOTED-KEY')

```

Next to the terminals needed for array syntax (i.e. `COMMA`, `LBRACKET`, `RBRACKET`), only two additional terminals are introduced: `INTEGER` and `FLOAT`!.  
How come that so little additional terminal symbols are required?  
The answer lies in the following guideline:\
**Guideline: Deal with the different formats of a given data type in the tokenizer only**  
In other words, it should be the responsibility of the tokenizer to handle the different ways a given data value is represented in the source code and to convert them into one single standard representation to the parser.

What are other required changes in the grammar?
In iteration 1, one had the following grammar rules:
```ruby
  rule('val' => 'STRING')
  rule('val' => 'BOOLEAN')
```

For this iteration, we can predict similar rules for `INTEGER` and `FLOAT` terminal symbols.
That's indeed the case, here are all the rules for the `val` non-terminal symbols:
```ruby
  rule('val' => 'STRING')
  rule('val' => 'BOOLEAN')
  rule('val' => 'array')
  rule('val' => 'FLOAT')
  rule('val' => 'INTEGER')
```
We see that arrays in TOML are also value objects.
Here are for syntaxt rules for arrays:
```ruby
  rule('array' => 'LBRACKET array-values RBRACKET')
  rule('array' => 'LBRACKET array-values COMMA RBRACKET')
  rule('array-values' => 'array-values COMMA val')
  rule('array-values' => 'val')
```
This can be translated in plain English, like this:
Arrays are delimited by square brackets and contain one or more values separated by a comma.\
TOML tolerates a terminating comma, that is, a comma after the last element in the array.
This is embodied in the second rule above.\
The two last rules follows a common pattern for a sequence of one or more items separated by some separator.\

**Rule pattern: list of one or more items separated by a given separator**  
```ruby
  rule('list-items' => 'list-items SEPARATOR item')
  rule('list-items' => 'item')
```

Now, the complete upgraded grammar:
```ruby
builder = Rley::grammar_builder do
  # Define first the terminal symbols...
  add_terminals('COMMA', 'EQUAL', 'LBRACKET', 'RBRACKET')
  add_terminals('STRING', 'BOOLEAN', 'FLOAT', 'INTEGER')
  add_terminals('UNQUOTED-KEY')

  # ... then with syntax rules
  # Reminder: first found rule is considered to be the top-level rule
  rule('toml' => 'expr-list')

  rule('expr-list' => 'expr-list expression')
  rule('expr-list' => '')
  rule('expression' => 'keyval')
  rule('expression' => 'table')
  rule('keyval' => 'key EQUAL val')
  rule('key' => 'UNQUOTED-KEY')
  rule('val' => 'STRING')
  rule('val' => 'BOOLEAN')
  rule('val' => 'array')
  rule('val' => 'FLOAT')
  rule('val' => 'INTEGER')
  rule('array' => 'LBRACKET array-values RBRACKET')
  rule('array' => 'LBRACKET array-values COMMA RBRACKET')
  rule('array-values' => 'array-values COMMA val')
  rule('array-values' => 'val')
  rule('table' => 'std-table')
  rule('std-table' => 'LBRACKET key RBRACKET')
end

# Let's build a TOML grammar object
TOMLGrammar = builder.grammar.freeze
```
In the next installment, we'll look at the way TOML data types are implemented in this tutorial.
