# Ex.No:3(b) POLYMORPHISM

## QUESTION:
Write a Java program that calculates the area of different shapes using method overloading. Create a class AreaCalculator with:

area(int side) for square

area(int length, int breadth) for rectangle

area(double radius) for circle


## AIM:
To write a Java program to calculate the area of different geometric shapes such as square, rectangle, and circle using the concept of method overloading by defining multiple methods with the same name but different parameter lists.


## ALGORITHM :
1. Start the program.
2. Import the Scanner class to accept input from the user.
3. Create a class named AreaCalculator.
4. Define a method area(int side) to calculate and return the area of a square.
5. Define an overloaded method area(int length, int breadth) to calculate and return the area of a rectangle.
6. Define another overloaded method area(double radius) to calculate and return the area of a circle using Math.PI.
7. Create the main() method in the main class.
8. Create a Scanner object to read input from the user.
9. Read the side of the square, length and breadth of the rectangle, and radius of the circle.
10. Create an object of the AreaCalculator class.
11. Call the appropriate overloaded area() methods for each shape.
12. Display the calculated areas of the square, rectangle, and circle.
13. Close the Scanner object.
14. Stop the program.


## PROGRAM:
 ```
/*
Program to implement a Polymorphism using Java
Developed by:  D Nitish Adavan
RegisterNumber: 212224240107

import java.util.Scanner;
class AreaCalculator {
    public int area(int side) {
        return side * side;
    }
    public int area(int length, int breadth) {
        return length * breadth;
    }
    public double area(double radius) {
        return Math.PI * radius * radius;
    }
}

public class prog {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int side = sc.nextInt();
        int length = sc.nextInt();
        int breadth = sc.nextInt();
        double radius = sc.nextDouble();
        AreaCalculator calc = new AreaCalculator();
        System.out.println("Area of square: " + calc.area(side));
        System.out.println("Area of rectangle: " + calc.area(length, breadth));
        System.out.println("Area of circle: " + calc.area(radius));
        sc.close();
    }
}
*/
```


## OUTPUT:

<img width="1302" height="571" alt="image" src="https://github.com/user-attachments/assets/241e3c23-a013-4d35-89cd-8ca549db8238" />


## RESULT:

The Java program was successfully executed
