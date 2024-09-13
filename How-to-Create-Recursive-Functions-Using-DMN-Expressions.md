![image](https://github.com/user-attachments/assets/27789fb7-481e-4ec6-bb9b-6d22c236b383)
## Factorial
![image](https://github.com/user-attachments/assets/39221159-1632-435d-a47c-1fb5c4b36b75)
## Fibonacci
![image](https://github.com/user-attachments/assets/fea2edc3-a57b-4331-af3a-faac15066d95)


# Expressions for Copying
## Factorial
```
{ Y: function(f) (function(x) x(x))(function(y) f(function(x) y(y)(x))),  // define a generic function named "Y"
  factorial: Y(function(f) function(n)                                    // using the generic function Y
    if n > 1 then n * f(n-1) else 1),                                     // define the specific function for factorial
  facN: factorial(N)                                                      // invoke the factorial function with argument N
}.facN                                                                    // get the value of the fac4 property
```
## Fibonacci
```
{ Y: function(f) (function(x) x(x))(function(y) f(function(x) y(y)(x))),    // define a generic function
  fibonacci: Y(function(f)                                                  // using the generic Y function
                 function(n)                          
                  if n=2                                                    // define the specific function for fibonacci
                  then [1,1] 
                  else {p: f(n-1),
                        p: f(n-1), 
                        r: concatenate(p,[p[-1] + p[-2]])}.r),    
  fibN: fibonacci(N)                                                       // invoke the fibonacci function with argument N
}.fibN 
// result should be [  1,  1,  2,  3,  5,  8] when N=6
```
