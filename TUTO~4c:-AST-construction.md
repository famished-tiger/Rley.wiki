## The workhorse: ASTBuilder
Rley relies on the __Builder__ design pattern to construct piece by piece an AST.  
The code of `ASTBuilder` class can be consulted [here](https://github.com/famished-tiger/Rley/blob/master/tutorial/TOML/iter_4/toml_ast_builder.rb).  
Before looking on how the building process operates, let's first understand how an ASTBuilder is created in the first place.

### How does Rley instantiate an ASTBuilder?
In the `toml_parser.rb` file one can spot the following lines:
```ruby
  # Implementation of the TOMLParser#initialize method:
  def initialize
    # Create a Rley facade object
    @engine = Rley::Engine.new do |cfg|
      cfg.diagnose = true
      cfg.repr_builder = TOMLASTBuilder # Parse result will be an AST
    end
```
It is through the configuration variable `repr_builder`, that the parser -more precisely, one `Rley::Engine` object- will know which the builder to instantiate.

### When does Rley instantiate an ASTBuilder?
Rley creates a builder object after it succeeded to **recognize** the input.  
Remark: by recognize, we mean that the input has been found to be conformant to grammar rules.  
Just after the "recognize" phase, Rley traverses the raw parse results from the end state backwards to the initial state; for every grammar rule used successfully in the parse process, a __reduce__ method is called.

### How are the reduce methods called?
In short: it is through the rule tag that Rley knows which method to call to construct a piece of an AST.  
Take for instance, the following rule:
```ruby
  rule('keyval' => 'key EQUAL val').tag 'keyval'
```

Its `tag` value is the string `"keyval"`, Rley will call the `TOMLASTBuilder#reduce_keyval` method.  
In other words, Rley applies the logic:
```
   method name = "reduce_" + rule tag
```
Note: this behavior implemented in the `Rley::ParseRep::ASTBaseBuilder#method_name` method and could be overridden in your own ASTBuilder class.  

### In which order are the reduce method called?
Given the fact that Rley traverses the parse result from the end back to the start, the reduce methods are called in the same order that of __bottom-up derivation__. In bottom-up rightmost derivation, one begins with the fully parsed text, and then apply the rules backwards until reaching the start symbol.

Assume that the TOML input to parse is:
```toml
  title = "TOML Example"
```
... with this [TOML grammar](https://github.com/famished-tiger/Rley/blob/master/tutorial/TOML/iter_4/toml_grammar.rb); then the bottom derivation is:

| Sentential form           | Rule to apply              |
|---------------------------|----------------------------|
| UNQUOTED-KEY EQUAL STRING | val => STRING              |
| UNQUOTED-KEY EQUAL val    | simple-key => UNQUOTED-KEY |
| simple-key EQUAL val      | key => simple-key          | 
| key EQUAL val             | keyval => key EQUAL val    |
| keyval                    | expression => keyval       |
| expression                | toml => expression*        |
| toml                      |                            |







