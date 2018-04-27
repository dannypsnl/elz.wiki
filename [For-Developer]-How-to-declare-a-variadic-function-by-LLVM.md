# Purpose

We using LLVM as the backend for Elz. It provides some function like `printf`.

One way that I most like is declared they. But when working with printf, I don't know the way to declare the parameters type like printf has(Because of example all are C++ or ML, I resolve this problem from C API finally).

So I take a long time to researching it, then I found the problem is pretty easy.

When creating the function type, let a final argument be true to open isVaArg.

Code:

```go
printfArgsType := []llvm.Type{
    llvm.PointerType(llvm.Int8Type(), 0),
}
pft := llvm.FunctionType(llvm.Int32Type(), printfArgsType, true)
printf := llvm.AddFunction(c.module, "printf", pft)
```