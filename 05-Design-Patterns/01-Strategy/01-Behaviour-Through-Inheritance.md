Some design problems turn up again and again, in project after project: code that has to support several interchangeable ways of doing one job, code that has to create the right object without knowing in advance which one, a class that must exist exactly once. This folder is about the standard answers to those problems. It starts with what such an answer is, then works through the first one on a running example, a role-playing game.

## What a design pattern is

> [!info] Design pattern
> A named, reusable solution to a design problem that keeps recurring, written as a template for arranging classes and interfaces rather than as code to copy.

Programmers who met the same problem in many projects worked out a clean solution to it. When that solution kept working, it was written down and given a name, so the next person who hit the problem could reuse the arrangement instead of reinventing it. That written-down solution is a **design pattern**: a template for clean code, which you fill in with your own class names.

A pattern is not a library you import. A library is code someone else wrote that your program calls; a pattern is a shape for your own code, and nothing gets downloaded. Two programs can follow the same pattern and share not a single line.

```mermaid
flowchart LR
    P["a problem that<br/>keeps recurring"] --> S["a clean solution<br/>worked out once"]
    S --> T["written down and named:<br/>a design pattern"]
    T -->|reused on| N["the next project<br/>with the same problem"]
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    classDef step  fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef mech  fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good  fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    class P actor
    class S step
    class T mech
    class N good
```

