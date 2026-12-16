# Ex.No:2(A) CLASS AND OBJECT

## QUESTION:
Create a class City with attributes: cityName (String), population (long), area (double). Create an object. Print all details.


## AIM:
To write a Java program to create a class named City with attributes cityName, population, and area, create an object of the class, and display all the city details.


## ALGORITHM :
1. Start the program.
2. Import the Scanner class to accept input from the user.
3. Create a class named City.
4. Declare the following attributes inside the class:
   - cityName of type String
   - population of type long
   - area of type double
5. Define a method printDetails() to display the city name, population, and area.
6. Create the main() method in the main class.
7. Create a Scanner object to read user input.
8. Create an object c of the City class.
9. Read the city name, population, and area from the user and assign them to the object's attributes.
10. Call the printDetails() method to display all city details.
11. Stop the program.


## PROGRAM:
 ```java
/*
Program to implement a Class and Objects using Java
Developed by: D Nitish Adavan
RegisterNumber: 212224240107

import java.util.Scanner;
class City {
    String cityName;
    long population;
    double area;
    void printDetails() {
        System.out.println("City Name: " + cityName);
        System.out.println("Population: " + population);
        System.out.println("Area: " + area);
    }
}
class prog {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        
    City c = new City();
    c.cityName = sc.nextLine();
    c.population = sc.nextLong();
    c.area = sc.nextDouble();
    c.printDetails();
    }
}
*/
```



## OUTPUT:

<img width="1080" height="510" alt="image" src="https://github.com/user-attachments/assets/7f1bca55-265b-4b36-b803-5e3563d5e83d" />



## RESULT:

The Java program was successfully executed.
