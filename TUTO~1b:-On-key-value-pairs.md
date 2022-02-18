The TOML format is centred on key-value pairs. A TOML file is basically a hash (aka map or associative array).  
Therefore, the following line:

```
title = "TOML Example"
```
is not an assignment of the variable `title` with the string value `"TOML Example"`; on the contrary, it is a key-value pair where `title` is the key and the text `"TOML Example"` the associated value.

Keys and values will be implemented with their specific classes `TOMLKey` and `TOMLDatatype`.

