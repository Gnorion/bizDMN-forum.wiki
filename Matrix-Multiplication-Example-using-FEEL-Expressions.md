
![image](https://github.com/user-attachments/assets/5cbac50c-1e41-4223-9285-b1d2e8d446de)


![image](https://github.com/user-attachments/assets/e8491d59-db81-43e0-b189-204b3a81ef01)

## Multiplication Expression
```
for i in 1..count(X)                        // for each row in X
    return for j in 1..count(Y[1])          // for each column in Y
           return sum(for k in 1..count(Y)  // sum for each col in X, row in Y
              return  X[i][k]*Y[k][j])      // product 
```
### Example
X=![image](https://github.com/user-attachments/assets/de31f918-19b9-4823-8506-74b210da07c2)
Y=![image](https://github.com/user-attachments/assets/628f557c-0c07-4766-a11e-f19d10bfc5da)
X*Y=![image](https://github.com/user-attachments/assets/1380c3d8-09e3-4058-8016-ca6b162d5aa8)
