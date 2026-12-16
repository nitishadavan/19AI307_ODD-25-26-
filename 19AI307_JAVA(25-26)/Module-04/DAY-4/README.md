# Ex.No:4(D) DESIGN PATTERN -- ABSTRACT FACTORY

## QUESTION:
Create animals from two regions: "Africa" and "Asia". Use Abstract Factory to create families of animals (Herbivore, Carnivore). Print the interaction result.

## AIM:
To implement the Abstract Factory Design Pattern in Java to create animal families consisting of Herbivores and Carnivores from two regions, Africa and Asia, and display their interaction.

## ALGORITHM :
1. Start the program.
2. Create a Herbivore interface to represent plant-eating animals.
3. Create a Carnivore interface with an eat() method to define interactions with herbivores.
4. Create an AnimalFactory interface with methods to create Carnivore and Herbivore objects.
5. Implement Wildebeest as an African Herbivore and Lion as an African Carnivore.
6. Implement AfricaFactory to create a Lion and a Wildebeest.
7. Implement Deer as an Asian Herbivore and Tiger as an Asian Carnivore.
8. Implement AsiaFactory to create a Tiger and a Deer.
9. Read the region name from the user.
10. Select the appropriate factory based on the region entered.
11. If the region is invalid, display an error message and terminate the program.
12. Create a Carnivore and Herbivore using the selected factory.
13. Call the eat() method to display the interaction between the animals.
14. Stop the program.




## PROGRAM:
 ```
/*
Program to implement a Abstract Factory Pattern using Java
Developed by: D Nitish Adavan
RegisterNumber: 212224240107

import java.util.Scanner;

interface Herbivore {}
interface Carnivore {
    void eat(Herbivore h);
}
interface AnimalFactory {
    Carnivore createCarnivore();
    Herbivore createHerbivore();
}

class Wildebeest implements Herbivore {
    public String toString() { return "Wildebeest"; }
}

class Lion implements Carnivore {
    public void eat(Herbivore h) {
        System.out.println("Lion eats " + h);
    }
}

class AfricaFactory implements AnimalFactory {
    public Carnivore createCarnivore() { return new Lion(); }
    public Herbivore createHerbivore() { return new Wildebeest(); }
}

class Deer implements Herbivore {
    public String toString() { return "Buffalo"; }
}

class Tiger implements Carnivore {
    public void eat(Herbivore h) {
        System.out.println("Tiger eats " + h);
    }
}

class AsiaFactory implements AnimalFactory {
    public Carnivore createCarnivore() { return new Tiger(); }
    public Herbivore createHerbivore() { return new Deer(); }
}

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String region = sc.nextLine().toLowerCase();
        AnimalFactory factory;

        if (region.equals("africa")) factory = new AfricaFactory();
        else if (region.equals("asia")) factory = new AsiaFactory();
        else {
            System.out.println("Invalid region");
            return;
        }

        Carnivore carn = factory.createCarnivore();
        Herbivore herb = factory.createHerbivore();
        carn.eat(herb);
    }
}

*/
```

## OUTPUT:


<img width="755" height="392" alt="image" src="https://github.com/user-attachments/assets/e72e52fc-f527-4bcc-bebf-34ef422d0e64" />


## RESULT:
The Abstract Factory Design Pattern is successfully implemented in Java.
