_Abstraction is selective ignorance_  
(Andrew Koening, Barbara Moo: "Ruminations on C++";  
Addison-Wesley, IBSN: 978-0-201-42339-1, page 9)  

## A Concrete Syntax Tree (CST) example
If one jumps to the [iteration 3 folder](https://github.com/famished-tiger/Rley/tree/master/tutorial/TOML/iter_3), and tries from there the command-line:
```
  ruby toml_demo.rb
```

The script emits a lengthy tree representation of a CST (aka "parse tree").
Here we limit to the 40 first lines:

```
toml
+-- expr-list
    +-- expr-list
    |   +-- expr-list
    |   |   +-- expr-list
    |   |   |   +-- expr-list
    |   |   |   |   +-- expr-list
    |   |   |   |   |   +-- expr-list
    |   |   |   |   |   |   +-- expr-list
    |   |   |   |   |   |   |   +-- expr-list
    |   |   |   |   |   |   |   |   +-- expr-list
    |   |   |   |   |   |   |   |   |   +-- expr-list
    |   |   |   |   |   |   |   |   |   |   +-- expr-list
    |   |   |   |   |   |   |   |   |   |   |   +-- expr-list
    |   |   |   |   |   |   |   |   |   |   |   |   +-- expr-list
    |   |   |   |   |   |   |   |   |   |   |   |   |   +-- expr-list
    |   |   |   |   |   |   |   |   |   |   |   |   |   |   +-- expr-list
    |   |   |   |   |   |   |   |   |   |   |   |   |   |   +-- expression
    |   |   |   |   |   |   |   |   |   |   |   |   |   |       +-- keyval
    |   |   |   |   |   |   |   |   |   |   |   |   |   |           +-- key
    |   |   |   |   |   |   |   |   |   |   |   |   |   |           |   +-- simple-key
    |   |   |   |   |   |   |   |   |   |   |   |   |   |           |       +-- UNQUOTED-KEY: 'title'
    |   |   |   |   |   |   |   |   |   |   |   |   |   |           +-- EQUAL: '='
    |   |   |   |   |   |   |   |   |   |   |   |   |   |           +-- val
    |   |   |   |   |   |   |   |   |   |   |   |   |   |               +-- STRING: '"TOML Example"'
    |   |   |   |   |   |   |   |   |   |   |   |   |   +-- expression
    |   |   |   |   |   |   |   |   |   |   |   |   |       +-- table
    |   |   |   |   |   |   |   |   |   |   |   |   |           +-- std-table
    |   |   |   |   |   |   |   |   |   |   |   |   |               +-- LBRACKET: '['
    |   |   |   |   |   |   |   |   |   |   |   |   |               +-- key
    |   |   |   |   |   |   |   |   |   |   |   |   |               |   +-- simple-key
    |   |   |   |   |   |   |   |   |   |   |   |   |               |       +-- UNQUOTED-KEY: 'owner'
    |   |   |   |   |   |   |   |   |   |   |   |   |               +-- RBRACKET: ']'
    |   |   |   |   |   |   |   |   |   |   |   |   +-- expression
    |   |   |   |   |   |   |   |   |   |   |   |       +-- keyval
    |   |   |   |   |   |   |   |   |   |   |   |           +-- key
    |   |   |   |   |   |   |   |   |   |   |   |           |   +-- simple-key
    |   |   |   |   |   |   |   |   |   |   |   |           |       +-- UNQUOTED-KEY: 'name'
    |   |   |   |   |   |   |   |   |   |   |   |           +-- EQUAL: '='
    |   |   |   |   |   |   |   |   |   |   |   |           +-- val
    |   |   |   |   |   |   |   |   |   |   |   |               +-- STRING: '"Tom Preston-Werner"'
```

It doesn't take long to grasp the following details:
1. The root of the tree is the start symbol (here: toml)
2. To every left-hand side of a rule, a parent node (i.e. a `Rley::PTree::NonTerminalNode`) is constructed
3. To each right-side member a child node is created
4. A child node that corresponds to a non-terminal symbol gets its own children by applying the rule
5. The tree is built from the application of the syntax rules required to match the input string to the start symbol.
6. A child node that corresponds to a terminal symbol is a leaf node and is an `Rley::PTree::TerminalNode` instance.

The advantage, of CST (parse trees) is that they can automatically be constructed.  
On the downside, these tend to be lengthy and deeply nested, making them unwieldy for subsequent processing.  
Furthermore, being derived directly from the rules, they are brittle to grammar changes.

## On AST
An abstract syntax tree, is a custom tree data structure aimed to represent the parse results in a convenient way for the semantic analysis phase.  
Semantic analysis covers topics such as type checking, name resolution, and other prepatory steps before the code generation (or execution).

To simplify matters, an AST could be built from a parse tree (CST) with the following changes:
1. Suppressing the nodes corresponding to separator and delimiter tokens
2. Replace node nesting due to recursive rules by arrays
3. Remove unnecessary intermediate nodes
3. Use custom tree nodes to represent key features of the language being parsed





