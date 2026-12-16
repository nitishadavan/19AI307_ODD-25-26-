# Ex.No:5(A) INPUTSTREAMREADER 

## QUESTION:
Write a program to read user input from the keyboard using InputStreamReader 

## AIM:
To write a Java program to read user input from the keyboard using InputStreamReader and BufferedReader and display a greeting message.

## ALGORITHM :
1. Start the program.
2. Create an InputStreamReader object to read keyboard input from System.in.
3. Create a BufferedReader object using the InputStreamReader.
4. Read the user's name using the readLine() method.
5. Remove leading and trailing spaces using the trim() method.
6. Display a greeting message using the entered name.
7. Stop the program.





## PROGRAM:
 ```
/*
Program to implement a InputStreamReader using Java
Developed by:  D Nitish Adavan
RegisterNumber: 212224240107

 import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
public class Main {
    public static void main(String[] args) throws IOException {
        InputStreamReader isr = new InputStreamReader(System.in);
        BufferedReader br = new BufferedReader(isr);
        String name = br.readLine().trim();
        System.out.println("Hello, " + name + "!");
    }
}

*/
```

## OUTPUT:


<img width="808" height="350" alt="image" src="https://github.com/user-attachments/assets/09d9dde7-f2b0-4fb2-b3aa-39401d6fa5f0" />


## RESULT:
The Java program successfully reads the user's name from the keyboard using InputStreamReader and BufferedReader and displays a greeting message.
