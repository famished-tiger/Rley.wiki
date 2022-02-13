## Objectives
The aim of this iteration is to build a parser capable to deal with the example in the official TOML site.
This will be the last stage before a parser generating an AST (Abstract Syntax Tree).

Here are the TOML features that will be covered here:   
:white_check_mark: Comments\
:white_check_mark: Boolean type\
:white_check_mark: Basic single-line strings\
:white_check_mark: Single-line literal strings\
:white_check_mark: Multi-line basic strings\
:white_check_mark: Multi-line literal strings\
:white_check_mark: Escaped strings\
:white_check_mark: Key-value pairs\
:white_check_mark: Unquoted Keys\
✔️ : Quoted Keys\
✔️ : Dotted Keys\
:white_check_mark: Table sections (simple key)\
✔️ : Table sections (dotted key)\
:white_check_mark: Integer type\
:white_check_mark: Float type \
:white_check_mark: Simple Arrays\
:white_check_mark: Arrays: nested; multiline; of Different Types \
✔️ : Inline Tables \
✔️ : Array of Tables \
✔️ : Offset Date-Time, Local: Date-Time; Date; Time 

__Legend__:  
:white_check_mark: Covered in previous iterations\
✔️ : Covered in this iteration\
:x: Unimplemented

Our goal is simple: to cover the whole TOML language! 

## Grammar changes
### New terminal symbols
* New delimiters: left accolade '{' and right accolade '}' as delimiters for inline tables:
```
point = {x = 2.0, y = 0.5 }
```

* New literal types:
```
odt3 = 1979-05-27T00:32:00.999999-07:00 # Offset date-time
ldt2 = 1979-05-27T00:32:00.999999 # Local date-time
ld1 = 1979-05-27 # Local date
lt2 = 00:32:00.999999 # local time
```

# New/changes production rules
The grammar is expanded to cover the different kinds of keys:
```
  rule('key' => 'simple-key')
  rule('key' => 'dotted-key')
  rule('simple-key' => 'QUOTED-KEY')
  rule('simple-key' => 'UNQUOTED-KEY')
  rule('dotted-key' => 'key DOT simple-key')
```

Some examples of TOML keys:
```
ip = 10.123.211.15.34 # Unquoted key
"greeting" = "Hello, you" # Quoted key
begin.x = 30
end.y = 71 # Dotted key
```

Two rules defining the type of values are added:
```
  rule('val' => 'inline-table')
  rule('val' => 'date-time')
```

The `date-time` non-terminal symbol corresponds to the following new rules:
```
  rule('date-time' => 'OFFSET-DATE-TIME')
  rule('date-time' => 'LOCAL-DATE-TIME')
  rule('date-time' => 'LOCAL-DATE')
  rule('date-time' => 'LOCAL-TIME')
```
The right-hand sides match the date / time literals presented above.

The syntax of inline tables is specified with the following production rules:
```
  rule('inline-table' => 'LACCOLADE inline-table-keyvals RACCOLADE')
  rule('inline-table-keyvals' => 'inline-table-keyvals COMMA keyval')
  rule('inline-table-keyvals' => 'keyval')
```
In plain English:
an inline table is delimited by accolades (braces) and consists of one or more key-value pairs separated by a comma.


Now, here's the complete grammar:
```ruby
builder = Rley::grammar_builder do
  # Define first the terminal symbols...
  add_terminals('COMMA', 'DOT', 'EQUAL', 'LBRACKET', 'RBRACKET', 'LACCOLADE', 'RACCOLADE')
  add_terminals('STRING', 'BOOLEAN', 'FLOAT', 'INTEGER')
  add_terminals('OFFSET-DATE-TIME', 'LOCAL-DATE-TIME', 'LOCAL-DATE', 'LOCAL-TIME')
  add_terminals('QUOTED-KEY', 'UNQUOTED-KEY')

  # ... then with syntax rules
  # Reminder: first found rule is considered to be the top-level rule
  rule('toml' => 'expr-list')

  rule('expr-list' => 'expr-list expression')
  rule('expr-list' => '')
  rule('expression' => 'keyval')
  rule('expression' => 'table')
  rule('keyval' => 'key EQUAL val')
  rule('key' => 'simple-key')
  rule('key' => 'dotted-key')
  rule('simple-key' => 'QUOTED-KEY')
  rule('simple-key' => 'UNQUOTED-KEY')
  rule('dotted-key' => 'key DOT simple-key')
  rule('val' => 'STRING')
  rule('val' => 'BOOLEAN')
  rule('val' => 'array')
  rule('val' => 'inline-table')
  rule('val' => 'FLOAT')
  rule('val' => 'INTEGER')
  rule('val' => 'date-time')
  rule('array' => 'LBRACKET array-values RBRACKET')
  rule('array' => 'LBRACKET array-values COMMA RBRACKET')
  rule('array-values' => 'array-values COMMA val')
  rule('array-values' => 'val')
  rule('date-time' => 'OFFSET-DATE-TIME')
  rule('date-time' => 'LOCAL-DATE-TIME')
  rule('date-time' => 'LOCAL-DATE')
  rule('date-time' => 'LOCAL-TIME')
  rule('table' => 'std-table')
  rule('table' => 'array-table')
  rule('std-table' => 'LBRACKET key RBRACKET')
  rule('inline-table' => 'LACCOLADE inline-table-keyvals RACCOLADE')
  rule('inline-table-keyvals' => 'inline-table-keyvals COMMA keyval')
  rule('inline-table-keyvals' => 'keyval')
  rule('array-table' => 'LBRACKET LBRACKET key RBRACKET RBRACKET')
end

# Let's build a TOML grammar object
TOMLGrammar = builder.grammar.freeze
```

Although, this grammar covers the whole, it will be still changed in the next iteration.  
Future changes will aim the generation of ASTs (Abstract Syntax Trees).
Also, we will introduce  more advanced features to write down production rules.

In the next installment, we'll look at the implementation of the new atomic literal values, namelly the different types of date/time value.

