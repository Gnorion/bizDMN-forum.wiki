# The Problem
You have a collection of people such as these:

![image](https://github.com/user-attachments/assets/0c2c4a45-1e5f-4f76-8d96-29a7829e3342)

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

Then we can apply our "rules" for determining if we have a compatible match"

![image](https://github.com/user-attachments/assets/813af33e-c45e-46bc-9f76-63dd7d17c29b)

When there is a match we can output the male-female pair

![image](https://github.com/user-attachments/assets/5c53e39f-5b38-4a73-a9d1-3970952198aa)

otherwise we just output null

# What does the output look like?

![image](https://github.com/user-attachments/assets/9edea84e-eda0-465b-b0cf-8a5de10041da)

Where the null entry is for the only other male-female pair (but the age difference is too much)

# How is the data created in an expression

![image](https://github.com/user-attachments/assets/df87b6d3-2e0d-4bb6-9328-5ecd44bdad15)

