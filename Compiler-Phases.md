### Introduction
  
Compilation is split up into phases. These phases are designed specifically to allow Hawk to process massive projects with thousands of large files, without totally smashing the ram. To accomplish this, only one file or ast should be held in memory at a time, though these phases will allow for some parallel processing to occur.

## Phases  
**Main Phase**  (Configuration, phase execution)  
   _0)_ Initial  
  
**Broad Phases**  (Metadata collection, transformation, and validation)  
_1)_ Metadata Collection  
_2)_ Name Checking  
_3)_ Broad Type Inference  
  
**Narrow Phases**  (AST validation, transformation, and output)  
   _4)_ Narrow Type Inference  
   _5)_ Type Checking  
   _6)_ Code Generation  
  
**Other**  
   _L)_ Binary Generation/Error Reporting & Clean-up  

Note: For now, Hawk is too young too have an optimization phase, but at some point, an optimization phase can be implemented before code gen.  

Phases 1-3 are broad phases, and phases 4-6 are narrow phases. Phase 0 consists of initial compiler routines. Phase L, the last phase, is in charge of wrapping things up, generating binaries, reporting errors, and do clean-up of unnecessary temporary files. A broad phase passes through the whole module list. A narrow phase works on a currently loaded module, and are done together with other narrow phases.

This article assumes that the project manager has downloaded and setup dependencies properly, and that hkc will track those dependencies and consider them with other dependencies during tasks such as name checking and type checking. If included, this would be phase 0.


## Phase 0: Initial Setup

First, the compiler searches the current working directory for a project configuration file. This gives a compiler configuration, which has information like project name, version, source directories, external dependencies, compilation flags, and etc. A CompilerState is then constructed using this configuration information. This effectively "loads" the compiler.  

## Phase 1: Metadata Collection
  
While headers are a very useful source of information for a compiler, they are a burden for the programmer.Most modern languages do away with headers, and simply collect and store their own metadata. Hawk follows this trend. Metadata is an expressionless form of the ast. This is a lightweight way to store information about a module. Metadata is stored in a local sqlite database, which simplifies later stages.

File by file, a metadata parser is run on source code, which produces an expressionless form of the syntax tree. This information is enough to fill the local sqlite db on disk. Once all the files are parsed, all the metadata is now loaded onto disk in that db. While it might be faster to load this data into memory, Hawk intends to support large projects, and storing metadata on disk is the fastest way to cache a large amount of information about the source code.

Each source file is also stored and time-stamped into the db. After the initial metadata collection, a secondary collection is run over this source again. The code is once again parsed, but this time with an op-table generated from the db. Previously, a basic op-table was used and the result was pretty much thrown away. Instead, the syntax tree will have valid expressions that need to be proven with name-checking and type-checking. This is the last time any file will be parsed, and the end result is a set of expressions that need to be name-checked and type-checked.
 
## Phase 2: Name Checking
  
Ensuring each name in an expression ast has been declared is the next task. With the names of all the module items cached in metadata, is is now possible to traverse the expressions in the syntax ast and validate that all the names are declared, at least in a higher scope.  
  
Each module in the database can now be name-checked in a few simple steps.
The steps for each module are as follows...  
1) Load the current module from db. Gather item names into a dictionary (use a suffix tri), for quick name-checking.
2) Load each dependency and place item names in the dictionary as well.
3) Traverse the tree with a stack of scopes, each scope being a binary tree where names introduced in that scope are inserted. When validating a name, if the name isn't in the scope or the dictionary in that order, then the name doesn't exist.
4) Collect a list of all the names that don't exist for an error report. If no name are found to be non-existent, then the all the expressions are proven to exist.

Typically, the name validation needs to keep track of some state. The main concern for expressions are the introduction of functions and variables into the scope. To manage this, a stack of scopes can typically be kept, and a scope can simply be a binary tree of names.

(overloaded function names?? name shadowing and renaming??)

## Phase 3: Type Inference - Broad

Now, it's time to figure out the types not given for items like functions and variables. Since typing is an automatic, optional facility, the compiler can infer the types for a given symbol to a certain degree. Type inference algorithms are fairly complex, but essentially they carry a table of names to types and use the table to reason type signatures of functions and variables.

Basically, the steps for each file are as follows:
1) Parse a module, get list of items.
2) Discard the items with a known type, updating the metadata to have that type. Types will be kept as (Maybe Type.Valid) until later in the phase.
3) Run that item set through a type inference algorithm that will infer as much type as available, and produce errors when it runs into a problem.
4) Repeat steps 1-3 until the last module is run through.
5) If there are errors, report them, otherwise, go through each metadata file and upgrade it to MetaSyntax.Typed. (maybe be a way around this)

## Phase 4: Type Inference - Narrow
This is the first phase of the narrow phases. The goal of narrow type inference is to fill out the types of the expressions in a module. With fully type metadata, this part is a piece of cake, and basically just involves running type inference over the tree, and then upgrading the ast from valid to typed.

## Phase 5: Type Checking
With a fully typed ast, we can now check the ast and ensure that all the types are unified completely. I'll leave the nitty gritty bits of type checking for another article.

## Phase 6: Code generation
Now that the module has passed name and type checkers, it is time convert the syntax ast into llvm ast and produce .ll files.

## Phase 7: Binary Generation
With a .ll file produced for each .hk file, the .ll files can be further compiled to .o files and linked together as either an executable or a library.