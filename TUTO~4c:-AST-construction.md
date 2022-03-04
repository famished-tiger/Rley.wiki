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
It is through this configuration line, that the parser -more precisely, one `Rley::Engine` instance- will instantiate the builder-.

### When does Rley instantiate an ASTBuilder?
Rley creates a builder object after it succeeded to **recognize** the input. Remark: by recognize, we mean that the input has been found to be conformant to grammar rules.  
Just after the "recognize" phase, Rley traverses the raw parse results and for every grammar rule used used successfully in the parse process, a reduce method is called.

### How are the reduce methods called?




