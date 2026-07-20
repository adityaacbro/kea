# Data types

---

Data types in **Kea** are primarily based on memory size rather than the kind of data being stored.

## Signed memory types:

| Type |   Size  |
|------|---------|
|  i8  |  8 bits |
|  i16 | 16 bits |
|  i32 | 32 bits |
|  i64 | 64 bits |
| i128 | 128 bits|

## Unsigned memory types:

| Type |   Size  |
|------|---------|
|  u8  |  8 bits |
|  u16 | 16 bits |
|  u32 | 32 bits |
|  u64 | 64 bits |
| u128 | 128 bits|

The sequence operator `[]` creates a dynamically sized sequence of elements of the specified type.
You can use this to make strings:

```text
new msg: []u8 = "Hello, World!"
```
---
