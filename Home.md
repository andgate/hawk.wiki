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
Parsing with alex/Earley  
Database with Acid+Ix+Lens  
AST Analysis with Bi-Plate (and possibly bound)  

**Language changes**  (these are just proposals)   
Introduce notation for a lifetime system.  
Develop a macro system useful enough to move most of the syntax into the base library.  
Introduce flow-based programming and a flow checker as well.  
Low-Level Interface system for calling out to libraries, system, etc?

With a lifetime checker, a macro system, and a flow checker, there are three compile-time systems that can be added onto Hawk.