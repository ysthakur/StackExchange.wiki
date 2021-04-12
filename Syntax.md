Commands are read and executed from left to right. For example, executing `sdS` would work like this, assuming the main stack is `{ {} {{}{}}}`:
```
Initial stack:
{}      //Call this Alice
{{}{}}  //Call this Bob

Execute s (swap top two elements)
{{}{}} //Bob
{}     //Alice

Execute d (duplicate the top element)
{{}{}} //Bob's clone
{{}{}} //Bob
{}     //Alice

Execute S (swap the first and third elements)
{}     //Alice
{{}{}} //Bob
{{}{}} //Bob's clone
```

There are three structures used for control flow:
- Loop - A list of commands within square brackets (`[]`) will run until the top stack is empty. For example, `[B]d` keeps loading stacks from the bottom until it finds an empty one, then it sends the empty stack back to the bottom.
- Recurse into top stack - A list of commands within parentheses (`()`) will execute treating the top stack as the main stack. For example, `e(ee)` with an initial stack of `{ }` will yield `{ {{} {}} }` (`e` pushes an empty stack).
- Try-catch - Two lists of commands within curly braces (`{}`), separated by a pipe (`|`). If the first list of commands results in an error, the second list of commands will be tried (on the original stack). Thus `{p|e}` will push an empty stack (`e`) because you can't pop (`e`) an element from an empty stack.

Here are some of Stack Exchange's commands:

| Command | Stack (before)           | Stack (after)           | Description
|---------|--------------------------|-------------------------|------------
| 1-9     | {a0, a1, ..., an, ...s}  | {an, a1, ..., a0, ...s} | Swap the nth stack (0-indexed) with the top stack
| d       | {a, ...s}                | {...s, a}               | Send the top element to the bottom
| u       | {...s, z}                | {z, ...s}               | Bring the bottom element to the top
| D       | {a, ...s}                | {a, a, ...s}            | Duplicate the top stack
| p       | {a, ...s}                | s                       | Discard the top stack
| P       | {{a, ..., z}, ...s}      | {z, ..., a, ...s}       | Dump top stack's elements onto stack in reverse
| e       | s                        | {{}, ...s}              | Push an empty stack
| r       | {a, ..., z}              | {z, ..., a}             | Reverse the stack
| E       | s                        | {s}                     | Enclose entire stack in a stack
| h       | {a, ...s}                | a                       | Discard all but the top stack
| -       | {a, b, ...s}             | {stackDiff(a, b), ...s} | The difference between the two stacks (this is a bad explanation, look at the [source](https://github.com/ysthakur/StackExchange/blob/main/src/main/scala/Functions.scala#L62))
| M       | {a, b, ...s}             | {longer(a, b), ...s}    | Push the longer of the top two stacks
| c       | {a, b, ...s}             | {{...a, ...b}, ...s}    | Concatenate top two stacks
| (space) | s                        | s                       | No-op