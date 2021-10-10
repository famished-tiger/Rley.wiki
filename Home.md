Parsers are used everytime there is the need to turn strings of characters into meaningful data structures (like trees, JSON objects, ...).  
Their emblematic use can be found programming language implementations (where they are part of compilers or interpreters).  
But they essential in other domains as well:
* In domain-specific languages,
*

**Rley** is a parser with the following features:
- Implementation of the [Earley parsing algorithm](https://en.wikipedia.org/wiki/Earley_parser) that's enough to cope with with left-recursive rules or ambiguous grammars,
- In use in multiple programming language interpreters and NLP projects,
- Provides a DSL for creating grammar rules,
- 100% Ruby code (no C extensions required),
- No runtime dependency outside standard Ruby distribution,
- Clean object-oriented design.



