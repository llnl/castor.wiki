Castor makes a lot of checks during verification, aside from just the `#pragma` annotations.
Below is a non-exhaustive list of checks that are made during verification of C++ code.

- When reading a variable, Castor verifies that the read is valid.
- When setting a variable, Castor verifies that the write is valid.
- During any signed arithmetic operation, Castor makes overflow checks. If a check fails, a function won't inherently fail to verify, but Castor will not be able to determine the result of aforementioned arithmetic operation. Unsigned arithmetic will overflow in a predictable manner, per the C++ standard.
- During division, Castor verifies that the denominator is non-zero.
- When freeing dynamically-allocated memory, Castor verifies that both the pointer and the data it points to is valid (i.e., it has not already been freed). A check is **not** made to verify that the memory was allocated with `new` and not a pointer to a stack variable, etc.
- When dereferencing a pointer, a check is made to ensure the pointer is not a null pointer.

## Release

This software manual is released as LLNL-SM-2018190.