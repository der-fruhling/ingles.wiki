# How to use.
## Notes
* Ingles files should have the extension `.ing`
* `<` and `>` are used to indicate values you need to replace.
* There are example files in the root directory.
## Syntax
`#writer`: Sets the output type. Currently contains: intel_asm  
`#start_func`: Sets the function to start.  
`#text`: Code section.  
`#data`: Data section.  
`#udata`: Uninitialized Data section.  
`#include <filename>`: Include another file.
`a = b`: Sets `a` to `b`  
`a += b`: Adds `b` to `a`  
`a -= b`: Subtracts `b` from `a`  
`a *= b`: Multiplies `a` to `b`  
`a /= b`: Divides `a` by `b`  
`func begin <name>`: Starts a function.  
`func end`: Ends a function  
`call <function>`: Calls a function.  
`exit proc with <code>`: Exits the program. (only works on linux x64)  
`push value <object>`: Pushes `object` to the stack.  
`pop value <object>`: Pops a value from the stack into `object`.  
`read <memory space value> into <object>`: Reads memory into `object`.  
`write <object> into <memory space value>`: Writes `object` into memory.  
`variable <name>: <b(yte)|w(ord)|d(word)|q(word)> set to <value>`: Creates a variable `name` with size `bwdq` and value `value`.  
`variable <name>: <b(yte)|w(ord)|d(word)|q(word)>`: Creates a variable `name` with size `bwdq` and an uninitialized value.  