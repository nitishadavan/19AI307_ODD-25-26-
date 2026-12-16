# Ex.No:3(E) INNER CLASS

## QUESTION:
Write a Java program to create an inner class and access it from the outer class.

## AIM:
To write a Java program to create an inner class inside an outer class and access the inner class from the outer class using the concept of Inner Classes in Java.

## ALGORITHM :
1. Start the program.
2. Import the Scanner class to accept input from the user.
3. Create a class named Outer.
4. Declare a private String variable name in the outer class.
5. Define a constructor in the Outer class to initialize the name variable.
6. Create an inner class named Inner inside the Outer class.
7. Define a method display() inside the inner class to print a greeting message using the name variable of the outer class.
8. Define a method show() in the outer class.
9. Create an object of the Inner class inside the show() method.
10. Call the display() method using the inner class object.
11. Define the main() method in the Main class.
12. Create a Scanner object and read the name from the user.
13. Create an object of the Outer class by passing the name to its constructor.
14. Call the show() method using the outer class object.
15. Close the Scanner object.
16. Stop the program.


## PROGRAM:
 ```
/*
Program to implement a InnerClass using Java
Developed by:  D Nitish Adavan 
RegisterNumber: 212224240107

import java.util.Scanner;
class Outer {
    private String name;
    Outer(String name) {
        this.name = name;
    }
    class Inner {
        void display() {
            System.out.println("Hello, " + name + "! This message is from the Inner Class.");
        }
    }
    void show() {
        Inner in = new Inner();
        in.display();
    }
}
public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String name = sc.nextLine().trim();
        Outer outer = new Outer(name);
        outer.show();
        sc.close();
    }
}
*/
```

## OUTPUT:

<img width="1243" height="388" alt="image" src="https://github.com/user-attachments/assets/2e25ffa8-6b32-440b-a023-50d3ef85493a" />


## RESULT:
The Java program was successfully executed
