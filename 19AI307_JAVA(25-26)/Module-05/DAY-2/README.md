# Ex.No:5(B) SERIALIZATION AND DESERIALIZATION 

## QUESTION:
Write a Java program to read multiple UTF strings from the user, write them to a ByteArrayOutputStream using DataOutputStream, and display the byte array contents.

## AIM:
To write a Java program to read multiple strings from the user, store them in memory in UTF format using ByteArrayOutputStream and DataOutputStream, display the byte array contents, and read the strings back using DataInputStream.

## ALGORITHM :
1. Start the program.
2. Create a Scanner object to read input from the user.
3. Create a ByteArrayOutputStream to store data in memory.
4. Create a DataOutputStream using the ByteArrayOutputStream.
5. Read the number of strings to be entered by the user.
6. Consume the newline character left by nextInt().
7. Read each string from the user using nextLine().
8. Write each string in UTF format using the writeUTF() method.
9. Convert the stored data into a byte array using toByteArray().
10. Display the byte array contents and total number of bytes.
11. Create a ByteArrayInputStream using the byte array.
12. Create a DataInputStream to read the stored UTF strings.
13. Read and display each string using the readUTF() method.
14. Handle any IOException using a catch block.
15. Close the Scanner and stop the program.


## PROGRAM:
 ```
/*
Program to implement a Serialization and Deserialization using Java
Developed by: D Nitish Adavan
RegisterNumber: 212224240107

import java.io.*;
import java.util.Scanner;
public class UTFStringsInMemoryUserInput {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        try {
        // Create ByteArrayOutputStream to store data in memory
        ByteArrayOutputStream baos = new ByteArrayOutputStream();
        DataOutputStream dos = new DataOutputStream(baos);
        // Get number of strings from user
        int n = scanner.nextInt();
        scanner.nextLine(); // Consume newline
        // Read strings from user and write them in UTF format
        for (int i = 0; i < n; i++) {
            String str = scanner.nextLine();
            dos.writeUTF(str);
        }
        // Convert to byte array
        byte[] byteData = baos.toByteArray();
        // Display byte array contents
        System.out.println("Byte array contents:");
        for (int i = 0; i < byteData.length; i++) {
            if (i > 0) System.out.print(" ");
            System.out.print(byteData[i]);
        }
        System.out.println("\nTotal bytes: "+byteData.length);
        // Read strings back from memory
        ByteArrayInputStream bais = new ByteArrayInputStream(byteData);
        DataInputStream dis = new DataInputStream(bais);
        System.out.println("\nStrings read from memory:");
        for (int i = 0; i < n; i++) {
            System.out.println(dis.readUTF());
        }
        }   catch (IOException e) {
                System.out.println("Error: " + e.getMessage());
        }
        scanner.close();
    }
}
*/
```


## OUTPUT:

<img width="1232" height="799" alt="image" src="https://github.com/user-attachments/assets/0debfc06-3990-43f5-a3c5-d83d52e53b1e" />



## RESULT:
The Java program successfully reads multiple strings from the user, stores them in memory in UTF format, displays the byte array contents and total bytes, and retrieves the original strings using DataInputStream.
