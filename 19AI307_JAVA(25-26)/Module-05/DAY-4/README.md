# Ex.No:5(D) THREAD PRIORITY

## QUESTION:
Write a java program for set the priority and name of the current thread.

Note : Read the threadname from the User

Set the Priority as 2.

## AIM:
To write a Java program to set the name of the current thread using user input and assign its priority to 2, then display the thread's name, priority, and thread group.


## ALGORITHM :
1. Start the program.
2. Create a Scanner object to read input from the user.
3. Read the thread name from the user and remove leading and trailing spaces using trim().
4. Obtain the current thread using Thread.currentThread().
5. Set the current thread's name using the setName() method.
6. Set the thread priority to 2 using the setPriority() method.
7. Display the thread priority using getPriority().
8. Display the thread name using getName().
9. Display the thread name, priority, and thread group in the required format.
10. Close the Scanner and stop the program.





## PROGRAM:
 ```
/*
Program to implement a Thread Priority Concept using Java
Developed by: D Nitish Adavan
RegisterNumber: 212224240107

import java.util.Scanner;
public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String name = sc.nextLine().trim();
        Thread t = Thread.currentThread();
        t.setName(name);
        t.setPriority(2);
        System.out.println("Priority of Thread: " + t.getPriority());
        System.out.println("Name of Thread: " + t.getName());
        System.out.println("Thread[" + t.getName() + "," + t.getPriority() + "," + t.getThreadGroup().getName() + "]");
        sc.close();
    }
}
*/
```

## OUTPUT:


<img width="836" height="339" alt="image" src="https://github.com/user-attachments/assets/fcf4e582-e55d-46f7-a043-d934b340ec10" />


## RESULT:
The Java program successfully sets the name of the current thread based on user input, assigns its priority to 2, and displays the thread's name, priority, and thread group.
