What is functional programming?  It's a style of writing code.  

Functional programming employs some basic tenants as described here:

* Wrap everything in a function
* Write small, reusable pieces of code
* Call these functions/pieces of code one after another.
** You'll also want to: avoid side effects, write code that is predictable, pure, and practices SOC (Separation of Concerns).

There are some challenges to employing functional programming practices, for instance handling if else statements, truly "reusable" functions, how to be sure passed in data is unchanged when passed in elsewhere, and the like.  Fortunately, there are solutions to these issues (and more) that can be found in FP libraries as JavaSript comes with very few essential functions for this purpose.

One example of FP in JavaScript is the use of higher order functions.  For example, you could use a set of functions that describe an algorithm in a way that is clearer than having multiple lines of loops, if statements, and variables.  