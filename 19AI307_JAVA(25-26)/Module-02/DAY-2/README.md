# Ex.No:2(B) METHODS

## QUESTION:
Write a class with one static method and one non-static method. Call both from the main() method.

When staticMethod() is called, it should print  "I am static".

When nonStaticMethod() is called, it should print  "I am non-static"


## AIM:
To write a Java program with one static method and one non-static method and call both methods from the main() method.

## ALGORITHM :
1. Start the program.
2. Create a class named Main.
3. Define a static method named staticMethod().
4. Print "I am static" inside the static method.
5. Define a non-static method named nonStaticMethod().
6. Print "I am non-static" inside the non-static method.
7. Define the main() method.
8. Call the static method directly using its method name.
9. Create an object of the Main class.
10. Call the non-static method using the created object.
11. Stop the program.

## PROGRAM:
 ```java
/*
Program to implement a Methods using Java
Developed by: D Nitish Adavan
RegisterNumber: 212224240107

public class Main{
    public static void staticMethod(){
        System.out.println("I am static");
    }
    public void nonStaticMethod(){
        System.out.println("I am non-static");
    }
    public static void main(String[] args){
        staticMethod();
        Main obj = new Main();
        obj.nonStaticMethod();
    }
}
*/
```


## OUTPUT:

<img width="728" height="337" alt="image" src="https://github.com/user-attachments/assets/489a5cae-f1f8-455f-b6c4-00beb5e4331a" />



## RESULT:
The Java program was successfully executed.
