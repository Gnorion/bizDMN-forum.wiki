# The Problem
Suppose you want to match up a number of objects from multiple collections.

For example you may have data about orders that need to be delivered along with information about drivers and trucks.

Orders:
name|scheduled|type
-|-|-
order 1|false|cisterno
order 2|false|flatbed
order 3|false|cisterno

Drivers:
name|status|approved|type
-|-|-|-
tom|available|true|cisterno
dick|available|true|flatbed

Trucks:
name|status|licensed|type
-|-|-|-
truck 1|available|true|cisterno
truck2|available|true|flatbed


The task is to match orders, drivers and trucks using a few simple rules:
1. Order not yet scheduled
2. Driver available and approved
3. Truck available and licensed 
4. The type of truck must be suitable for the order 
5. The driver must be able to drive that type of truck

# A Solution
## DMN diagram 
![image](https://github.com/user-attachments/assets/c6c0c451-521a-434a-8e24-5a887991d959)

## Expression for matching 

![image](https://github.com/user-attachments/assets/69d01904-d6e6-4bd5-a212-6f40ec4bb733)

## Expressions for data

![image](https://github.com/user-attachments/assets/cbc667cd-f934-41ae-851a-e26bf4782ac9)

![image](https://github.com/user-attachments/assets/c57a772f-9365-416a-8512-59875b0c6c4f)

![image](https://github.com/user-attachments/assets/01506f55-1028-44d5-9bcc-efc3b02a3324)

# The Results
Would look something like this
![image](https://github.com/user-attachments/assets/8df1dbb3-c4ae-4baf-bf9f-dfbda9ed8409)

The full output would look like this. Since there are 3 orders, 2 drivers and 2 trucks there will be 3x2x2=12 results

![image](https://github.com/user-attachments/assets/d1a66f5c-3799-467d-a72b-f6ca23324502)

[[How to filter the results of an expression to show only a subset]]

# The Input Data
```
{
"drivers":[
	{"name":"tom","status":"available", "approved":true,"type":"cisterno"},
    {"name":"dick","status":"available", "approved":true,"type":"flatbed"}
          ],
"trucks":[
	{"name":"truck 1", "status":"available", "licensed":true,"type":"cisterno"},
	{"name":"truck 2", "status":"available", "licensed":true,"type":"flatbed"}
	],
"orders":[
	{"name": "order 1","scheduled":false,"type":"cisterno"},
	{"name": "order 2","scheduled":false,"type":"flatbed"},
	{"name": "order 3","scheduled":false,"type":"cisterno"}
	]
}
```

# The Expressions
```
for d in drivers [approved=true and status="available"], 
    t in trucks  [licensed=true and status="available"],
    o in orders  [scheduled=false]                         
return   
  if d.type=t.type and o.type=d.type
  then 
    {order:o,
     driver:d,
     truck:t,
     comment:"matched driver [" + d.name + "]" +
                  " to truck [" + t.name + "]" +
                  " to order [" + o.name + "]" +
                  " where order type=" + o.type}
  else 
     {comment:"no match: " + o.name + ", " + d.name + ", " + t.name + 
              " where order type = " + o.type}
 

```