# From recognizer to parser

## It's a recognizer!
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
If you run the script in the same directory where the files `toml_grammar.rb` and `toml_tokenizer.rb` reside, you'll get a minimal output:
```bash
$ ruby recognizer_demo.rb
$ true
```

For the curious, the `result` variable in the above script is assigned a `Rley::Parser::GFGParsing` instance.\
That, in turn, contains a `Rley::Parser::GFGChart` object; such a chart object can become very complex for long input and its manipulation requires a deep understanding of the Earley algorithm.

What we need to get a _real_ parser is a component that translates the chart object into a parse tree.\
This is a responsibility of the class `Rley::Engine`: it acts as a facade interface that simplifies the use of the lower-level Rley classes.
So we are ready to start implementing the parser.

## At least, a parser!
The `TOMLParser` class defines two methods only.

First, the constructor:
```ruby
  def initialize
    # Create a Rley facade object
    @engine = Rley::Engine.new do |cfg|
      cfg.diagnose = true
    end

    # Step 1. Load Lox grammar
    @engine.use_grammar(TOMLGrammar)
  end
```

It merely initialize an `Engine` object, then tell it which grammar to use...

The second method, does the much demanded parsing:
```ruby
  def parse(source)
    tokenizer = TOMLTokenizer.new(source)
    result = engine.parse(tokenizer.tokens)

    unless result.success?
      # Stop if the parse failed...
      line1 = "Parsing failed\n"
      line2 = "Reason: #{result.failure_reason.message}"
      raise SyntaxError, line1 + line2
    end

    engine.convert(result)
  end
```

Except for the error handling, the method bears some resemblance with the demo script of the recognizer.\
But the real magic is the call `engine.convert(result)`: this the step where the `GFGParsing` object is translated into a parse tree.



TODO
