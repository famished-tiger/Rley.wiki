## TOML atomic data types

Here are the basic data types implemented in this second iteration:
| Data type | Examples                                       | Implementation |
|-----------|------------------------------------------------|----------------|
| Boolean   | false, true                                    | TOMLBoolean    |
| Integer   | -42, 0xface, 0o1234, 0b1101001                 | TOMLInteger    |
| Float     | 3.1415, 6.67e-11, +inf, nan                    | TOMLFloat      |
| String    | 'Hello', "world", '''cogito''', """ergo sum""" | TOMLString     |

Missing from TOML data types [spec](https://toml.io/en/v1.0.0):
* Date, time data types,
* Arrays as data types,
* Tables as data types.
They will be covered in the next iteration.



