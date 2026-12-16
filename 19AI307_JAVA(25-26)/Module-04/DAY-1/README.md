# Ex.No:4(A) EXCEPTION HANDLING

## QUESTION:
If an Integer object is set to null, and you attempt to call .toString() on it, what happens? How can you prevent your code from throwing an exception in such cases?

## AIM:
To write a Java program to demonstrate the behavior of a null Integer wrapper object when calling the toString() method and handle the NullPointerException using exception handling.

## ALGORITHM :
1. Start the program.
2. Import the Scanner class to accept input from the user.
3. Create a Scanner object.
4. Read an integer value from the user and store it in an Integer wrapper object.
5. Use a try block to perform the following operations:
   - If the value of the Integer object is 0, assign null to it.
   - Call the toString() method on the Integer object.
   - Display the converted string value.
6. If the object is null, calling toString() throws a NullPointerException.
7. Catch the exception using a catch block.
8. Display the message "Null Integer" when the exception occurs.
9. Stop the program





## PROGRAM:
 ```
/*
Program to implement a Exception Handling using Java
Developed by:  D Nitish Adavan
RegisterNumber: 212224240107

import java.util.*;
class prog{
    public static void main(String[] args){
        Scanner sc = new Scanner (System.in);
        try{
            Integer a =sc.nextInt();
            if(a==0){
                a=null;
            }
            System.out.println(a.toString());
            }catch(NullPointerException e){
                System.out.println("Null Integer");
            }
    }
}
*/
```


## OUTPUT:


<img width="904" height="453" alt="image" src="https://github.com/user-attachments/assets/96c0e3c5-cee1-4474-9e70-82d6c1f5c40f" />



## RESULT:
The Java program was successfully executed.
