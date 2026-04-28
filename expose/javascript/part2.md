# Part 2

1. Line 12 prints `3`.  
`i` is declared with `var`, so it is function scoped and accessible after the loop.

2. Line 13 prints `150`.  
`discountedPrice` is declared with `var`, so it exists outside the loop and keeps its last value.

3. Line 14 prints `150`.  
`finalPrice` is declared outside the loop and keeps its last assigned value.

4. The function returns `[50, 100, 150]`.  
Each value is multiplied by `(1 - discount)`, which is 0.5.

5. Line 12 causes a ReferenceError.  
`i` is declared with `let`, so it only exists inside the loop.

6. Line 13 causes a ReferenceError.  
`discountedPrice` is declared with `let` inside the loop and is not accessible outside.

7. Line 14 prints `150`.  
`finalPrice` is declared outside the loop and is still accessible.

8. The function returns `[50, 100, 150]`.  
Even though `discounted` is `const`, the array itself can still be modified.

9. Line 11 causes a ReferenceError.  
`i` is declared with `let` and is not accessible outside the loop.

10. Line 12 prints `3`.  
`length` is declared with `const` in the function scope, so it is accessible.

11. The function returns `[50, 100, 150]`.  
Each discounted value is pushed into the array.

12.  
A. `student.name`  
B. `student['Grad Year']`  
C. `student.greeting()`  
D. `student['Favorite Teacher'].name`  
E. `student.courseLoad[0]`

13.  
A. `'3' + 2` → `'32'`  
B. `'3' - 2` → `1`  
C. `3 + null` → `3`  
D. `'3' + null` → `'3null'`  
E. `true + 3` → `4`  
F. `false + null` → `0`  
G. `'3' + undefined` → `'3undefined'`  
H. `'3' - undefined` → `NaN`

14.  
A. `'2' > 1` → true  
B. `'2' < '12'` → false  
C. `2 == '2'` → true  
D. `2 === '2'` → false  
E. `true == 2` → false  
F. `true === Boolean(2)` → true  

15.  
`==` allows type conversion, while `===` checks both value and type. `===` is safer and preferred.

16. 
let statistics = {
  redCars: 21,
  blueCars: 45,
  greenCars: 12,
  raceCars: 5,
  blackCars: 40,
  rareCars: 2
};

for (let key in statistics) {
  if (key[0] === 'r' || statistics[key] % 2 !== 0) {
    console.log(statistics[key]);
  }
}

17. The result is `[2, 4, 6]`.  
Each element is passed into the callback which multiplies it by 2.

18. 
setInterval(function () {
  let d = new Date();
  let time = d.toLocaleTimeString();
  console.log(time);
}, 1000);

19. The output is:
1  
4  
3  
2  

Synchronous code runs first, then setTimeout(0), then setTimeout(1000).