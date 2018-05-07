This page will record some experimental design about standard library.

# Accessway

All lib std don't need to write `std::ex`, just use `ex`

## lib C

Name: `c`

### Purpose

Wrapping C std lib for Elz core developer.

### Usage

```rust
fn main() {
  c::printf("%s\n", c::strcat("hello", ", world!"))
}
```

## lib IO

Name: `io`

### Purpose

Abstract io operation

### Usage

```rust
fn main() {
  let c = io::stdin.read_char()
  io::stdout.write(c)
  io::stdout.flush()
}
```

## lib Filesystem

Name `fs`

### Purpose

Manage file operation

### Usage

```rust
fn main() {
  let fd = fs::open("./config.json") // return fs::File 
  fd.write() // io::Writer trait
}
```

## lib Networking

Name: `net`

### Purpose

Work with network easier

### Usage

```rust
fn main() {
  let ln = net::Listen("tcp://127.0.0.1:8000") // net::Listener
  // net::Connection
  loop let conn = ln.accept() {
    let s = conn.read_while(|c| { c != '\n' }) // read until char is '\n'
    conn.writeln(s)
  }
}
```

## lib Math
## lib OS
## lib Log