# Ex.No:3(D)    INTERFACE 

## QUESTION:
You are programming bots that analyze weather data. Each bot must implement a common interface and give a prediction.


 Bot Types:

SunBot: Predicts "HOT" if temperature > 30, else "MODERATE".

RainBot: Predicts "COLD" if temperature < 20, else "WARM".

## AIM:
To write a Java program using an interface named WeatherBot that is implemented by the classes SunBot and RainBot to predict weather conditions based on the given temperature using interfaces and method overriding.

## ALGORITHM :
1. Start the program.
2. Import the Scanner class to accept input from the user.
3. Create an interface named WeatherBot.
4. Declare a method predict(double temperature) in the interface to return a String prediction.
5. Create a class named SunBot that implements the WeatherBot interface.
6. Implement the predict() method in SunBot:
   - If temperature is greater than 30, return "HOT".
   - Otherwise, return "MODERATE".
7. Create a class named RainBot that implements the WeatherBot interface.
8. Implement the predict() method in RainBot:
   - If temperature is less than 20, return "COLD".
   - Otherwise, return "WARM".
9. Define the main() method and create a Scanner object.
10. Read the temperature and bot type from the user.
11. If bot type is 1, create a SunBot object.
12. Otherwise, create a RainBot object.
13. Call the predict() method using the selected bot.
14. Display the weather prediction.
15. Stop the program.



## PROGRAM:
 ```
/*
Program to implement a Interface using Java
Developed by: D Nitish Adavan
RegisterNumber: 212224240107

import java.util.Scanner;
interface WeatherBot {
    String predict(double temperature);
}
class SunBot implements WeatherBot {
    public String predict(double temperature) {
        if (temperature > 30) {
            return "HOT";
        }
        return "MODERATE";
    }
}
class RainBot implements WeatherBot {
    public String predict(double temperature) {
        if (temperature < 20) {
            return "COLD";
        }
        return "WARM";
    }
}
public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        double temperature = sc.nextDouble();
        int botType = sc.nextInt();
        WeatherBot bot;
        if (botType == 1) {
            bot = new SunBot();
        } else {
            bot = new RainBot();
        }
        System.out.println(bot.predict(temperature));
    }
}
*/
```


## OUTPUT:

<img width="566" height="350" alt="image" src="https://github.com/user-attachments/assets/a2b0588e-fdf7-419a-ad3f-02f0dff64aff" />


## RESULT:

The Java program was successfully executed
