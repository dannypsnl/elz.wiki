Welcome to the elz wiki!
# Introduction
Why we have another programming language(PL)?
Because I can't be satisfied by nowadays PL.
And I think lots of people are.
## Targets of elz
- easy memory management
- a useful type system
- a simple module system
- meta-programming
## Quick Start
### Variable
```rust
let a: num = 1
let mut b = a // b = 2
let c = a + b // c = 2
b = 2 // mutable variable, no problem
a = 2 // immutable variable, compile-time error
b = "string" // b is a num, can't assign a string to it
```
### function
```rust
// Normal function
fn add(lv: num, rv: num) -> num {
  return lv + rv
}
add(1, 2) // work as your expected, 3

// As Operator
@Op
fn +(lv: str, rv: str) -> str {
  return concat(lv, rv) // concat is function for this concept
}
"a" + "b" // "ab"

// Template
fn max<T>(lv, rv: T) -> T
  where has_type(@Op<(T, T) -> bool) // Is a concept, has_type may have different name in real implement
{
  return lv < rv ? lv : rv
}
// More interesting, we can send primitive as template argument
fn len<n>(from, to: Point<n>) -> num
  where typeof(n) = num // typeof is a compile-time function
{
  return to - from
}
// Of course, this example should put the concept on type Point, but for explaining, put in here.
```