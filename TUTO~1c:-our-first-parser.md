## Recognizer vs. parser
Don't tell anyone. Contrary to what you might think, the class `Rley::Parser::GFGEarleyParser` isn't a parser!\
This class implements the Earley parsing algorithm which is basically a **recognizer**. A recognizer, tells you  whether or not a given input is syntactically valid.\
_(By the way, many introductions on Earley parsing on the [Internet](https://en.wikipedia.org/wiki/Earley_parser) or in compiler textbooks describe the recognizer part only)._\
A **parser** goes a step beyond, not only it check whether the input complies to the grammar rules, it builds a **useful** data representation of the parse result (mostly a **parse tree**).


### Running the recognizer
Here is the link to the source file of a [demo recognizer](https://github.com/famished-tiger/Rley/tree/master/tutorial/TOML/iter_1).
It reads as follows:
```ruby
require 'rley'
require_relative 'toml_grammar'
require_relative 'toml_tokenizer'

# Sample TOML document to parse
toml_doc = <<-TOML
  # This is a TOML document

  title = "TOML Example"
  enabled = true
TOML

recognizer = Rley::Parser::GFGEarleyParser.new(TOMLGrammar)
tokenizer = TOMLTokenizer.new(toml_doc)
result = recognizer.parse(tokenizer.tokens)
p result.success?
```
