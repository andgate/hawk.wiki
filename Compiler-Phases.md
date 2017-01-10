### Introduction
  
Compilation is split up into phases. These phases are designed specifically to allow Hawk to process massive projects with thousands of large files, without totally smashing the ram. To accomplish this, only one file or ast should be held in memory at a time, though these phases will allow for some parallel processing to occur.
  
## Phase 1: Metadata Collection
  
While headers are an very useful source of information for a compiler, they are a burden for the programmer.Most modern languages do away with headers, and simply collect and store their own metadata. Hawk follows this trend. Metadata is an expressionless form of the ast. This is a lightweight way to store information about a module. Essentially, metadata collection enables quick access to the properties of an item, such as name and type. This is required by later phases.  

Metadata Collection is a process that is applied to each source file, and is easily done in parallel.  
a) Parse the file with a special metadata parser, resulting in a Module.Meta ast.  
b) Rename to items to their fully qualified forms.  
c) Generate any necessary metadata information, such as dependencies, name index, etc.  
d) Serialize the the Module.Meta ast to the metadata tmp directory, using the module's full pathname as the filename.  
  
This is intended to be done with JSON, but a sqlite database may turn out to be more appropriate.  
  
With the temporary metadata directory is filled up, the compiler is ready for the next phase. 
  
## Phase 2: Name Validation
  
Ensuring each name in an expression ast has been declared is the next task. With the names of all the module items cached in serialized metadata, is is now possible to traverse the expressions in the syntax ast and validate that all the names are declared, at least in a higher scope.  
  
Each source file can then be processed one at a time. However, since none of the metadata will change during this phase, this phase is open to parallelization. This phases only validates names.  
The steps for each file are as follows...  
1) Parse a given file to get a syntax ast.  
2) Pull in the metadata for that given file, and then pull in the metadata for all the dependencies. The dependency pull needs to be smart, and not pull dependencies that have been pulled in yet.  
3) Lookup all the names of all the items in metadata, and collect them in a suffix trie.  
4) Traverse the tree, checking names suffix trie, and failing if not exactly one match is found. Also, renaming terms as needed.  

Typically, the name validation needs to keep track of some state. The main concern for expressions are the introduction of functions and variables into the scope. To manage this, a stack of scopes can typically be kept, and a scope can simply be a trie of some names. Typically, when checking a name, all of the scopes will be checked before the suffix trie is hit.  