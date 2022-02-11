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


