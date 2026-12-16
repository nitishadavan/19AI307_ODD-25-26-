# Ex.No:4(B)  IMPLEMENT SOLID PRINCIPLES IN JAVA PROGRAM 

## QUESTION:
You are developing a YouTube-like platform. Each channel can have multiple subscribers (viewers).

Whenever the channel uploads a new video, it must instantly notify all of its subscribers.

Each subscriber prints their own message like:

"[SubscriberName]: New video from [ChannelName]! Watching now..."

The channel doesn't care who the subscribers are or how many there are—it just broadcasts the update.

Student's Objective:
Implement the Observer Pattern:

Channel = Subject
Subscriber = Observer
When a video is uploaded, all subscribed users are notified.

Notifications should include channel name and video title.

## AIM:
To implement the Observer Design Pattern in Java, where a Channel acts as a Subject and Subscribers act as Observers. Whenever a new video is uploaded, the channel automatically notifies all its subscribers with the channel name and video title.

## ALGORITHM :
1. Start the program.
2. Create an Observer interface with a notify() method that accepts the channel name and video title.
3. Create a Subscriber class that implements the Observer interface.
4. Initialize each subscriber with a name and display a notification message when notified.
5. Create a Channel class containing the channel name and a list of subscribers.
6. Define a subscribe() method to add subscribers to the channel.
7. Define an uploadVideo() method to display the uploaded video details and call the notification method.
8. Implement notifySubscribers() to iterate through all subscribers and notify them about the new video.
9. Read the channel name, subscriber names, and video titles from the user.
10. Upload each video and notify all subscribed users.
11. Stop the program.



## PROGRAM:
 ```java

Program to implement a SOLID Principles in Java Program
Developed by: D Nitish Adavan
RegisterNumber: 212224240107

import java.util.*;
interface Observer {
    void notify(String channelName, String videoTitle);
}
class Subscriber implements Observer {
    private String name;
    public Subscriber(String name){
        this.name = name;
    }
    public void notify(String Name,String video){
        System.out.println(name + ": New video from "+ Name +"! Watch now...");
    }
}
class Channel {
    private String name;
    private List<Observer> subscribers = new ArrayList<>();
    public Channel(String name){
        this.name = name;
    }
    public void subscribe(Observer subscriber){
        subscribers.add(subscriber);
    }
    public void uploadVideo(String videoTitle){
        System.out.println(name+" uploaded: "+videoTitle);
        notifySubscribers(videoTitle);
    }
    private void notifySubscribers(String videoTitle){
        for(Observer subscriber: subscribers){
            subscriber.notify(name,videoTitle);
        }
    }
}
public class prog {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String channelName = sc.nextLine();
        Channel channel = new Channel(channelName);
        int n = sc.nextInt(); sc.nextLine();
        for (int i = 0; i < n; i++) {
            String sub = sc.nextLine();
            channel.subscribe(new Subscriber(sub));
        }
        int v = sc.nextInt(); sc.nextLine();
        for (int i = 0; i < v; i++) {
            String title = sc.nextLine();
            channel.uploadVideo(title);
        }
    }
}
   

```


## OUTPUT:


<img width="1334" height="482" alt="image" src="https://github.com/user-attachments/assets/a44c61cc-007b-4a45-9236-90e2c0efcf00" />


## RESULT:
The Observer Pattern is implemented successfully in Java
