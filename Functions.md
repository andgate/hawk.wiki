A simple function is hawk is declared like this
```
fn add x y = x + y
```
Functions begin with the `fn` keyword, followed by the name of the function, some names for the parameters, and finally the definition starting with an equals sign. However, this is just a simple function that adds two numbers. This isn't a very powerful notation for more advanced functions. We don't even know what type x and y are! Hawk will infer the most general type of x and y for us, but say we want to restrict our add function to only add 32-bit integers.
```
fn add :: i32 -> i32 -> i32 | x y = x + y
```
What's going on here? `i32 -> i32 -> i32` is the type signature of the function, and says that `add` will take two values of type i32 and produce a value of type i32. The type signature is sandwiched between `::` and `|`. The `::` sign means that whatever follows is a type signature. The '|' sign ends the type signature and begins the parameter list. This is all a bit much for one line, so let's clean this up by introducing some new lines.
```
fn add :: i32 -> i32 -> i32
| x y = x + y
```

