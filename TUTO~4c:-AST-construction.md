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
Just after the "recognize" phase, Rley traverses the raw parse results and for every grammar rule used successfully in the parse process, a reduce method is called.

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

"reduce_atomic_literal"
"reduce_atomic_literal"
"reduce_keyval"
"reduce__star_none"
"reduce__star_more"
"reduce_toml"






