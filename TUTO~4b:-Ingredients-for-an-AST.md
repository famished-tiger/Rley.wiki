_Abstraction is selective ignorance_  
(Andrew Koening, Barbara Moo: "Ruminations on C++";  
Addison-Wesley, IBSN: 978-0-201-42339-1, page 9)  

## Please, give me an example of Concrete Syntax Tree (CST)
If one jumps to the [iteration 3 folder](https://github.com/famished-tiger/Rley/tree/master/tutorial/TOML/iter_3), and tries from there the command-line:
```
  ruby toml_demo.rb
```

The script emits a lengthy tree representation of a CST (aka "parse tree").
Here follows the first lines:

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



