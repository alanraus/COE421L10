# COE421L10 – Observer and Strategy Design Patterns

COE 421L (Introduction to Computer Systems Engineering) – Lab 10, American University of Sharjah.

## Exercise 1: Shinzo wo Sasageyo! (Observer pattern)

Eren runs on his own thread and transforms into a Titan every 5–10 seconds, losing 5 energy each time.
Every transformation notifies the characters observing him, who react through a shared `UI` object.

| File | Role |
|------|------|
| `Subject.java` | Subject interface (`addObserver`, `removeObserver`, `notifyObservers`) |
| `Observer.java` | Observer interface (`update(int energy)`) |
| `Eren.java` | Concrete subject; runs on a thread and notifies observers on each transformation |
| `TeamLeader.java` | Levi – loses 5 patience per transformation and stops observing at 0 |
| `Friend.java` | Mikasa and Armin – 50% chance to ask Eren to be safe; extra message when energy < 20 |
| `Titan.java` | Armored and Colossal Titans – 50% chance to attack; extra message when energy > 40 |
| `UI.java` | Shared, synchronized printer used by all classes |
| `Driver.java` | Builds the objects given in the lab handout |

## Running

```
javac *.java
java Driver
```

## Exercise 2: Version control

Member A created and published this repository with GitHub Desktop and added Member B as a collaborator.
Member B cloned it, committed changes and pushed them, and Member A fetched them back.
