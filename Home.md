Welcome to the elz wiki!

# Introduction

Why we have another programming language(PL)?
Because I can't be satisfied by nowadays PL.
And I think lots of people are.

## Targets of elz

- automatic memory management
- a useful type system
- a simple module system
- good meta-programming

## Quick Start

### Variable

```rust
fn main() {
  let a: i32 = 1
  let mut b = a // b = 1
  let c = a + b // c = 2
  b = 2 // mutable variable, no problem
  a = 2 // immutable variable, compile-time error
  b = "string" // b is a i32, can't assign a string to it
}
```

### Function

```rust
// Normal function
fn add(lv: i32, rv: i32) -> i32 {
  return lv + rv
}
add(1, 2) // work as your expected, 3

// As Operator
@op
fn +(lv: str, rv: str) -> str {
  return concat(lv, rv) // concat is function for this concept
}
"a" + "b" // "ab"

// Template
fn max<T>(lv, rv: T) -> T
  where hasT @Op<(T, T) -> bool
{
  return lv < rv ? lv : rv
}

// More interesting, we can send normal value as template argument
fn len<n: i32>(from, to: Point<n>) -> i32 {
  return to - from
}
// Of course, this example should put the concept on type Point, but for explaining, put in here.
```

### Array

In elz, Array represents low-level sequential memory block just like C.
The to reason do this is easy. Because Elz wants an easy interface to low-level language!

Example:

```rust
fn main() {
  let a: array<i32, 3> = [1, 2, 3]
  let b: array<i32, 5> = [0; 5]
}
```

As you see, type array contains its length message. The reason to do this is for a much more strict type system.

So an array's type is `array<element, len: i32>`.

The point at here is Elz consider any generic parameter is a type first unless you say that is others thing.

For example, `len` is `i32`.