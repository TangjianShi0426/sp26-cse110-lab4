# Part 1

1. Line 9 prints: `values added: 20`.  
This is because `result` is declared using `var`, which is function scoped, so it is accessible inside the entire function.

2. Line 13 prints: `final result: 20`.  
Since `var` is function scoped, `result` is still accessible outside the if block.

3. You should not use `var` because it is function scoped instead of block scoped. This can lead to unexpected behavior, bugs, and variable conflicts, since variables can be accessed outside of the block they are defined in.

4. Line 9 prints: `values added: 20`.  
The variable `result` is declared with `let` and is accessible within the if block.

5. Line 13 causes a ReferenceError.  
`result` is declared with `let` inside the if block, so it cannot be accessed outside that block.

6. The code throws a TypeError before printing anything.  
`result` is declared as `const`, so it cannot be reassigned. The line `result = num1 + num2` causes the error.

7. Line 13 does not execute because the program already threw an error earlier.  
The const variable `result` cannot be reassigned.