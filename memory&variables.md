# Memory allocation and variables

---

In Kea, variables are treated as named memory allocations.
The `new` keyword allocates memory according to the specified data type and associates it with an identifier (variable name).
Alternatively, the `delete` keyword releases the allocated memory and the identifier (variable) becomes invalid.

```text
new msg: []u8 = "Hello, World!" # Allocating memory for the new variable `msg`
out(msg)                        # Outputs "Hello, World! to the console
delete msg                      # Releases the memory allocated for the variable `msg`
out(msg)                        # Error: Cannot find variable `msg`
```

---

```text
new age: i8 = 14
```

The above statement:

- Allocates 1 byte of memory.
- Associates the identifier `age` with that memory.
- Stores the value `14` in the allocated memory.

Variables may also be declared without initialization.

*CAUTION: VARIABLES ALLOCATED WITHOUT AN INITIALIZER CONTAIN **INDETERMINATE DATA***

## Constants

Variables are mutable by default.
You can make them immutable using the keyword `const`

```text
new var1: u8 = 15       # Declaring variable `var1`
new const var2: u8 = 20 # Declaring constant `var2`
var1 = 16               # Value of `var1` successfully updated to 16
var2 = 21               # Error: Variable `var2` was declared immutable
```

---
