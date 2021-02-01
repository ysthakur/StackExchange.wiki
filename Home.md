# Stack Exchange, where it's stacks all the way down

Disclaimer: This has nothing to do with the network of Q&A sites that is also called Stack Exchange.

The only data type in Stack Exchange is a stack. This is all one will ever need, since stacks can be used to represent ordered collections, numbers (using the depth of a stack), and strings (as a stack of stacks representing codepoints).

Here are some ideas for basic operations in Stack Exchange:

- Swapping the two stacks on top
- A construct to loop while the top of the stack is not empty
- Pushing the stack at the top of the stack to the stack below it
- Popping an element from the (main) stack
- Popping an element from the top stack and pushing to the stack beneath it or the other way round (to simulate a tape for TC)
- Applying a set of commands to the top stack (recursing into the top stack)