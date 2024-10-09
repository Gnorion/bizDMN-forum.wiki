Q: What happens if you have an expression inside your model that sets the value of a variable (say X) and you also try to pass in a value of X as an input?
A: The input value will be ignored - you cannot use input data to directly override internally set values

Q: What if I need to do that?
A: Then give the input a different name and create a table or expression to modify X - that way the model still has control.

![image](https://github.com/user-attachments/assets/54d48eab-1eaf-48cf-9614-b976886ad095)
