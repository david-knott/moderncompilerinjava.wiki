Types

Each symbol in the abstract syntax must have a type, this is either explicitly or implicitly defined at declaration.
The type is either primitive ( int, string, array, record ) or a composite of these using the array or record type.


We must create environments at each scope level for type, function and variable declarations.

Binding is relating a name use to its definition.
-> walk the tree,  processing declarations, for each declaration 
--> transDec(FunctionDec) - entry for function name, new scope, entries for function parameters.
--> transDec(TypeDec)
--> transDec(VarDec)
--> transExp(ForExp) - implicit declaration for loop initializer. ( new scope )


Bindings - checking type and semantic


level.Level

level constructor, creates a new level, this also creates a new frame for that level.
There is a one to one mapping between levels and frames.
When we create a new Semant, we are creating a new level and frame ( in transDec(FunctionDec) second pass )

translate.procEntryExit
This adds the translated fragment to a fragment list 
It also applies some target specific instrictions to the IR.

Semant is passed an Absyn Tree - getTreeFragments
- passes absyn exp into translateExp  ( lots of overloaded methods )
- passes result into translator procEntryExit with level 
- return a translated fragment list ( fragment , frame )


- translateExp has a dispatch overload which tests for type and passes to appropriate overload.
- each overload handles exp differently

varExp ( an expression that contains a variable )
- translates the variable using transVar ( 3 different types of var simple, subscript and field  )
- returns a expty tuple with translated variable and its associated type
note: doesn't really do anthing,  most of the work is done in transVar


transVar
- looks up variable in the variable symbol table
- translate the variable access using the current level ( remember the variable could be defined at a different level )
- returns a expty tuple with translated variable and its associated type



transExp(LetExp)
- translates a let expression. This appears to be the only place where declarations can be made.
- creates a new scope for both the variable / function env and type env.
- processes each declaration
- processes the let body
- disposes of scopes
- returns translated let expression, which is the let body.


transDec(FunctionDec)
- processes a function
- first pass
- determins the function return type from the function result
- creates a label for function, a new level, a new frame, via the level
- inserts this into variable / function env using function name, using formals

- second pass
- processes body of the function
- creates new variable scope ( in function body after all )
- retreives the level from the the variable table using the function name ( correct ? )
- translates all the formals ( retrieved from level )
- inserts all the formal into the variable scope.
- translates the function body using a new semant instance using the new level
- destroys variable scope
- calls translator procEntryExit with new level and translated body
- doesn't return any translated expressions.

