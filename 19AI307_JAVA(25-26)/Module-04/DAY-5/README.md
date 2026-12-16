# Ex.No:4(D) DESIGN PATTERN  ---- BEHAVIOUR PATTERN

## QUESTION:
Create a ChatRoom class (mediator) and two users (colleagues) who send and receive messages through it. No direct communication allowed. (Mediator Pattern)

## AIM:
To implement the Mediator Design Pattern in Java using a ChatRoom class as a mediator and two users as colleagues, enabling them to send and receive messages through the chat room without direct communication.

## ALGORITHM :
1. Start the program.
2. Create a ChatRoom class to act as a mediator between users.
3. Maintain a HashMap in the ChatRoom to store registered users using their names as keys.
4. Define a registerUser() method to register users in the chat room.
5. Define a sendMessage() method to forward messages from the sender to the intended receiver.
6. Create a User class containing the user's name and a reference to the ChatRoom.
7. Register each user with the ChatRoom during object creation.
8. Define a send() method in the User class to send messages through the mediator.
9. Define a receive() method to display messages received from other users.
10. Read the names of two users from the user.
11. Create the ChatRoom and register both users.
12. Read the number of messages and the sender, receiver, and message content for each communication.
13. Forward each message through the ChatRoom and display it at the receiver's end.
14. Stop the program.




## PROGRAM:
 ```
/*
Program to implement a Behaviour Pattern using Java
Developed by: D Nitish Adavan
RegisterNumber: 212224240107

import java.util.*;
class ChatRoom {
    private Map<String, User> users = new HashMap<>();
    public void registerUser(User user) {
        users.put(user.getName(), user);
    }
    public void sendMessage(String from, String to, String message) {
        User receiver = users.get(to);
        if (receiver != null) {
            receiver.receive(from, message);
        }
    }
}
class User {
    private String name;
    private ChatRoom chatRoom;
    public User(String name, ChatRoom chatRoom) {
    this.name = name;
    this.chatRoom = chatRoom;
    chatRoom.registerUser(this);
    }
    public String getName() {
        return name;
    }
    public void send(String to, String message) {
        chatRoom.sendMessage(name, to, message);
    }
    public void receive(String from, String message) {
        System.out.println(from + " to " + name + ": " + message);
    }
}
public class ChatApp {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        ChatRoom chatRoom = new ChatRoom();
        String user1Name = sc.nextLine();
        String user2Name = sc.nextLine();
        User user1 = new User(user1Name, chatRoom);
        User user2 = new User(user2Name, chatRoom);
        int n = sc.nextInt();
        sc.nextLine();
        for (int i = 0; i < n; i++) {
            String sender = sc.nextLine();
            String receiver = sc.nextLine();
            String message = sc.nextLine();
            if (sender.equalsIgnoreCase(user1Name)) {
                user1.send(receiver, message);
            } else if (sender.equalsIgnoreCase(user2Name)) {
                user2.send(receiver, message);
            }
        }
        sc.close();
    }
}
*/
```


## OUTPUT:


<img width="1178" height="872" alt="image" src="https://github.com/user-attachments/assets/030ce02f-083c-4cf7-8a87-42cff3cef588" />


## RESULT:
The Mediator Design Pattern is successfully implemented in Java.
