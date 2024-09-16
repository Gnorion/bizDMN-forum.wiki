## Some Techniques to Improve Your DMN Models
* Add lots of comments
* Add copyable test cases (in json format)
* Add internally defined test cases
* Add self test mechanisms
* Add explanations to results

## Comments
It can be helpful to add comments explaining what is going on in each box on your diagram otherwise you have to open every box to look at the expression or table. And expressions can be rather difficult to follow especially if deeply nested. So a plain English explanation is a good idea.
I fact before you try to write the expressions its a good idea to write the English first so you have a clear understanding of what the expression is going to do.
## Internal Data
You can make your decision self contained (for testing purposes) by adding expressions that return test data.
By including it directly in the model the person doing the testing does not need to guess what the structure of the data is.

![image](https://github.com/user-attachments/assets/595cddcd-e40f-4b5d-a2b7-40f00285c6a2)

Note that when defined internally it is not pure json. The property names are NOT in quotes and the data value is assigned to the output variable named at the bottom of the expression box.

![image](https://github.com/user-attachments/assets/9fd69a33-ecb5-4e18-9a50-8fc015b31073)
## Test Cases (json format)
If you want to execute the decision with data other than the build in test cases then you will need to supply a context for the execution.

That needs to be in pure json. for example

![image](https://github.com/user-attachments/assets/6c63bf40-72c1-42e9-8a6c-eba0a6b678b4)
Where the property names ARE in quotes

## Self Test
![image](https://github.com/user-attachments/assets/7efeeaef-9aef-462e-87bb-81e1a67d2101)

You can add a simple self-test decision table like this:

![image](https://github.com/user-attachments/assets/129bfa99-3aca-4a5d-b463-108f08630a4d)

Where the label "count the number of matching persons"
is implemented by the expression:

![image](https://github.com/user-attachments/assets/f637ffa4-149d-432e-b448-499962400a61)

## Explanations

In addition to getting the correct results from your rules (or expressions) it often important to know if you got the correct results for the right reasons and not just by accident.

To do this you can add additional information in the results returned from your expressions (or tables)

For example in this component:

![image](https://github.com/user-attachments/assets/814857c9-9f81-4145-9b0f-de9a5afe2e08)

![image](https://github.com/user-attachments/assets/ccb94d13-5404-4397-a9a2-e979342760c0)

would produce outputs like this

![image](https://github.com/user-attachments/assets/4aa22011-521a-4334-9bf3-0b96e358011d)

![image](https://github.com/user-attachments/assets/32f2f413-7c90-4bd6-9f6e-4fa0456450a3)