# Ex.No:5(C)  FILE HANDLING USING JAVA
## QUESTION:
Ask the user for name, age, and email address. Write the collected data into a file called userdata.txt in a structured format.

## AIM:
To write a Java program to collect the user's name, age, and email address using keyboard input and store the information in a structured format in a file named userdata.txt using BufferedWriter and FileWriter.

## ALGORITHM :
1. Start the program.
2. Declare the file name as userdata.txt.
3. Create a Scanner object to read input from the user.
4. Read the user's name, age, and email address using nextLine().
5. Remove leading and trailing spaces using the trim() method.
6. Create a formatted string containing the user information with appropriate headings and labels.
7. Create a BufferedWriter using FileWriter to write data into userdata.txt.
8. Write the formatted user information into the file using the write() method.
9. Add a new line using the newLine() method.
10. Display the collected information on the console.
11. Handle any IOException using a catch block.
12. Close the Scanner and stop the program.




## PROGRAM:
 ```
/*
Program to implement a File Handling using Java
Developed by: D Nitish Adavan
RegisterNumber: 212224240107

import java.io.*;
import java.util.Scanner;
public class Main {
    public static void main(String[] args) {
        String fileName = "userdata.txt";
        Scanner sc = new Scanner(System.in);
        try {
            String name = sc.nextLine().trim();
            String age = sc.nextLine().trim();
            String email = sc.nextLine().trim();
            String output = "User Information\n"
            + "================\n"
            + "Name  : " + name + "\n"
            + "Age   : " + age + "\n"
            + "Email : " + email;
            try (BufferedWriter writer = new BufferedWriter(new FileWriter(fileName))) {
                writer.write(output);
                writer.newLine();
            }
            System.out.println(output);
            } catch (IOException e) {
                System.out.println("Error: " + e.getMessage());
            }
            sc.close();
    }
}
*/
```

## OUTPUT:


<img width="1006" height="402" alt="image" src="https://github.com/user-attachments/assets/7d3b1bcb-6053-4b01-9e82-c620938a9a8b" />


## RESULT:
The Java program successfully collects the user's name, age, and email address and stores the information in a structured format in userdata.txt.
