# Final Version
* The compiler now handles most cases required for IR compilation.
* There is still some unsupported syntax that is supported by mainstream C compilers.

# Remaining syntax to be handled in future releases
* if statements without braces
* switch/case
* array literals
* compound literals
* static and const
* unsequenced modification of variables using prefix/postfix increment/decrement
* && only evaluating right side if the left side is true

# Function call handling
* To integrate more easily with the compiler, function calls are handled differently
* It is up to the C compiler used to determine errors in undefined functions at linking time
* Function calls are now grouped together into a single token
