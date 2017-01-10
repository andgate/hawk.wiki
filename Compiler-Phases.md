### Introduction
  
Compilation is split up into phases. These phases are designed specifically to allow Hawk to process massive projects with thousands of large files, without totally smashing the ram. To accomplish this, only one file or ast should be held in memory at a time, though these phases will allow for some parallel processing to occur.  
The phases are:  
   1) Metadata Collection  
   2) Name Validation
   3) Type Inference - Broad Phase
   4) Type Inference - Narrow Phase
   5) Type Checking
   6) Code generation

Note: For now, Hawk is too young too have an optimization phase, but at some point, an optimization phase can be implemented before code gen.

## Phase Progression

The phases progression isn't constant, and changes between 3 and 4.
1) Phase 1 is applied to each file.
2) Phase 2 is applied to each file.
3) Phase 3 is applied to each file.
4) For each file, apply phase 4, 5, 6. 

## Phase 1: Metadata Collection
  
While headers are an very useful source of information for a compiler, they are a burden for the programmer.Most modern languages do away with headers, and simply collect and store their own metadata. Hawk follows this trend. Metadata is an expressionless form of the ast. This is a lightweight way to store information about a module. Essentially, metadata collection enables quick access to the properties of an item, such as name and type. This is required by later phases.  

Metadata Collection is a process that is applied to each source file, and is easily done in parallel.  
a) Parse the file with a special metadata parser, resulting in a Module.Meta ast.  
b) Rename to items to their fully qualified forms.  
c) Generate any necessary metadata information, such as dependencies, name index, etc.  
d) Serialize the the Module.Meta ast to the metadata tmp directory, using the module's full pathname as the filename.  
  
This is intended to be done with JSON, but a sqlite database may turn out to be more appropriate. Anyways, when the temporary metadata directory is filled up, the compiler is ready for the next phase. 
  
## Phase 2: Name Validation
  
Ensuring each name in an expression ast has been declared is the next task. With the names of all the module items cached in serialized metadata, is is now possible to traverse the expressions in the syntax ast and validate that all the names are declared, at least in a higher scope.  
  
Each source file can then be processed one at a time. However, since none of the metadata will change during this phase, this phase is open to parallelization. This phases only validates names.  
The steps for each file are as follows...  
1) Parse a given file to get a syntax ast.  
2) Pull in the metadata for that given file, and then pull in the metadata for all the dependencies. The dependency pull needs to be smart, and not pull dependencies that have been pulled in yet.  
3) Lookup all the names of all the items in metadata, and collect them in a suffix trie.  
4) Traverse the tree, checking names suffix trie, and failing if not exactly one match is found. Also, renaming terms as needed.  

Typically, the name validation needs to keep track of some state. The main concern for expressions are the introduction of functions and variables into the scope. To manage this, a stack of scopes can typically be kept, and a scope can simply be a trie of some names. Typically, when checking a name, all of the scopes will be checked before the suffix trie is hit.

(overloaded function names?? name shadowing and renaming??)

## Phase 3: Type Inference - Broad Phase 

Now, it's time to figure out the types not given for items like functions and variables. Since typing is an automatic, optional facility, the compiler can infer the types for a given symbol to a certain degree. Type inference algorithms are fairly complex, but essentially they carry a table of names to types and use the table to reason type signatures of functions and variables.

The type inference algorithm will run a bit differently than you'd expect. I don't want to get into the nitty gritty business of type inference here, but the gist of it is that sometimes expressions reference symbols from another module, and that means that type inference has to deal with some dependencies.

Of course, type inference is all about figuring out dependencies: that's how types are essentially inferred. However, in this case, going between dependencies incurs a huge cost: having to load and parse a file, and maybe even keep it in memory.

Basically, the steps for each file are as follows:
1) Parse a module, get list of items.
2) Discard the items with a known type, updating the metadata to have that type. Types will be kept as (Maybe Type.Valid) until later in the phase.
3) Run that item set through a type inference algorithm that will infer as much type as available, and produce errors when it runs into a problem.
4) Repeat steps 1-3 until the last module is run through.
5) If there are errors, report them, otherwise, go through each metadata file and upgrade it to MetaSyntax.Typed. (maybe be a way around this)

## Phase 4: Type Inference - Narrow Phase
## Phase 5: Type Checking
## Phase 6: Code generation