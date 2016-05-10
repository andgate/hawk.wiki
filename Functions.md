A simple function is hawk is declared like this
```
fn add x y = x + y
```
Functions begin with the `fn` keyword, followed by the name of the function, some names for the parameters, and finally the definition starting with an equals sign. However, this is just a simple function that adds two numbers. This isn't a very powerful notation for more advanced functions. We don't even know what type x and y are! Hawk will infer the most general type of x and y for us, but say we want to restrict our add function to only add 32-bit integers.
```
fn add :: i32 -> i32 -> i32 | x y = x + y
```
What's going on here? `i32 -> i32 -> i32` is the type signature of the function, and says that `add` will take two values of type i32 and produce a value of type i32. The type signature is sandwiched between `::` and `|`. The `::` symbol means that whatever follows is a type signature. The '|' sign ends the type signature and begins the parameter list. This is all a bit much for one line, so let's clean this up by introducing some new lines.
```
fn add :: i32 -> i32 -> i32
| x y = x + y
```
Ah, that looks better. While it may seem a bit much for a simple add function, the notation we have here is a very powerful tool for structuring functions. This is because of the notation used for type signatures and the parameter list notation. First, let's talk about the notation for type signatures. Borrowed from Haskell, this notation makes it possible to write some very interesting functions. Say we want to write a function that can take a value of any type and just return that value with the same type. That is, we want parametric polymorphism. We can use *type variables* to accomplish this.
```
fn id :: a -> a
| x = x
```
This type signature says "take an type `a` and produce a type `a`". Any lowercase types, except for reserve types like i32, f64, bool, etc., are treated as type variables. While this is only a simple example, it is a good one. Notice, we can also write
```
fn id x = x
```
and the compiler will infer the most generic type possible for `id`, which in this case is `a -> a`.