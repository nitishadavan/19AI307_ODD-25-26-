# Ex.No:1(A) INTRODUCTION TO JAVA PROGRAMMING, DATA TYPES, VARIABLES AND OPERATORS

## QUESTION:
Lovely is learning java basics, can you teach her the different types of datatypes in java? Write a program that uses all datatypes and print them all.



## AIM: 
To learn java basics, can you teach her the different types of datatypes in java? Write a program that uses all datatypes and print them all.




## ALGORITHM :
1. Start the program.
2. Import the Scanner class to accept input from the user.
3. Create a Scanner object to read input from the keyboard.
4. Read the following values from the user using different data types:
   - byte value using nextByte()
   - short value using nextShort()
   - int value using nextInt()
   - long value using nextLong()
   - float value using nextFloat()
   - double value using nextDouble()
   - boolean value using nextBoolean()
   - char value using next().charAt(0)
   - String value using nextLine()
5. Consume the leftover newline using nextLine().
6. Display a welcome message.
7. Print all the entered values along with their respective data types.
8. Close the Scanner object.
9. Stop the program.



## PROGRAM:
 ```java
/*
Program to implement variables and Operators using Java
Developed by: D Nitish Adavan
RegisterNumber: 212224240107

import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        byte b = sc.nextByte();
        short s = sc.nextShort();
        int i = sc.nextInt();
        long l = sc.nextLong();
        float f = sc.nextFloat();
        double d = sc.nextDouble();
        boolean bool = sc.nextBoolean();
        char ch = sc.next().charAt(0);
        sc.nextLine(); // consume leftover newline
        String str = sc.nextLine();

        System.out.println("Hey Lovely, let's print all types of data received from user using different data types");
        System.out.println("This is byte datatype " + b);
        System.out.println("This is short datatype " + s);
        System.out.println("This is int datatype " + i);
        System.out.println("This is long datatype " + l);
        System.out.println("This is float datatype " + f);
        System.out.println("This is double datatype " + d);
        System.out.println("This is boolean datatype " + bool);
        System.out.println("This is char datatype " + ch);
        System.out.println("This is string datatype " + str);

        sc.close();
    }
}
*/
```

## OUTPUT:

<img width="1325" height="780" alt="image" src="https://github.com/user-attachments/assets/7c8f6b61-3ecf-4b9b-8f42-a8d7ec1ff09b" />




## RESULT:
The Java program was successfully executed.
