# Ex.No:5(E) MULTITHREADING -SYNCHRONIZATION

## QUESTION:
Use a thread pool to calculate and print the square of each number from input.

## AIM:
To write a Java program using a Thread Pool and ExecutorService to calculate and print the square of each number entered by the user concurrently.

## ALGORITHM :
1. Start the program.
2. Create a Scanner object to read input from the user.
3. Read the number of integers to be processed.
4. Create a fixed thread pool of 3 threads using Executors.newFixedThreadPool(3).
5. Create an ArrayList to store the results as Future<Integer> objects.
6. Read each integer from the user.
7. Submit a task to the thread pool to calculate the square of each number.
8. Store the returned Future objects in the results list.
9. Iterate through the results list and retrieve each computed square using the get() method.
10. Display each square on the console.
11. Shut down the thread pool using the shutdown() method.
12. Stop the program.




## PROGRAM:
 ```
/*
Program to implement a Synchronization concept using Java
Developed by: D Nitish Adavan
RegisterNumber: 212224240107

import java.util.Scanner;
import java.util.concurrent.*;
import java.util.ArrayList;
import java.util.List;
public class Main{
    public static void main(String[] args) throws Exception{
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        ExecutorService pool = Executors.newFixedThreadPool(3);
        List<Future<Integer>> results = new ArrayList<>();
        for(int i = 0;i<n;i++){
        int num = sc.nextInt();
        results.add(pool.submit(()-> num * num));
        }
        for(Future<Integer> result: results){
            System.out.println("Square: "+result.get());
        }
        pool.shutdown();
    }
}
*/
```

## OUTPUT:


<img width="572" height="607" alt="image" src="https://github.com/user-attachments/assets/eb1227ef-6d4d-4b26-a1d7-8d045a331ccc" />


## RESULT:
The Java program successfully uses a fixed thread pool to calculate the squares of user-entered numbers and displays the results using Future objects.
