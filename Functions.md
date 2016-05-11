# Functions
Function notation in Hawk is a very powerful tool. Functions benefit from a powerful type system, pattern matching, guard statements, and even function overloading.

# Intro 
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
Ah, that looks better. While it may seem a bit much for a simple add function, the notation we have here is a very powerful tool for structuring functions. This is because of the notation used for type signatures and the parameter list notation.

## Type signatures
First, let's talk about the notation for type signatures. Borrowed from Haskell, this notation makes it possible to write some very interesting functions. Say we want to write a function that can take a value of any type and just return that value with the same type. That is, we want parametric polymorphism. We can use *type variables* to accomplish this.
```
fn id :: a -> a
| x = x
```
This type signature says "take an type `a` and produce a type `a`". Any lowercase types, except for reserve types like i32, f64, bool, etc., are treated as type variables. While this is only a simple example, it is a good one. Notice, we can also write
```
fn id x = x
```
and the compiler will infer the most generic type possible for `id`, which in this case is `a -> a`. Type signatures are a very powerful way of expression functions, and you can read more about them [in a later section](https://github.com/andgate/hawk/wiki/Type-Signatures).
Let's turn our attention to parameter list declarations, that is, the `| x y` part of the `add` function from earlier. 

## Pattern Matching
This turns out to be a really powerful way to write functions, because it introduces a way for us to *pattern match* on function inputs. Say we want to write the `and` function from boolean logic. With hawk, it's a very simple matter.
```
fn and :: bool -> bool -> bool
| true  true  = true
| true  false = false
| false true  = false
| false false = false
```
What just happened? Most programmers are used to seeing function parameters that are just variables, like `x` or `y`. In Hawk, function parameters are actually patterns that match an input. While variable names will match any input, you can specify specific values for input, like true and false for bools. Of course, you are free to mix and match patterns, so we can refactor`and` to short circuit.
```
fn and :: bool -> bool -> bool
| true x  = x
| false _ = false
```
Notice the use of `_`, which is the wildcard pattern. It will match any input and does not produce a binding. Patterns are very powerful, and you can read all about them in the section on [pattern matching](https://github.com/andgate/hawk/wiki/Pattern-Matching).

## Function Guards
Sometimes, all a function needs to do is a conditional if/else on some input and select some output. The FizzBuzz function is classic example of this. Given some number, x, if x is divisible by three, print "Fizz", If divisible by five, print "Buzz". If divisible by both three and five, print "FizzBuzz". Otherwise, just print the number.
With guards, this kind of function is a piece of cake to write.
```
fn fizzbuzz :: i32 -> String
| n * n % 15 == 0 = "FizzBuzz"
    * n % 3  == 0 = "Fizz"
    * n % 5  == 0 = "Buzz"
    * _           = toString n
```
Guards begin with `*` and consist of a boolean expression, followed by function a function definition. The same function, written without guards would look like...
```
fn fizzbuzz :: i32 -> String
| n = 
  if n % 15 == 0 then
    "FizzBuzz"
  elif n % 3  == 0 then
    "Fizz"
  elif n % 5  == 0 then
    "Buzz"
  else
    toString n
```
Yuck!

## Function Definitions
In Hawk, even the way you define functions has some magic power. While all the functions so far have had definitions that consist of an `=` followed by an expression, that is not the only way to define functions. For instance, the add function could be written as
```
add x y :
  return x + y
```
The difference here is that we used ':', which opens a statement block. In a statement block, we have to explicitly return the `x + y`. On the other hand, using '=' will implicitly return the result of that expression. Both ':' and '=' follow indentation rules that you can read about in the section [on whitespace layout](https://github.com/andgate/hawk/wiki/Whitespace-Layout).
Using '=' is fine for simple functions, but it is almost always better to use `:` for complex procedures. Here is an example for some game's update function.
```
fn updateGame :: f32 -> ()
| deltaTime:
  updateInput deltaTime
  updateGameObjects deltaTime
  renderGameObjects
```
Since the return type of this function is `()`, the unit type, returning is optional.

## Function Overloading
A language like Haskell can't support function overloading. This is because, in Haskell, function type signatures are separate from function definitions. The two are free to float around, and this causes a problem.
```
add :: Int -> Int -> Int
add :: Double -> Double -> Double

... some code ...

add x y = x + y
add x y = x + y
```
Can you tell which type signature goes with which definition? Neither can the compiler. Function overloading is a useful feature of any programming language, and while Haskell has a nice, clean syntax, this has always bugged me. In Hawk, function syntax was designed so type signatures are attached to the rest of the function. While they are optional, this allows for functions to be overloaded. So you can have two functions that share the same name with a different type signature.
```
fn add :: i32 -> i32 -> i32
| x y = x + y

fn add :: f64 -> f64 -> f64
| x y = x + y
``` 

## Conclusion
Hopefully, by now you'll agree that that Hawk provides a very powerful syntax for writing functions. This section has shown how to use type signatures, pattern matching, function guards, and function definitions. You may want to read up on [type signatures](https://github.com/andgate/hawk/wiki/Type-Signatures), [pattern matching](https://github.com/andgate/hawk/wiki/Pattern-Matching), or [whitespace layouts](https://github.com/andgate/hawk/wiki/Whitespace-Layout) for a more complete understanding of these individual features.