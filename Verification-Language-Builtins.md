# Builtin Functions
The verification language has a number of builtin functions that can be used to assist the proofs of a verification condition.

| Function | Parameter Count | Description |
|----------|-----------------|-------------|
|  `old`   | 1 |Returns the value of a variable at function entry |
|  `at`    | 2 | Returns the value of a variable at a certain label |
|`max_int` | 1 | Takes an integral template parameter and returns the maximum representable value by that type |
|`min_int` | 1 | Takes an integral template parameter and returns the maximum representable value by that type |
| `valid` | >= 1 | Checks if a pointer is a valid pointer; valid pointers point to allocated memory, do not point to themselves, and if received as a function parameter, does not point to another pass-by-value parameter |
|`separated`| >= 2 | Checks that two or more pointers do not alias each other |
|`valid_array`| 2 | Takes two parameters, a pointer and an integer `x`, and checks that the pointer is a valid array of at least `x` elements |
| `freed` | >= 1 | Checks that the memory pointed to by a pointer has been freed with `delete` |
|`unchanged`| 1 | Idiom for `param == old(param)` |
| `checked` | 1 | Any arithmetic expressions contained within will automatically pass overflow checks |
| `alias_of` | 2 | Idiom for `&param1 == &param2`, though generates specialized Why3 that is easier to verify |
|   `nth`   | 2 | Takes an integer `x` and `n`, and returns true iff the `n`th bit of `x` is set |
|`is_integral`| 1 | Checks if the type of the parameter is an integral type |
|`is_class`| 1 | Checks if the type of the parameter is a class type |
|`is_pointer`| 1 | Checks if the type of the parameter is a pointer type |
|`is_uint8`| 1 | Checks if the value of a variable is representable by a `uint8_t` |
|`is_sint8`| 1 | Checks if the value of a variable is representable by a `int8_t` |
|`is_uint16`| 1 | Checks if the value of a variable is representable by a `uint16_t` |
|`is_sint16`| 1 | Checks if the value of a variable is representable by a `int16_t` |
|`is_uint32`| 1 | Checks if the value of a variable is representable by a `uint32_t` |
|`is_sint32`| 1 | Checks if the value of a variable is representable by a `int32_t` |
|`is_uint64`| 1 | Checks if the value of a variable is representable by a `uint64_t` |
|`is_sint64`| 1 | Checks if the value of a variable is representable by a `int64_t` |
|`to_uint8`| 1 | Converts the value to a `uint8_t` |
|`to_sint8`| 1 | Converts the value to a `int8_t` |
|`to_uint16`| 1 | Converts the value to a `uint16_t` |
|`to_sint16`| 1 | Converts the value to a `int16_t` |
|`to_uint32`| 1 | Converts the value to a `uint32_t` |
|`to_sint32`| 1 | Converts the value to a `int32_t` |
|`to_uint64`| 1 | Converts the value to a `uint64_t` |
|`to_sint64`| 1 | Converts the value to a `int64_t` |

# Builtin Values

There is an array of builtin integral values of the form `(max|min)_(s|u)int(8|16|32|64)` for grabbing the maximum or minimum value of miscellaneous integral data types (e.g., `max_sint32`).

## Release

This software manual is released as LLNL-SM-2018190.