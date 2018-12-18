Welcome to the seattle-javascript-401d28 wiki!

TDD - Test Driven Development

*Basic steps:

Step 1:  **Red** - Write a test; make it fail.
Step 2: **Green** - Make the test pass using the easiest (and most simple!) code possible.
Step 3:  **Refactor** - Refactor the application code for optimization (and simplicity, if possible), while being sure that all the tests continue to pass.  

Repeat cycle, writing additional tests and code, as necessary.  

Before writing even beginning writing any tests, have a solid idea of what exactly it is you want to accomplish.  For example, if you want to take in user input from a form that asks the question, "what is your name", then does something with that code like returning an alert that says, "hello <username>", then having the basic structure of how you'll organize your code is important so that you can write the appropriate tests.  

So, some basic steps to testing this idea would be to 1.  Write a test that fails the test.  2.  Write application code that will pass the test.  3.  Refactor the code for optimization.  Then, taking into account edge cases, like if someone passes in a number rather than a name "string", then how will we deal with that?  We'll write a test that the code will fail, then write the most basic version of the code that will satisfy the test until it passes.  Then we'll go back again to optimize the application code, making sure the test continues to pass.  

This process is repeated, as needed, until tests continue to pass and code is as DRY and as optimized as possible.

