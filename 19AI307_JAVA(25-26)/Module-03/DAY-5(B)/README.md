# Ex.No:3(F) WRAPPER CLASS

## QUESTION:
Write a Java program to check if a number is prime using wrapper classes. 

## AIM:
To write a Java program to check whether a given number is prime or not using the Integer wrapper class and demonstrate the concept of wrapper classes in Java.


## ALGORITHM :
1. Start the program.
2. Import the Scanner class to accept input from the user.
3. Create a Scanner object.
4. Read an integer from the user and convert it into an Integer wrapper object using Integer.valueOf().
5. Initialize a boolean variable isPrime to true if the number is greater than 1; otherwise, initialize it to false.
6. Use a for loop starting from 2 up to the square root of the number.
7. Check whether the number is divisible by any value of i.
8. If the number is divisible by i, set isPrime to false and terminate the loop.
9. If isPrime is true, print that the number is a prime number.
10. Otherwise, print that the number is not a prime number.
11. Close the Scanner object.
12. Stop the program.




## PROGRAM:
 ```
/*
Program to implement a Wrapper Class using Java
Developed by: D Nitish Adavan
RegisterNumber: 212224240107

import java.util.Scanner;
public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Integer num = Integer.valueOf(sc.nextInt());
        boolean isPrime = num > 1;
        for (int i = 2; i <= Math.sqrt(num.intValue()); i++) {
            if (num % i == 0) {
                isPrime = false;
                break;
            }
        }
        if (isPrime) {
            System.out.println(num + " is a prime number.");
        } else {
            System.out.println(num + " is not a prime number.");
        }
        sc.close();
    }
}
*/
```


## OUTPUT:

<img width="1013" height="447" alt="image" src="https://github.com/user-attachments/assets/90252160-bc79-4760-bcf7-707ec9478483" />


## RESULT:
The Java program was successfully executed.
