Parsers turn strings of characters that follow given syntax rules into meaningful data structures (like trees, JSON objects, ...).  
They are found at the core of programming language interpreters or compilers.  

But parsers have their use outside than programming language implementations.
For instance, the `chronic` gem hosts a parser that is capable to translate the phrase *3rd thursday this september* into a Ruby Date object.  
Also when you load a YAML or JSON file, behind the scene, a parser is at work to convert the input text into a Ruby representation of the YAML or JSON input.

To understand what is parser, let's examine how it fits into the architecture of a typical compiler (picture below).

![](https://github.com/famished-tiger/Rley/blob/master/www/compiler_struct.svg)

In short, a **parser** gets a stream of **tokens** from a tokenizer and typically delivers a **parse tree** to the next processing stage.

