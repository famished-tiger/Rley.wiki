## Goal of this iteration
In the previous itartion, we learned:
* How to create a grammar,
* How to write a tokenizer,
* Then we concluded with a parser that generated (CST) Concrete Syntax Trees.

As this was a rather heavy menu, decision was taken to cover a tiny subset of TOML.  
In this iteration, we raise our ambitions and aim cover more TOML data types.

In other words, we retain for the moment a couple of TOML features and leave the rest - ahem ... that's most of the language - out:  
:white_check_mark: Comments \
:white_check_mark: Key-value pairs (single)\
:white_check_mark: Boolean type\
:white_check_mark: Basic double quote strings without escape chars\
✔️ : Basic single quote strings\
✔️ : Triple quote strings without escape chars (single line, multi-lines)\
:x: Dotted Keys)\
:x: Table sections (single and dotted) \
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

## Upgrading the grammar..
