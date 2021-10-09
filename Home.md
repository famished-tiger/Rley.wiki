Parsers turn strings of characters that follown syntax rules into meaningful data structures (like trees, JSON objects, ...).  

**Rley** is a parser with the following features:
- Implementation of the [Earley parsing algorithm](https://en.wikipedia.org/wiki/Earley_parser) that's enough to cope with with left-recursive rules or ambiguous grammars,
- In use in multiple programming language interpreters and NLP projects,
- Provides a DSL for creating grammar rules,
- 100% Ruby code (no C extensions required),
- No runtime dependency outside standard Ruby distribution,
- Clean object-oriented design.



