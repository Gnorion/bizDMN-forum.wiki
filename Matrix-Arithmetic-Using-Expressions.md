![image](https://github.com/user-attachments/assets/37114bf5-2039-4f4c-8f24-9ea498083058)

## Add Two Matrices
```
// M1 and M2 need to be the same dimensions (rows and columns)
for row in 1..count(M1)                        // for each row in M1
    return for col in 1..count(M1[1])          // for each column in M1
        return  M1[row][col] + M2[row][col]    // add corresponding elements
```
### Example
M1=![image](https://github.com/user-attachments/assets/039c2a5a-91e0-4fab-8093-031ee9a70ec0)
M2=![image](https://github.com/user-attachments/assets/d35ada79-73a2-4923-8117-6cdb3aa04085)
M1+M2=![image](https://github.com/user-attachments/assets/a7e516ca-8132-47eb-8bb5-a3340fbdfb6c)

## Transpose a Matrix
```
for row in 1..count(M1)                        // for each row in M1
    return for col in 1..count(M1[1])          // for each column in M1
        return  M1[col][row]                   // switch row and column
```
### Example
M1=![image](https://github.com/user-attachments/assets/039c2a5a-91e0-4fab-8093-031ee9a70ec0)
M1T=![image](https://github.com/user-attachments/assets/7a5501dc-07f6-4b05-b7ee-2a4a54f97973)

[[Matrix Multiplication Example using FEEL Expressions]]
