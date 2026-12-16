# Ex.No:2(C) ACCESS SPECIFIERS

## QUESTION:
Write a Java program to create a class called BankAccount with private instance variables accountNumber and balance. Provide public getter and setter methods to access and modify these variables.

## AIM:
To write a Java program to create a class named BankAccount with private instance variables accountNumber and balance, and implement public getter and setter methods to access and modify the variables using the concept of Encapsulation.

## ALGORITHM :
1. Start the program.
2. Import the Scanner class to accept input from the user.
3. Create a class named BankAccount.
4. Declare two private instance variables:
   - accountNumber of type String
   - balance of type double
5. Define a public getter method getAccountNumber() to return the account number.
6. Define a public setter method setAccountNumber() to assign the account number.
7. Define a public getter method getBalance() to return the balance.
8. Define a public setter method setBalance() to assign the balance.
9. Create the main() method in the main class.
10. Read the account number and balance from the user.
11. Create an object of the BankAccount class.
12. Use setter methods to assign the account number and balance.
13. Use getter methods to retrieve and display the account number and balance.
14. Stop the program.




## PROGRAM:
 ```
/*
Program to implement a Access Specifiers using Java
Developed by: D Nitish Adavan
RegisterNumber: 212224240107

import java.util.Scanner;
class BankAccount {
    private String accountNumber;
    private double balance;
    public String getAccountNumber() {
        return accountNumber;
    }
    public void setAccountNumber(String accountNumber) {
        this.accountNumber = accountNumber;
    }
    public double getBalance() {
        return balance;
    }
    public void setBalance(double balance) {
        this.balance = balance;
    }
}
public class prog{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        String accNo = sc.next();
        double bal = sc.nextDouble();
        
        BankAccount acc = new BankAccount();
        acc.setAccountNumber(accNo);
        acc.setBalance(bal);
        
        System.out.println("Account Number: " + acc.getAccountNumber());
        System.out.println("Balance: " + acc.getBalance());
    }
}
*/
```

## OUTPUT:

<img width="1203" height="570" alt="image" src="https://github.com/user-attachments/assets/f1bca50c-516a-4a98-8d7f-37f6b31e8edf" />


## RESULT:
The Java program was successfully executed
