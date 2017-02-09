### Learn
Learn to write programs in Hawk using this wiki! These pages also serve as the standard specification for Hawk. Hawk is still a prototype in development, and these pages are subject to change at anytime without notice.

1. [Introduction](http://github.com/andgate/hawk/wiki/Introduction)
2. [Comments](http://github.com/andgate/hawk/wiki/Comments)
3. [Modules](http://github.com/andgate/hawk/wiki/Modules)
4. [Variables](http://github.com/andgate/hawk/wiki/Variables)
5. [Functions](http://github.com/andgate/hawk/wiki/Functions)
6. [Control Flow](http://github.com/andgate/hawk/wiki/Control-Flow)
7. [Records](http://github.com/andgate/hawk/wiki/Records)
8. [Whitespace Layout](http://github.com/andgate/hawk/wiki/Whitespace-Layout)



### Things to come  
**Compiler Technology**  
Parsing with alex/Earley  
Database with sqlite through persistence+esqueleto
AST Analysis with Bi-Plate (and possibly bound)  
  
**Language Features**  
whitespace layout  
Strong Type System (type inference, type classes, type vars, etc.)  
Low level, c-like features  
impure functions (statement blocks)  
mutable values  
pointers  
manual memory management  
mixfix operator definitions  
function overload  
Modules do not generate dependency cycles  
  
**Language Change Proposals**  
Hygenic Macros  
Flow checker  
Language Inlining (asm and c for now)
  
Ideally, these proposals can be sorted out while the compiler phases are developed and put together.  