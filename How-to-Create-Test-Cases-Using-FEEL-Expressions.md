# The Problem
We have some business rules that determine the price of toys based on color, size and shape:
```
R1: if toy.color = 'red' and toy.size = 'large' and toy.shape = 'square' then toy.price is 1    
R2: if toy.color = 'red' and toy.size = 'small' and toy.shape = 'oval' then toy.price is 2    
R3: if toy.color = 'green' and toy.shape = 'oval' then toy.price is 3    
R4: if toy.color = 'green' and toy.size = 'small' then toy.price is 4    
R5: if toy.color = 'blue' then toy.price is 5    
R6: if toy.size = 'tiny' and toy.shape = 'square' then toy.price is 6   
```
and we'd like to generate all possible combinations of color, size and shape in order to test the model.

Since there are three colors, size and shapes there are 27 possible combinations.

Do we need handcraft test data for each one or is there a way to generate these 27 test cases automatically?


![image](https://github.com/user-attachments/assets/0e0bc5ca-5731-4115-9360-250c1044f9fd)

The pricing rules in table format might look like this:

![image](https://github.com/user-attachments/assets/5c35943f-e972-4e66-b154-4de4dfc72df2)

