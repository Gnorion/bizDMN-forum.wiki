Currying is a functional programming technique that breaks down a function that takes multiple arguments into a series of functions that each take one argument. The result is a chain of functions where each function returns another function until the final result is achieved.

Currying can be used to isolate slow or expensive processes. For example, if you need to filter and order a large table of data, you can use currying to filter the data once, rather than every time you need to sort the list.

DMN and more importantly the FEEL language allow you to define and invoke [curried functions](https://en.wikipedia.org/wiki/Currying#Contrast_with_partial_function_application)

This allows us to write in FEEL something like:
```
{ add    : function(a) function(b) a + b,    // define a function named "add" comprising two parts
  result : add(1)(2)                         // invoke the function "add" with a=1,b=2 to produce 3
}
```
where:

* We defined a feel context with 2 entries comprising the function definition and the function invocation:
* The first entry is a function named “add”
* It defines a curried function: a function of one parameter “a”
* Once add is invoked, it will return a function of one parameter “b”
* When that function is invoked it will return the sum of a+b
* The entry named “result” invokes the function "add" with both parameters at once (a=1 and b=2).
* But you can invoke the function in separate steps. See below.

![image](https://github.com/user-attachments/assets/65bd5938-a63c-4231-b911-52d196301a29)


## Curry
```
{ 
 add    : function(a) function(b) a + b,       // define a function named "add"
 result : add(1)(2)                            // invoke the function "add" with both arguments to give value to result
}.result                                       // only return the value of the property named "result"
```
result=3

## Curry Partial
```
{ 
 add  : function(a) function(b) a + b,  // function definition
 add1 : add(1),                         // invoke partial function "add" with arg 1 and name it add1 (its now a function you can invoke)
 result: add1(2)                        // invoke partial function named "add1" to give value to result
}.result                                // just return the value of the property named "result"
```
result=3

## Multiple Curry Partial
```
{add : function(a) function(b) a + b,  // define the curried function named "add"
 add1 : add(1),                        // define partial function named "add1" as add(1)
 add9 : add(9),                        // define partial function named "add9" as add(9)
 add100: add(100),                     // define partial function named "add100" as add(100)
 r2: add1(2),                          // invoke "add1" with arg 2
 r9: add9(r2),                         // invoke "add9" with arg r2 (which will have value 3 and set r9=12)
 r10: add100(r9)                       // invoke "add100" with arg r9 (which will set r10 to 112)
}
```
### Result
```
{
  "add":    {    "parameterNames": [      "a"    ]  },
  "add1":   {    "parameterNames": [      "b"    ]  },
  "add9":   {    "parameterNames": [      "b"    ]  },
  "add100": {    "parameterNames": [      "b"    ]  },
  "r2": 3,
  "r9": 12,
  "r10": 112
}
```