The standard catalogue holds **23** design patterns. Knowing all 23 by heart is not necessary. About seven or eight of them are used constantly, in real applications and in interviews on **low level design** (the design of an application's classes, how they relate to each other, and the code inside them), and those come first. The rest solve narrower problems and are worth knowing only when one of those problems appears.

## Three families of patterns

The 23 patterns are usually divided into three families, by the kind of question each pattern answers.

| Family | The question it answers | Patterns in it |
|---|---|---|
| **Creational** | how should an object be created? | Factory, Builder, Prototype, Singleton |
| **Structural** | how should classes and objects be organised? | named as each one comes up |
| **Behavioural** | how should objects behave and communicate with each other? | Strategy, the pattern in this note and the next |

```mermaid
flowchart TB
    DP["design patterns<br/>23 in the standard catalogue"] --> C["Creational<br/>how an object is created"]
    DP --> S["Structural<br/>how classes and objects are organised"]
    DP --> B["Behavioural<br/>how objects behave and communicate"]
    C --> CE["Factory, Builder,<br/>Prototype, Singleton"]
    B --> BE["Strategy"]
    classDef mech  fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef step  fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef inert fill:#3a3a3a,stroke:#5a5a5a,stroke-width:1.5px,color:#fff
    class DP mech
    class C,S,B step
    class CE,BE inert
```

The split is a way of sorting the patterns, nothing more. Which family a pattern sits in changes nothing about how it is used, and the most useful patterns come from all three: one may be creational, another structural, another behavioural. So the family gets named as each pattern comes up, and no more time is spent on it.

## Composition over inheritance

The first pattern, **Strategy**, is the clearest demonstration of a line heard often in object-oriented design:

> Prefer composition over inheritance.

**Inheritance** is one class taking over the fields and methods of another with `extends`, which models an **is-a** relationship: a car is a vehicle. **Composition**, in this phrase, means one object holding another object in a field and handing work to it, a **has-a** relationship: a car has an engine. (**UML**, the Unified Modeling Language, is the standard notation for drawing classes and their relationships as diagrams; it uses composition for one strict kind of has-a, where the part cannot outlive the whole. The slogan uses the word loosely, for any object kept in a field and used to do the work.)

Inheritance gets a great deal of praise early on: it lets a child class reuse its parent's code, and it maps neatly onto parent and child relationships. Composition is usually learned later, so a first design tends to reach for inheritance. Strategy shows where that goes wrong, and also where inheritance is still the right tool.

The method is the same as everywhere in this folder. First comes a problem, solved with inheritance. Then the requirements change three times, and each change makes the inheritance design more complicated. Only then does the pattern arrive, in the next note, as the fix.

## The game

The task: you work at a company that makes video games, and you have been asked to build a **role-playing game**, one where you play the role of a character. Your character is a player who fights enemies as they keep coming. When an enemy attacks you, your health goes down. When you defeat an enemy, you move on to the next level.

Object-oriented programming (OOP) tries to express the real world in code: in the real world everything is an object, so in a program everything is modelled as an object too. The player is an obvious object, so the design starts with a `Player`. A real-life object has two kinds of thing about it:

- **characteristics**, its state, held in fields
- **behaviour**, what it can do, written as methods

| Kind | For a player | Notes |
|---|---|---|
| characteristic | a name | every player has one |
| characteristic | health, a whole number | starts at 100 and goes down in fights with enemies or with non-player characters (NPCs, the characters the game itself controls) |
| characteristic | many more | the player's type, how they look, their level and so on |
| behaviour | `attack()` | the simplest behaviour in a fighting game: attack the enemy |
| behaviour | `move()` | forward, back, left and right; it could be split into move forward, move back, jump and roll, but one `move` is enough here |

```mermaid
classDiagram
    class Player:::mech {
        name: String
        health: int
        attack()
        move()
    }
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
```

Then comes the requirement that shapes everything: players attack in different ways. One attacks with a sword. One attacks with a bow and arrows. One casts magic spells. One attacks while flying. (Fighting games, where two characters battle head to head, differ here: in Tekken, a well-known one, characters differ by their moves and almost none carries a weapon, Yoshimitsu, one of its characters, being an exception. In a role-playing game the way of attacking is the thing that changes.)

So two facts are known:

1. the game has players, and players attack
2. players attack differently

## The design inheritance suggests

With only those two facts and the OOP fundamentals, the obvious design is inheritance. `Player` becomes a base class, and each way of attacking becomes a kind of player: a player who attacks with a sword, a player who attacks with a bow, a player who attacks with magic.

Inside `Player`, `move` is the same for everyone, at least for now, so it is **defined** there: declared and given a body. `attack` is different for every kind of player, so `Player` only **declares** it, naming the method without giving it a body, and leaves the body to each child. A method with no body is an **abstract method**, and a class that contains one is an **abstract class**. In Java the class has to be marked `abstract` explicitly; leaving the word off is a compile error, not an automatic conversion:

```java
// src/game/inheritance/Player.java
package game.inheritance;

public class Player {

    public abstract void attack();
}
```

```text
src/game/inheritance/Player.java:4: error: Player is not abstract and does not override abstract method attack() in Player
public class Player {
       ^
1 error
```

Marked `abstract`, the class compiles, and gets one more rule in exchange: nobody can create a `Player` directly, because there would be no body to run when `attack` is called on it.

```java
// src/game/inheritance/NewPlayer.java
package game.inheritance;

public class NewPlayer {

    public static void main(String[] args) {
        Player p = new Player("Alex");
    }
}
```

```text
src/game/inheritance/NewPlayer.java:7: error: Player is abstract; cannot be instantiated
        Player p = new Player("Alex");
                   ^
1 error
```

Here is the base class. Every player gets a name from the constructor and starts at a health of 100. `takeDamage` and `getHealth` are there so that the fights in the problems below can change and show a player's health.

```java
// src/game/inheritance/Player.java
package game.inheritance;

public abstract class Player {

    protected String name;
    protected int health;

    public Player(String name) {
        this.name = name;
        this.health = 100;
    }

    public void move() {
        System.out.println(name + " is moving");
    }

    public abstract void attack();

    public void takeDamage(int amount) {
        health = health - amount;
    }

    public int getHealth() {
        return health;
    }
}
```

Each kind of player **extends** `Player`. `extends` is the keyword for inheriting from a class; `implements` is for interfaces, which come in the next note. The child inherits the name, the health and `move`, and supplies only the body of `attack`. `@Override` asks the compiler to check that the method really replaces one from the parent.

```java
// src/game/inheritance/SwordPlayer.java
package game.inheritance;

public class SwordPlayer extends Player {

    public SwordPlayer(String name) {
        super(name);
    }

    @Override
    public void attack() {
        System.out.println(name + " swings a sword!");
    }
}
```

```java
// src/game/inheritance/BowPlayer.java
package game.inheritance;

public class BowPlayer extends Player {

    public BowPlayer(String name) {
        super(name);
    }

    @Override
    public void attack() {
        System.out.println(name + " shoots an arrow!");
    }
}
```

```java
// src/game/inheritance/MagicPlayer.java
package game.inheritance;

public class MagicPlayer extends Player {

    public MagicPlayer(String name) {
        super(name);
    }

    @Override
    public void attack() {
        System.out.println(name + " casts a fireball!");
    }
}
```

The driver code in `Main` creates three players, Alex with a sword, Eddie with a bow and Harry with magic, and lets each one attack. Every variable has the type `Player`, and Java runs whichever `attack` belongs to the object actually behind the variable. This is **polymorphism**: one call, `p1.attack()`, runs different code depending on which object the reference points to.

```java
// src/game/inheritance/Main.java
package game.inheritance;

public class Main {

    public static void main(String[] args) {
        Player p1 = new SwordPlayer("Alex");
        Player p2 = new BowPlayer("Eddie");
        Player p3 = new MagicPlayer("Harry");

        p1.move();
        p1.attack();
        p2.attack();
        p3.attack();
    }
}
```

```text
Alex is moving
Alex swings a sword!
Eddie shoots an arrow!
Harry casts a fireball!
```

```mermaid
classDiagram
    direction TB
    class Player:::mech {
        <<abstract>>
        #name: String
        #health: int
        +move() void
        +attack()* void
    }
    class SwordPlayer:::step {
        +attack() void
    }
    class BowPlayer:::step {
        +attack() void
    }
    class MagicPlayer:::step {
        +attack() void
    }
    Player <|-- SwordPlayer : extends
    Player <|-- BowPlayer : extends
    Player <|-- MagicPlayer : extends
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
```

In the diagram, `attack()` in `Player` is drawn in italics, which is how a class diagram marks an abstract method, and `<<abstract>>` above the name labels the class as abstract. The symbol in front of each member gives its visibility, here and in every class diagram in this folder: `+` public, `-` private, and `#` protected. `name` and `health` are protected, visible to the child classes, which is what lets `SwordPlayer` print `name`. A line ending in a hollow triangle points from a child class to the class it extends. The design even reads well aloud: a sword player is a player, a bow player is a player, a magic player is a player. Inheritance is the is-a relationship, and the is-a relationship is being followed properly.

So where is the problem? So far there is none, because these were the initial requirements. As the requirements change, this architecture gets more and more complicated. Three changes show how.

## Problem 1: players change weapons

The new requirement: a player can pick up another weapon. Alex starts with a sword. In a fight, Alex defeats a player who had a bow, the bow falls to the ground, and Alex picks it up, dropping the sword. (A player holds one weapon at a time here; holding several would need a list, which this example leaves out.)

Can the bow simply be given to Alex? Not directly. Alex was created as a `SwordPlayer`, and sword-fighting is welded into that object's class. Java always allows one thing, though: pointing the variable `p1` at a brand-new object of another class.

```java
// src/game/inheritance/WeaponChange.java
package game.inheritance;

public class WeaponChange {

    public static void main(String[] args) {
        Player p1 = new SwordPlayer("Alex");
        p1.attack();
        p1.takeDamage(20);
        System.out.println("Health after the fight: " + p1.getHealth());

        // Alex picks up a bow: the only way is a new object
        p1 = new BowPlayer("Alex");
        p1.attack();
        System.out.println("Health after switching to the bow: " + p1.getHealth());
    }
}
```

```text
Alex swings a sword!
Health after the fight: 80
Alex shoots an arrow!
Health after switching to the bow: 100
```

Alex now shoots arrows, but the fight that brought his health down to **80** has been forgotten: the health is back at **100**. `p1 = new BowPlayer("Alex")` did not change Alex's weapon. It replaced Alex with a different object, built from scratch with default values.

```mermaid
flowchart LR
    V["variable p1"] -.->|before| A["SwordPlayer object<br/>name Alex, health 80<br/>plus level, experience..."]
    V ==>|after p1 = new BowPlayer| B["BowPlayer object<br/>name Alex, health 100<br/>everything else at defaults"]
    classDef actor  fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    classDef inert  fill:#3a3a3a,stroke:#5a5a5a,stroke-width:1.5px,color:#fff
    classDef broken fill:#7a1f1f,stroke:#b03030,stroke-width:1.5px,color:#fff
    class V actor
    class A inert
    class B broken
```

The old object, in the part of memory Java keeps objects in (the heap), held everything the game had stored about Alex: health, and in a real game experience, level and more. The new object holds none of it. To keep playing the same Alex, every one of those values would have to be copied from the old object to the new one, by hand, each time a weapon changes. The old object meanwhile sits in memory, unreachable, until the garbage collector (the part of Java that frees memory no variable points to any more) reclaims it. That part is a small problem. The copying is the big one: changing only a player's weapon forces a whole new player.

## Problem 2: class explosion

The second change is new attacks. An axe arrives, so an `AxePlayer` joins the other three. More attacks mean more classes, and on its own that is not an issue.

The issue comes with the next requirement: players are now divided into types, or categories. Some are **warriors**, some are **assassins** and some are **knights**, and a player of any type can fight with any of the four weapons. With inheritance, every pairing of a type and a weapon needs a class of its own:

| | sword | bow | magic | axe |
|---|---|---|---|---|
| **warrior** | `WarriorSwordPlayer` | `WarriorBowPlayer` | `WarriorMagicPlayer` | `WarriorAxePlayer` |
| **assassin** | `AssassinSwordPlayer` | `AssassinBowPlayer` | `AssassinMagicPlayer` | `AssassinAxePlayer` |
| **knight** | `KnightSwordPlayer` | `KnightBowPlayer` | `KnightMagicPlayer` | `KnightAxePlayer` |

Three types times four weapons is **12** classes. Now add one more way of attacking, a spear. One new attack means one new class in every row: a warrior spear player, an assassin spear player and a knight spear player, **3** more classes for a single new weapon, **15** in all. A fourth type would add a whole new row of five. This runaway growth, where every new option multiplies the number of classes instead of adding one, is called **class explosion**.

```mermaid
xychart-beta
    title "Classes needed with three player types"
    x-axis "weapons in the game" [1, 2, 3, 4, 5, 6]
    y-axis "type-and-weapon classes" 0 --> 20
    bar [3, 6, 9, 12, 15, 18]
```

## Problem 3: more and more inheritance

The third change makes the inheritance itself more complicated. Start again from the original three classes, `SwordPlayer`, `BowPlayer` and `MagicPlayer`, and add a special kind of player: a dragon. A dragon attacks by breathing fire, and a dragon can also fly, so `DragonPlayer` gets the usual `attack` and one extra method, `fly`, that only it has:

```java
// src/game/flying/DragonPlayer.java
package game.flying;

import game.inheritance.Player;

public class DragonPlayer extends Player {

    public DragonPlayer(String name) {
        super(name);
    }

    @Override
    public void attack() {
        System.out.println(name + " breathes fire!");
    }

    public void fly() {
        System.out.println(name + " flies using wings!");
    }
}
```

```java
// src/game/flying/Main.java
package game.flying;

public class Main {

    public static void main(String[] args) {
        DragonPlayer d1 = new DragonPlayer("Aegon");
        d1.attack();
        d1.fly();
    }
}
```

```text
Aegon breathes fire!
Aegon flies using wings!
```

That works, until more flyers arrive. An eagle player can fly too, though it attacks in its own way. Writing `fly` again in `EaglePlayer`, and again in every flying player after it, repeats the same code in many classes, which breaks the **Don't Repeat Yourself** principle (DRY: each piece of knowledge should live in one place, so a change is made once).

The tempting fix is to move `fly` up into `Player` and define it there once. But then every player can fly: `p1.fly()` would make the sword player, the bow player and the magic player fly as well, because every child inherits every method its parent defines. Only dragons and eagles should fly.

Leaving `fly` only in `DragonPlayer` has its own cost. A variable of type `Player` can call only the methods that `Player` declares, whatever object it points to, so the usual `Player p1` cannot fly even when it points to a dragon:

```java
// src/game/flying/ParentReference.java
package game.flying;

import game.inheritance.Player;

public class ParentReference {

    public static void main(String[] args) {
        Player p1 = new DragonPlayer("Aegon");
        p1.fly();
    }
}
```

```text
src/game/flying/ParentReference.java:10: error: cannot find symbol
        p1.fly();
          ^
  symbol:   method fly()
  location: variable p1 of type Player
1 error
```

To call `fly`, the variable has to be a `DragonPlayer`. But then Problem 1 cannot even be worked around any more. If the dragon wants to drop its fire and pick up a sword, the variable cannot be pointed at a `SwordPlayer`, because `DragonPlayer` and `SwordPlayer` are siblings: both extend `Player`, but neither is the other.

```java
// src/game/flying/SiblingSwap.java
package game.flying;

import game.inheritance.SwordPlayer;

public class SiblingSwap {

    public static void main(String[] args) {
        DragonPlayer d1 = new DragonPlayer("Aegon");
        d1 = new SwordPlayer("Aegon");
    }
}
```

```text
src/game/flying/SiblingSwap.java:10: error: incompatible types: SwordPlayer cannot be converted to DragonPlayer
        d1 = new SwordPlayer("Aegon");
             ^
1 error
```

A `Player` variable could hold either sibling, but a `Player` variable cannot call `fly`. The only way out is class explosion again: a dragon sword player, a dragon bow player, a dragon magic player, and the same for the eagle.

The DRY part at least seems fixable, with one more level of inheritance. A special abstract class, `FlyablePlayer`, extends `Player` and defines `fly` once. Every flying player extends `FlyablePlayer` instead of `Player`, inheriting `move` and the abstract `attack` from `Player` plus `fly` from its new parent, so none of them defines `fly` itself. The `DragonPlayer` below lives in a different package from the one above, `game.flyable`, and extends `FlyablePlayer` instead of defining its own `fly`.

```java
// src/game/flyable/FlyablePlayer.java
package game.flyable;

import game.inheritance.Player;

public abstract class FlyablePlayer extends Player {

    public FlyablePlayer(String name) {
        super(name);
    }

    public void fly() {
        System.out.println(name + " flies using wings!");
    }
}
```

```java
// src/game/flyable/DragonPlayer.java
package game.flyable;

public class DragonPlayer extends FlyablePlayer {

    public DragonPlayer(String name) {
        super(name);
    }

    @Override
    public void attack() {
        System.out.println(name + " breathes fire!");
    }
}
```

```java
// src/game/flyable/EaglePlayer.java
package game.flyable;

public class EaglePlayer extends FlyablePlayer {

    public EaglePlayer(String name) {
        super(name);
    }

    @Override
    public void attack() {
        System.out.println(name + " dives with its talons!");
    }
}
```

Inheritance was used to solve a problem inheritance caused. It holds until the next flyer: a **flying man**, who has no wings but a jetpack strapped to his back, a modern player. The `fly` in `FlyablePlayer` flies with wings, so the flying man has to override it:

```java
// src/game/flyable/FlyingMan.java
package game.flyable;

public class FlyingMan extends FlyablePlayer {

    public FlyingMan(String name) {
        super(name);
    }

    @Override
    public void attack() {
        System.out.println(name + " swings a sword!");
    }

    @Override
    public void fly() {
        System.out.println(name + " flies using a jetpack!");
    }
}
```

```java
// src/game/flyable/Main.java
package game.flyable;

public class Main {

    public static void main(String[] args) {
        FlyablePlayer aegon = new DragonPlayer("Aegon");
        FlyablePlayer eagle = new EaglePlayer("Talon");
        FlyablePlayer rocket = new FlyingMan("Rocket");

        aegon.attack();
        aegon.fly();
        eagle.fly();
        rocket.fly();
    }
}
```

```text
Aegon breathes fire!
Aegon flies using wings!
Talon flies using wings!
Rocket flies using a jetpack!
```

One jet flyer overriding `fly` is fine. Many jet flyers would each repeat the same override, which breaks DRY again. The fix by inheritance is to break the hierarchy once more and add another level: `FlyableWithWings` for the eagle and the dragon, `FlyableWithJet` for the flying man.

```mermaid
classDiagram
    direction TB
    class Player:::mech {
        <<abstract>>
        +move() void
        +attack()* void
    }
    class FlyablePlayer:::step {
        <<abstract>>
        +fly() void
    }
    class FlyableWithWings:::broken {
        <<abstract>>
        +fly() void
    }
    class FlyableWithJet:::broken {
        <<abstract>>
        +fly() void
    }
    class SwordPlayer:::inert
    class BowPlayer:::inert
    class MagicPlayer:::inert
    class EaglePlayer:::inert
    class DragonPlayer:::inert
    class FlyingMan:::inert
    Player <|-- SwordPlayer
    Player <|-- BowPlayer
    Player <|-- MagicPlayer
    Player <|-- FlyablePlayer
    FlyablePlayer <|-- FlyableWithWings
    FlyablePlayer <|-- FlyableWithJet
    FlyableWithWings <|-- EaglePlayer
    FlyableWithWings <|-- DragonPlayer
    FlyableWithJet <|-- FlyingMan
    classDef mech   fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef step   fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef broken fill:#7a1f1f,stroke:#b03030,stroke-width:1.5px,color:#fff
    classDef inert  fill:#3a3a3a,stroke:#5a5a5a,stroke-width:1.5px,color:#fff
```

That is three levels of inheritance below `Player`, and class explosion has not even been counted yet. The flying man can attack with a sword, a bow or magic, so he needs a flying man sword player, a flying man bow player and a flying man magic player; the eagle needs the same three, and so does the dragon. The design ends up stuck between class explosion and an ever-deeper hierarchy. That is the third problem: **more and more inheritance**. It has been put in one line:

> The solution to inheritance is not more inheritance.

## What the design actually needs

The three problems, side by side:

| Problem | What went wrong | What fixing it with inheritance cost |
|---|---|---|
| players change weapons | the weapon is fixed by the object's class | a new object, and every value copied across by hand |
| class explosion | weapon and player type are both baked into the class | one class per pairing: 12, then 15 with a spear |
| more and more inheritance | flying is shared by some players but not all | more abstract levels, and DRY broken again at each one |

Each time, inheritance sounded right at the start, since every kind of player really is a player, and each time it made the whole game more complicated. Read the other way round, the table says what the design actually needs:

- a player keeps the same identity and state for the whole game
- the way a player attacks can change without creating a new player
- several players can use the same attack, without a class per pairing
- a new attack can be added without touching the player's own code

```mermaid
flowchart LR
    I["inheritance:<br/>the weapon is part of<br/>what the player is"] --> P1["new object<br/>on every weapon change"]
    I --> P2["a class for every<br/>type and weapon pairing"]
    I --> P3["deeper hierarchies<br/>for shared behaviour"]
    P1 --> N["needed: the player and<br/>its way of attacking<br/>kept apart"]
    P2 --> N
    P3 --> N
    classDef broken fill:#7a1f1f,stroke:#b03030,stroke-width:1.5px,color:#fff
    classDef step   fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef good   fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    class I broken
    class P1,P2,P3 step
    class N good
```

All four come down to one thing: what a player is and what a player attacks with have to be kept apart.
