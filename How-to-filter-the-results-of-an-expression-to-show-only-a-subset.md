# The Problem
In the original example we (by default) got a list of all the results (those that were assigned and those that were not).
Suppose we just want a list of those only that were assigned.

# A Solution
One approach is to declare the expression as function and then invoke that function.

We add this line at the beginning to declare the function with name "assign" and three arguments (orders, drivers and trucks)

![image](https://github.com/user-attachments/assets/23267fb8-e730-42b1-a7ba-dae0e385045a)

this line in the middle (to record the fact that an assignment was made for this particular combination of order, driver and truck)

![image](https://github.com/user-attachments/assets/f9d3123e-49e8-40ef-8c4a-d7176eb20455)

and these two lines at the end to extract the results.

![image](https://github.com/user-attachments/assets/3eece225-4a4c-41e4-a343-bb16858a3f9d)

The first invokes the "assign" function and sets variable "assignments to the list of results (all 12).

The final line filters the list to return only those where assigned=true

![image](https://github.com/user-attachments/assets/6325cd34-7ab4-4bb0-968f-597e2f4dad6a)


#The Expression
```
{assign: function(orders,driver,trucks)
for d in drivers [approved=true and status="available"], 
    t in trucks  [licensed=true and status="available"],
    o in orders  [scheduled=false]                         
return   
  if d.type=t.type and o.type=d.type
  then 
    {order:o,
     driver:d,
     truck:t,
     assigned:true,
     comment:"matched driver [" + d.name + "]" +
                  " to truck [" + t.name + "]" +
                  " to order [" + o.name + "]" +
                  " where order type=" + o.type}
  else 
     {comment:"no match: " + o.name + ", " + d.name + ", " + t.name + 
              " where order type = " + o.type},
 assignments: assign(orders,drivers,trucks)
}.assignments[assigned=true]
```

# The Results

![image](https://github.com/user-attachments/assets/c32b8f89-7135-4278-96cf-62a69ed2dfcf)

