Parsers turn strings of characters that follow given syntax rules into meaningful data structures (like trees, JSON objects, ...).  
They are found at the core of programming language interpreters or compilers.  

But parsers have their use in other contexts than programming languages.  
For instance, the `chronic` gem hosts a parser that is capable to translate the phrase *3rd thursday this september* into a Ruby Date object.  
Also when you load a YAML or JSON file, behind the scene, a parser is at work to convert the input text into a Ruby representation of the YAML or JSON input.

As shown in the picture below, a parser -in orange color- gets a stream of tokens from a tokenizer (aka scanner, lexical analyzer, lexer) and typically delivers a parse tree (e.g. an abstract syntax tree -AST-).

![](https://github.com/famished-tiger/Rley/blob/master/www/compiler_struct.svg)


