This page will record some experimental design about standard library.

# Accessway

All lib std don't need to write `std::ex`, just use `ex`

## lib C

### Usage

Name: `c`

```rust
fn main() {
  let a = str::new("hello")
  let b = str::new(", world!")
  c::strcat(a.c_str(), b.c_str())
}
```