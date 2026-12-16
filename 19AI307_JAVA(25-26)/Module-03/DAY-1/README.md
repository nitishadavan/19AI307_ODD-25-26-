# Ex.No:3(A) INHERITANCE AND AGGREGATION

## QUESTION:
A jewelry store tracks gold rates for different types of customers. The base class is Customer with attributes like customerId, name, and purchaseWeight (in grams). There are two types of customers: RegularCustomer and PremiumCustomer. RegularCustomer gets a fixed discount of 2% on the gold rate per gram. PremiumCustomer gets a 5% discount plus a special cashback. The base gold rate per gram is input at runtime. For each customer, calculate the final price they pay:

finalPrice = purchaseWeight * (goldRatePerGram - discount)

For PremiumCustomer, additionally show cashback amount (which is 1% of the final price).

## AIM:
To write a Java program using inheritance and method overriding to calculate the final gold purchase price for RegularCustomer and PremiumCustomer based on the gold rate per gram, purchase weight, and applicable discount. For PremiumCustomer, calculate and display an additional 1% cashback on the final price.

## ALGORITHM :
1. Start the program.
2. Import the Scanner and DecimalFormat classes.
3. Create a base class named Customer with attributes:
   - customerId
   - name
   - purchaseWeight
   - goldRatePerGram
4. Define a constructor in the Customer class to initialize all the attributes.
5. Define a method getDiscountRate() to return the discount percentage.
6. Define a method calculateFinalPrice() to calculate the final gold purchase price after applying the discount.
7. Define a method display() to display the customer details, discount, and final price.
8. Create a subclass named RegularCustomer that inherits from Customer.
9. Override the getDiscountRate() method to return a 2% discount.
10. Override the display() method to display RegularCustomer details.
11. Create another subclass named PremiumCustomer that inherits from Customer.
12. Override the getDiscountRate() method to return a 5% discount.
13. Define a method calculateCashback() to calculate 1% cashback on the final price.
14. Override the display() method to display PremiumCustomer details, final price, and cashback amount.
15. In the main() method, read the customer type, customer ID, name, purchase weight, and gold rate from the user.
16. Create the appropriate customer object based on the customer type.
17. Call the display() method to show the customer details and calculated price.
18. Stop the program.





## PROGRAM:
 ```java
/*
Program to implement a Inheritance and Aggregation using Java
Developed by: D Nitish Adavan
RegisterNumber: 212224240107

import java.util.Scanner;
import java.text.DecimalFormat;
class Customer {
    String customerId, name;
    double purchaseWeight, goldRatePerGram;
    Customer(String customerId, String name, double purchaseWeight, double goldRatePerGram) {
        this.customerId = customerId;
        this.name = name;
        this.purchaseWeight = purchaseWeight;
        this.goldRatePerGram = goldRatePerGram;
        
    }
    double getDiscountRate() {
        return 0;
    }
    double calculateFinalPrice() {
        double discountAmount = goldRatePerGram * getDiscountRate() / 100;
        double effectiveRate = goldRatePerGram - discountAmount;
        return purchaseWeight * effectiveRate;
    }
    void display() {
        DecimalFormat df = new DecimalFormat("0.00");
        System.out.println("Customer ID: " + customerId);
        System.out.println("Name: " + name);
        System.out.println("Customer Type: General");
        System.out.println("Purchase Weight: " + purchaseWeight + " grams");
        System.out.println("Gold Rate per Gram: " + goldRatePerGram);
        System.out.println("Discount: " + getDiscountRate() + "%");
        System.out.println("Final Price: " + df.format(calculateFinalPrice()));
    }
    
}

class RegularCustomer extends Customer {
    RegularCustomer(String customerId, String name, double purchaseWeight, double goldRatePerGram) {
        super(customerId, name, purchaseWeight, goldRatePerGram);
    }
    @Override
    double getDiscountRate() {
        return 2; 
    }
    @Override
    void display() {
        DecimalFormat df = new DecimalFormat("0.00");
        System.out.println("Customer ID: " + customerId);
        System.out.println("Name: " + name);
        System.out.println("Customer Type: Regular");
        System.out.println("Purchase Weight: " + purchaseWeight + " grams");
        System.out.println("Gold Rate per Gram: " + goldRatePerGram);
        System.out.println("Discount: " + (int) getDiscountRate() + "%");
        System.out.println("Final Price: " + df.format(calculateFinalPrice()));
    }
}

class PremiumCustomer extends Customer {
    PremiumCustomer(String customerId, String name, double purchaseWeight, double goldRatePerGram) {
        super(customerId, name, purchaseWeight, goldRatePerGram);
    }
    @Override
    double getDiscountRate() {
        return 5;
    }
    double calculateCashback() {
        return calculateFinalPrice() * 0.01;
    }
    @Override
    void display() {
        DecimalFormat df = new DecimalFormat("0.00");
        System.out.println("Customer ID: " + customerId);
        System.out.println("Name: " + name);
        System.out.println("Customer Type: Premium");
        System.out.println("Purchase Weight: " + purchaseWeight + " grams");
        System.out.println("Gold Rate per Gram: " + goldRatePerGram);
        System.out.println("Discount: " + (int) getDiscountRate() + "%");
        System.out.println("Final Price: " + df.format(calculateFinalPrice()));
        System.out.println("Cashback: " + df.format(calculateCashback()));
    }
}

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        java.util.List<String> t = new java.util.ArrayList<>();
        while (sc.hasNext()) {
            t.add(sc.next());
        }
        int n = t.size();
        String type = t.get(0);
        String id = t.get(1);
        double weight = Double.parseDouble(t.get(n - 2));
        double rate = Double.parseDouble(t.get(n - 1));
        StringBuilder nm = new StringBuilder();
        for (int i = 2; i < n - 2; i++) {
            if (i > 2) nm.append(" ");
            nm.append(t.get(i));
            
        }
        String name = nm.toString();
        boolean premium = type.equalsIgnoreCase("premium") || type.equals("2");
        Customer c;
        if (premium) {
            c = new PremiumCustomer(id, name, weight, rate);
        }
        else {
            c = new RegularCustomer(id, name, weight, rate);
        }
        c.display();
    }
}
*/
```

## OUTPUT:

<img width="1125" height="891" alt="image" src="https://github.com/user-attachments/assets/1d0c03ff-8bad-47e1-863e-dea7f987c0d6" />


## RESULT:
The Java program was successfully executed
