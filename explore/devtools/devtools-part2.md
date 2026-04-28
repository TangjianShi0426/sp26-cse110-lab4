# DevTools Part 2

1. The bug was that `num1` and `num2` were strings, so using `+` caused string concatenation instead of number addition.

2. The fix was to convert both values to numbers before adding them: `Number(num1) + Number(num2)`.