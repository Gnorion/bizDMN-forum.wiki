# The Problem
You have a collection of people such as these:
Name|Gender|Age
-|-|-
Jane|female|27
Dick|male|22 
Harry|male|35 


And you want to match them up (eHarmony style). i.e. males with females such that the age difference is no more than 5 years.

[challenge: can you solve this problem using only decision tables?]

The solution presented here uses FEEL expressions.

Although the problem can be solved with a single expression box, its convenient to add another whose purpose is to supply some sample data. That way the decision becomes self contained and doesn't require you to make up some test data in order to run it. The collection of persons above would be the output from such a box.

![image](https://github.com/user-attachments/assets/bb560384-7756-42e2-bb6f-2fc89481836f)

When you are ready to run it with real data you can simply remove the arrow from the lower box and supply your own data in the decision context.

# A Solution
One possible solution is this FEEL expression:

![image](https://github.com/user-attachments/assets/06f67951-660b-433c-b3e2-4b69d370d2d2)

## How does it work
This part of the expression filters the collection of persons into two groups: males and females and also generates every possible combination of them

![image](https://github.com/user-attachments/assets/531331e4-8c60-442e-8fad-19876852eb0b)

Then we can apply our "rules" for determining if we have a compatible match:

![image](https://github.com/user-attachments/assets/813af33e-c45e-46bc-9f76-63dd7d17c29b)

When there is a match we can output the male-female pair

![image](https://github.com/user-attachments/assets/5c53e39f-5b38-4a73-a9d1-3970952198aa)

otherwise we just output null

# What does the output look like?

![image](https://github.com/user-attachments/assets/9edea84e-eda0-465b-b0cf-8a5de10041da)

Where the null entry is for the only other male-female (Dick and Jane) pair (but the age difference is too much)

# How is the data created in an expression

![image](https://github.com/user-attachments/assets/f0aac956-fd33-4eb2-abf4-362413973a3f)

Note that when you supply the data as an external input in the decision context it will need to look like this (in json format)

![image](https://github.com/user-attachments/assets/63a8233f-68ca-4efd-a744-44dc115e291c)

# How can we improve this model
Although the model above produces the correct result it gives no explanation of why. And in many business decisions the explanation is just as important as the result.

So how can we add explanations to the model?

We can do it by adding extra fields to the output objects.

Instead of just outputting the matched data we can add things like this:
![image](https://github.com/user-attachments/assets/4aa22011-521a-4334-9bf3-0b96e358011d)

or this

![image](https://github.com/user-attachments/assets/32f2f413-7c90-4bd6-9f6e-4fa0456450a3)

by adding to the expression

![image](https://github.com/user-attachments/assets/b77e8f2c-3c67-4c21-ab03-38810b1f14ee)

# Adding self-test capabilities 
Currently there is no decision table in the model. But we can use one to provide rules for checking if the results are correct (for the internally created data)

For example

![image](https://github.com/user-attachments/assets/200b7f12-d1ee-48da-9fe5-d138bea5d589)

by using expressions in the conditions like this

![image](https://github.com/user-attachments/assets/5134f0c4-cf82-48b7-befa-7e48a7d05a33)
![image](https://github.com/user-attachments/assets/a0a29912-9fc5-4b8c-aa6c-a98d0ee01a35)

The final model might look like this:

![image](https://github.com/user-attachments/assets/3d5b1e46-1f23-4c3c-ade0-64be932e90f8)
