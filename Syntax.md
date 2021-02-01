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

There are two structures used for control flow:
- Loop - A list of commands within square brackets (`[]`) will run until the top stack is empty. For example, `[B]d` keeps loading stacks from the bottom until it finds an empty one, then it sends the empty stack back to the bottom.
- Recurse into top stack - A list of commands within parentheses (`()`) will execute treating the top stack as the main stack. For example, `e(ee)` with an initial stack of `{ }` will yield `{ {{} {}} }` (`e` pushes an empty stack).

Here are some of Stack Exchange's commands:

| Command | Stack (before)  | Stack (after)   | Description
|---------|-----------------|-----------------|------------
| s       | {a, b, ...s}    | {b, a, ...s}    | Swap the top two stacks
| S       | {a, b, c, ..s}  | {c, b, a, ..s}  | Swap the top stack with the third stack
| b       | {a, ...s, z}    | {z, ...s, a}    | Swap the top and bottom elements
| d       | {a, ...s}       | {...s, a}       | Send the top element to the bottom
| u       | {...s, z}       | {z, ...s}       | Bring the bottom element to the top
| d       | {a, ...s}       | {a, a, ...s}    | Duplicate the top stack
| e       | s               | {{}, ...s}      | Push an empty stack
| (space) | s               | s               | No-op