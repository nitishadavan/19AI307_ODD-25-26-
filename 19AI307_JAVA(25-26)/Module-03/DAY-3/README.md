# Ex.No:3(C) ABSTRACTION

## QUESTION:
Description:
Create abstract class GameScore with method finalScore().
Subclasses:

ArcadeGame: score = baseScore + (level × 100)

PuzzleGame: score = (attempts ≤ 3) ? 1000 - (attempts × 100) : 500

## AIM:
To write a Java program using an abstract class GameScore and implement the finalScore() method in its subclasses ArcadeGame and PuzzleGame to calculate the final game score based on different scoring rules using abstraction and method overriding.

## ALGORITHM :
1. Start the program.
2. Import the Scanner class to accept input from the user.
3. Create an abstract class named GameScore.
4. Declare an abstract method finalScore() that returns an integer.
5. Create a subclass named ArcadeGame that extends GameScore.
6. Declare baseScore and level as instance variables in ArcadeGame.
7. Define a constructor to initialize baseScore and level.
8. Override the finalScore() method to calculate the score using baseScore + (level × 100).
9. Create another subclass named PuzzleGame that extends GameScore.
10. Declare attempts as an instance variable in PuzzleGame.
11. Define a constructor to initialize attempts.
12. Override the finalScore() method to calculate the score:
    - If attempts <= 3, calculate 1000 - (attempts × 100).
    - Otherwise, return 500.
13. Define the main() method and create a Scanner object.
14. Read the game choice from the user.
15. If the choice is 1, read the base score and level, and create an ArcadeGame object.
16. If the choice is 2, read the number of attempts and create a PuzzleGame object.
17. Call the finalScore() method to calculate and display the final score.
18. Close the Scanner object.
19. Stop the program.



## PROGRAM:
 ```
/*
Program to implement a Abstraction using Java
Developed by: D Nitish Adavan
RegisterNumber: 212224240107

import java.util.Scanner;
abstract class GameScore {
    abstract int finalScore();
}
class ArcadeGame extends GameScore {
    private int baseScore;
    private int level;
    public ArcadeGame(int baseScore, int level) {
        this.baseScore = baseScore;
        this.level = level;
    }
    @Override
    int finalScore() {
        return baseScore + (level * 100);
    }
}

class PuzzleGame extends GameScore {
    private int attempts;
    public PuzzleGame(int attempts) {
        this.attempts = attempts;
    }
    @Override
    int finalScore() {
        return (attempts <= 3) ? 1000 - (attempts * 100) : 500;
    }
}

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        if (!scanner.hasNextInt()) return;
        int choice = scanner.nextInt();
        GameScore game = null;
        if (choice == 1) {
            int base = scanner.nextInt();
            int level = scanner.nextInt();
            game = new ArcadeGame(base, level);
        }
        else if (choice == 2) {
            int attempts = scanner.nextInt();
            game = new PuzzleGame(attempts);
        }
        if (game != null) {
            System.out.println(game.finalScore());
        }
        scanner.close();
    }
}
*/
```


## OUTPUT:

<img width="802" height="378" alt="image" src="https://github.com/user-attachments/assets/1df26e2f-9bad-4f0c-bffb-31ab24eb3285" />


## RESULT:

The Java program was successfully executed.
