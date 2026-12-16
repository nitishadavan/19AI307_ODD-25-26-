# Ex.No:1(C) LOOPING STATEMENT

## QUESTION:
The Fibonacci series is a sequence of numbers in which each number is the sum of the two preceding ones. The series starts with 0 and 1. Therefore, the beginning of the series looks like this:

0, 1, 1, 2, 3, 5, 8, 13, ...
Write a Java program that asks the user to enter how many terms of the Fibonacci series they want to display.

Use a for loop to generate the series.

The first two terms should always be 0 and 1.

From the third term onwards, each term should be calculated as the sum of the previous two terms.

Display the series in a clear and readable format.


## AIM:
To write a Java program to generate and display the Fibonacci series for the given number of terms using a for loop.


## ALGORITHM :
1. Start the program.
2. Import the Scanner class to accept input from the user.
3. Create a Scanner object.
4. Read the number of terms n from the user.
5. Initialize two variables a = 0 and b = 1.
6. Display the message "Fibonacci Series:".
7. Use a for loop to repeat n times:
   - Print the value of a.
   - Calculate the next term using c = a + b.
   - Update a = b.
   - Update b = c.
8. If n == 1, print 1 as specified in the program.
9. Close the Scanner object.
10. Stop the program.



## PROGRAM:
 ```java
/*
Program to implement a Looping Statement using Java
Developed by: D Nitish Adavan
RegisterNumber: 212224240107

import java.util.Scanner;

public class Fibonacci {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int a = 0, b = 1;
        System.out.print("Fibonacci Series: ");
        for (int i = 0; i < n; i++) {
            System.out.print(a + " ");
            int c = a + b;
            a = b;
            b = c;
        }
        if(n==1){
            System.out.println("1");
        }
        sc.close();
    }
}

*/
```




## OUTPUT:

<img width="1156" height="382" alt="image" src="https://github.com/user-attachments/assets/12702fdf-9d32-4790-a94e-a94ca7ed92b4" />




## RESULT:

The Java program was successfully executed.
