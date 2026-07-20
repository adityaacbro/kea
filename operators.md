# Operators

---

Operators perform operations on values and memory.

---

## Assignment

The assignment operator (`=`) stores a value in memory.

```text
new age: i8

age = 14
```

---

## Arithmetic

| Operator | Description |
|----------|-------------|
| `+`      | Addition    |
| `-`      | Subtraction |
| `*`      | Multiplicat.|
| `/`      |  Division   |
| `%`      |  Remainder  |

Example:

```text
new x: i32 = 10

x = x + 5
```

---

## Comparison

| Operator | Description |
|----------|-------------|
| `==`     |    Equal    |
| `!=`     |  Not equal  |
| `>`      | Greater than|
| `<`      |  Less than  |
| `>=`     |    > or =   |
| `<=`     |    < or =   |

Example:

```text
if x > 5 {

}
```

---

## Logical

| Operator | Description |
|----------|-------------|
| `&&` | Logical AND |
| `||` | Logical OR |
| `!` | Logical NOT |

---

## Bitwise

| Operator | Description |
|----------|-------------|
| `&` | Bitwise AND |
| `|` | Bitwise OR |
| `^` | Bitwise XOR |
| `~` | Bitwise NOT |
| `<<` | Left Shift |
| `>>` | Right Shift |

---

## Memory

| Operator |        Description       |
|----------|--------------------------|
| `new`    |     Allocate memory      |
| `delete` | Release allocated memory |
