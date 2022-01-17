## Goal of this iteration
In the previous itartion, we learned:
* How to create a grammar,
* How to write a tokenizer,
* Then we concluded with a parser that generated (CST) Concrete Syntax Trees.

As this was a rather heavy menu, the decision was taken to cover only a tiny subset of TOML.  
In this iteration, we raise our ambitions and aim cover more TOML data types.

In summary here are the TOML features that will be covered in this iteration:  
:white_check_mark: Comments \
:white_check_mark: Key-value pairs (single)\
:white_check_mark: Boolean type\
:white_check_mark: Basic double quote strings without escape chars\
✔️ : Basic single quote strings\
✔️ : Triple quote strings without escape chars (single line, multi-lines)\
:x: Dotted Keys)\
✔️ : Table sections (simple key)\
:x: Table sections (dotted key)\
✔️ : Integer type (decimal, hexadecimal, octal and binary formats) \
✔️ : Float type \
:x: String type (escaped, multi-line,...) \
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
* The tokenizer; and then,
* The parser.

## Upgrading the grammar..
The file `toml_grammar.rb` was upgraded to match our new objectives:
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
