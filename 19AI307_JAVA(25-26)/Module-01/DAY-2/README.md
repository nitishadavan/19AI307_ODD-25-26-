# Ex.No:1(B) CONDITIONAL STATEMENT

## QUESTION:
You are given the lengths of three sides of a triangle. Determine whether the triangle is:

"Equilateral" – all sides equal

"Isosceles" – two sides equal

"Scalene" – all sides different

If the sides don’t form a triangle (triangle inequality fails), print "Not a triangle"


## AIM:
To write a Java program to determine the type of triangle based on the lengths of its three sides and check whether the given sides form a valid triangle using the triangle inequality theorem.



## ALGORITHM :
1. Start the program.
2. Import the Scanner class to accept input from the user.
3. Create a Scanner object.
4. Read the three side lengths of the triangle as integers a, b, and c.
5. Check whether the given sides satisfy the triangle inequality:
   - If a + b <= c or a + c <= b or b + c <= a, print "Not a triangle".
6. Otherwise, check the type of triangle:
   - If a == b && b == c, print "Equilateral".
   - If a == b || b == c || a == c, print "Isosceles".
   - Otherwise, print "Scalene".
7. Close the Scanner object.
8. Stop the program.



## PROGRAM:
 ```java
/*
Program to implement a conditional statement using Java
Developed by: D Nitish Adavan
RegisterNumber: 212224240107
import java.util.Scanner;
public class Main{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        int a = sc.nextInt();
        int b = sc.nextInt();
        int c = sc.nextInt();
        
        if(a+b<=c  || a+c<=b || b+c<=a){
            System.out.println("Not a triangle");
        }
        else if(a==b && b==c){
            System.out.println("Equilateral");
        }
        else if(a==b || b==c || a==c){
            System.out.println("Isosceles");
        }
        else{
            System.out.println("Scalene");
        }
    }
}
*/
```



## OUTPUT:

<img width="982" height="301" alt="image" src="https://github.com/user-attachments/assets/3b44efa5-ba50-438d-988d-fa416f1d6290" />



## RESULT:

The Java program was successfully executed.
