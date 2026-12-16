# Ex.No:2(D) VARIABLE SCOPE AND CONSTRUCTOR

## QUESTION:
Write Java code to create a class Triangle and initialiaze the attributes(base and height) using default constructor and calculate the area of the triangle using user defined function.

## AIM:
To write a Java program to create a class named Triangle, initialize its attributes base and height using a default constructor, and calculate the area of the triangle using a user-defined function.

## ALGORITHM :
1. Start the program.
2. Import the Scanner class to accept input from the user.
3. Create a class named Triangle.
4. Declare two attributes, base and height, of type double.
5. Define a default constructor Triangle() to read the base and height values from the user and initialize the attributes.
6. Define a user-defined method area() to calculate and return the area of the triangle.
7. Create the main() method in the Main class.
8. Create an object t of the Triangle class.
9. Call the constructor to initialize the base and height values.
10. Call the area() method to calculate the area.
11. Display the calculated area of the triangle.
12. Stop the program.




## PROGRAM:
 ```java
/*
Program to implement a Variable scope and Constructor using Java
Developed by: D Nitish Adavan
RegisterNumber: 212224240107

import java.util.Scanner;
class Triangle{
    double base, height;
    
    Triangle(){
        Scanner sc = new Scanner(System.in);
        base = sc.nextDouble();
        height = sc.nextDouble();
    }
    
    double area(){
        return 0.5 * base * height;
    }
}
public class Main{
    public static void main(String[] args){
        Triangle t = new Triangle();
        System.out.println("Area of the triangle is: " + t.area());
    }
}
    
*/
```



## OUTPUT:

<img width="1071" height="446" alt="image" src="https://github.com/user-attachments/assets/73856694-bcbd-4891-b199-082cc9c08027" />



## RESULT:

The Java program was successfully executed.
