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
  
While headers are a very useful source of information for a compiler, they are a burden for the programmer.Most modern languages do away with headers, and simply collect and store their own metadata. Hawk follows this trend. Metadata is an expressionless form of the ast. This is a lightweight way to store information about a module. Essentially, metadata collection enables quick access to the properties of an item, such as name and type. This is required by later phases.  

With a compiler loaded, a list of source dependencies is now available. With that, the compiler can start with metadata generation. Metadata Collection is a process that is applied to each source file, and is easily done in parallel.  
a) Parse the file with a special metadata parser, resulting in a Module.Meta ast.  
b) Rename to items to their fully qualified forms.  
c) Generate any necessary metadata information, such as dependencies, name index, etc.  
d) Serialize the the Module.Meta ast to the metadata tmp directory, using the module's full pathname as the filename.  
  
This is intended to be done with JSON, but a sqlite database may turn out to be more appropriate. Anyways, when the temporary metadata directory is filled up, the compiler is ready for the next phase. 
 
## Phase 2: Name Checking
  
Ensuring each name in an expression ast has been declared is the next task. With the names of all the module items cached in serialized metadata, is is now possible to traverse the expressions in the syntax ast and validate that all the names are declared, at least in a higher scope.  
  
Each source file can then be processed one at a time. However, since none of the metadata will change during this phase, this phase is open to parallelization. This phases only validates names.  
The steps for each file are as follows...  
1) Parse a given file to get a syntax ast.  
2) Pull in the metadata for that given file, and then pull in the metadata for all the dependencies. The dependency pull needs to be smart, and not pull dependencies that have been pulled in yet.  
3) Lookup all the names of all the items in metadata, and collect them in a suffix trie.  
4) Traverse the tree, checking names suffix trie, and failing if not exactly one match is found. Also, renaming terms as needed.  

Typically, the name validation needs to keep track of some state. The main concern for expressions are the introduction of functions and variables into the scope. To manage this, a stack of scopes can typically be kept, and a scope can simply be a trie of some names. Typically, when checking a name, all of the scopes will be checked before the suffix trie is hit.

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