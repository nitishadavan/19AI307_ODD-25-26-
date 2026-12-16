# Ex.No:2(E) ACCESS MODIFIERS

## QUESTION:
Create a class Counter with a static integer variable count. Every time an object is created, increase count by 1. Print the total count using a static method


## AIM:
To write a Java program to create a class named Counter with a static integer variable count that increments every time an object is created, and display the total number of objects using a static method.

## ALGORITHM :
1. Start the program.
2. Create a class named Counter.
3. Declare a static integer variable count and initialize it to 0.
4. Define a constructor Counter() that increments the static variable count by 1 whenever an object is created.
5. Define a static method showCount() to display the total number of objects created.
6. Create the main() method in the main class.
7. Create seven objects of the Counter class.
8. Each object creation increments the static variable count by 1.
9. Call the static method Counter.showCount() to display the total number of objects created.
10. Stop the program.



## PROGRAM:
 ```java
/*
Program to implement a Access Modifiers using Java
Developed by: D Nitish Adavan
RegisterNumber: 212224240107

import java.util.Scanner;
class Counter {
    static int count = 0;
    Counter(){
        count++;
    }
    static void showCount(){
        System.out.println("Total objects created: " + count);
    }
}
class prog {
    public static void main(String[] args) {
        new Counter();
        new Counter();
        new Counter();
        new Counter();
        new Counter();
        new Counter();
        new Counter();
        Counter.showCount();
        }
    
} 
*/
```



## OUTPUT:

<img width="797" height="272" alt="image" src="https://github.com/user-attachments/assets/078e87a3-ee6e-460a-a11c-de557df93300" />


## RESULT:
The Java program was successfully executed.
