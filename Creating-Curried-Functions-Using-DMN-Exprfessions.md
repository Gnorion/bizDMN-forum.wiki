DMN and more importantly the FEEL language allow to define and invoke [curried](https://en.wikipedia.org/wiki/Currying#Contrast_with_partial_function_application) functions.

This allows us to write in FEEL something like:
```
{ f : function(a) function(b) a + b, r : f(1)(2) }
```
where:

we defined a feel:context with 2 entries
the first entry is named “f” and defines a curried function: a function of one parameter “a” that, once invoked, will return a function of one parameter “b” that, once invoked, will return the sum of a+b
the latter entry named “r” which invokes the curried function with a=1 and b=2.