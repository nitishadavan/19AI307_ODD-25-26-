# Ex.No:4(C)  COMPOSITION IN JAVA

## QUESTION:
You’re creating a cross-platform UI tool using the Abstract Factory pattern. Implement factories to create Button and Checkbox for "dark" and "light" themes. Let the user choose the theme, then generate UI components and display their types

## AIM:
To implement the Abstract Factory Design Pattern in Java to create Button and Checkbox UI components for Dark and Light themes. The user selects a theme, and the corresponding factory creates and displays the UI components.

## ALGORITHM :
gorithm
1. Start the program.
2. Create a Button interface with a render() method.
3. Create a Checkbox interface with a render() method.
4. Implement DarkButton and DarkCheckbox classes for the dark theme.
5. Implement LightButton and LightCheckbox classes for the light theme.
6. Create a UIFactory interface with methods to create Button and Checkbox objects.
7. Implement DarkThemeFactory to create dark-themed UI components.
8. Implement LightThemeFactory to create light-themed UI components.
9. Define a getFactory() method to select the appropriate factory based on the user's theme input.
10. Define a buildUI() method to create the Button and Checkbox using the selected factory and display their types.
11. Read the theme name from the user.
12. Create the appropriate factory and generate the UI components.
13. Handle invalid theme input using exception handling.
14. Stop the program.




## PROGRAM:
 ```
/*
Program to implement a Composition Concepts in Java
Developed by: D Nitish Adavan
RegisterNumber: 212224240107

import java.util.Scanner;

interface Button {
    String render();
}

interface Checkbox {
    String render();
}

class DarkButton implements Button {
    public String render() {
        return "Dark Button created";
    }
}

class DarkCheckbox implements Checkbox {
    public String render() {
        return "Dark Checkbox created";
    }
}

class LightButton implements Button {
    public String render() {
        return "Light Button created";
    }
}

class LightCheckbox implements Checkbox {
    public String render() {
        return "Light Checkbox created";
    }
}

interface UIFactory {
    Button createButton();
        Checkbox createCheckbox();
}

class DarkThemeFactory implements UIFactory {
    public Button createButton() {
        return new DarkButton();
    }
    public Checkbox createCheckbox() {
        return new DarkCheckbox();
    }
}

class LightThemeFactory implements UIFactory {
    public Button createButton() {
        return new LightButton();
    }
    public Checkbox createCheckbox() {
        return new LightCheckbox();
    }
}

public class Main {
    static UIFactory getFactory(String theme) {
        switch (theme.trim().toLowerCase()) {
            case "dark":
            return new DarkThemeFactory();
            case "light":
            return new LightThemeFactory();
            default:
            throw new IllegalArgumentException("Invalid theme");
        }
    }
    static void buildUI(UIFactory factory) {
        Button button = factory.createButton();
        Checkbox checkbox = factory.createCheckbox();
        System.out.println(button.render());
        System.out.println(checkbox.render());
    }
    
        public static void main(String[] args) {
            Scanner scanner = new Scanner(System.in);
            String theme = scanner.nextLine();
            try {
                buildUI(getFactory(theme));
            } catch (IllegalArgumentException e) {
                System.out.println(e.getMessage());
            }
            
        }
    
}

*/
```


## OUTPUT:


<img width="962" height="467" alt="image" src="https://github.com/user-attachments/assets/67825e94-6e7b-439d-95af-a4579021efad" />


## RESULT:
The Abstract Factory Design Pattern is successfully implemented in Java.
