# Ex.No:1(D) ARRAYS

## QUESTION:
Write a Java program to reverse an array


## AIM:
To write a Java program to reverse an array by displaying its elements in reverse order using a for loop.

## ALGORITHM :
1. Start the program.
2. Import the Scanner class to accept input from the user.
3. Create a Scanner object.
4. Read the size of the array n.
5. Declare an integer array of size n.
6. Use a for loop to read and store the array elements.
7. Use another for loop starting from n - 1 and moving backward to 0.
8. Print each array element in reverse order.
9. Stop the program.


## PROGRAM:
 ```
/*
Program to implement a Array concept using Java
Developed by: D Nitish Adavan
RegisterNumber: 212224240107
import java.util.Scanner;
public class ReverseArray {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] arr = new int[n];

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        for (int i = n - 1; i >= 0; i--) {
            System.out.print(arr[i] + " ");
        }
    }
} 
*/
```



## OUTPUT:

<img width="912" height="660" alt="image" src="https://github.com/user-attachments/assets/279fca78-0da1-4a88-8b85-c6869f85d9db" />


## RESULT:

The Java program was successfully executed.
