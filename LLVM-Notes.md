### Control flow

```llvm
br i1 %cond, label %iftrue, label %iffalse
```

`br` use `%cond`(type `i1`, represent boolean value) detecting jumps to `%iftrue` or `%iffalse`

[ref](https://github.com/f0rki/mapping-high-level-constructs-to-llvm-ir/blob/master/control-structures/if-then-else.rst)

Ref to issue for old design: #67 

```llvm
pattern1Matched:
  %0 = icmp eq i32 %matched, %pattern1
  br i1 %0, label %pattern1Matched, label %pattern2Matched
  ; pattern1
  br label %end
pattern2Matched:
  %1 = icmp eq i32 %matched, %pattern2
  br i1 %1, label %pattern2Matched, label %restPattern
  ; pattern 2
  br label %end
restPattern:
  ; rest pattern
  br label %end
end:
  ; leave match rule
```

for elz code like:

```rust
e: int = 10
match e {
  1 => {
    // pattern 1
  },
  2 => {
    // pattern 2
  },
  _ => {
    // rest pattern
  }
}
```

LLVM IR `select` is for value, for example a c++ code:

```cpp
auto v = c ? 1 : 0;
```

Mapping LLVM code might be:

```llvm
%v = alloca i32
%0 = select i1 %c, i32 1, i32 0 
store i32 %0, i32* %v
```

clang switch

c++

```cpp
int main() {
  int i = 0;

  switch (i) {
  case 0:
    break;
  case 1:
    break;
  case 2:
    break;
  default:
    break;
  }

  int j = i;
}
```

llvm

```llvm
define i32 @main() #0 {
  %1 = alloca i32, align 4
  %2 = alloca i32, align 4
  %3 = alloca i32, align 4
  store i32 0, i32* %1, align 4
  store i32 0, i32* %2, align 4
  %4 = load i32, i32* %2, align 4
  switch i32 %4, label %8 [
    i32 0, label %5
    i32 1, label %6
    i32 2, label %7
  ]

; <label>:5:                                      ; preds = %0
  br label %9

; <label>:6:                                      ; preds = %0
  br label %9

; <label>:7:                                      ; preds = %0
  br label %9

; <label>:8:                                      ; preds = %0
  br label %9

; <label>:9:                                      ; preds = %8, %7, %6, %5
  %10 = load i32, i32* %2, align 4
  store i32 %10, i32* %3, align 4
  %11 = load i32, i32* %1, align 4
  ret i32 %11
}
```
