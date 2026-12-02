The previous note built the game's players with inheritance and broke the design three ways: changing a weapon meant replacing the whole player object, every pairing of player type and weapon needed its own class, and flying players pushed the hierarchy three levels deep. All three came from one mistake, the weapon being part of what a player is. This note separates the two, and the result is the Strategy pattern.

## What a player is and what a player uses

> [!info] Intrinsic and extrinsic
> An intrinsic property belongs to the object itself and comes from inside it; an extrinsic property is something the object uses, which could be swapped without the object becoming a different object.

Go back to the player and ask of each part whether it is the player's own, or something the player happens to be using.

| Part | Does it change? | Intrinsic or extrinsic |
|---|---|---|
| name | no: a player called Alex stays Alex | intrinsic |
| health | yes, but only through the player's own events: a fight lowers it, a potion raises it | intrinsic |
| `move` | no: every player moves the same way | intrinsic |
| what the player attacks with | yes: sword today, bow tomorrow | extrinsic |

The inheritance design made the weapon intrinsic. `SwordPlayer` names the class after the weapon, so that object attacks with a sword for its whole life, and giving it a bow meant a new object and copying every value across. The weapon should have been extrinsic: the player is one thing, and what it attacks with is another.

So instead of saying Alex is a sword player, say **Alex has a sword**. Alex and the sword are independent objects, joined by a has-a relationship: the player keeps the sword in a field. If Alex later picks up a bow, only that link moves, and the sentence becomes Alex has a bow. This is composition in the sense of the slogan from the previous note, one object holding another and using it.

```mermaid
flowchart LR
    subgraph ISA["is-a: the weapon is part of the class"]
        SP["SwordPlayer Alex"]
    end
    subgraph HASA["has-a: the weapon is a separate object"]
        A["Player Alex"] -->|has a| S["Sword"]
        A -.->|later: has a| B["Bow"]
    end
    classDef broken fill:#7a1f1f,stroke:#b03030,stroke-width:1.5px,color:#fff
    classDef mech   fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good   fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    class SP broken
    class A mech
    class S,B good
```

Has-a answers each problem from the previous note:

- **changing weapons**: the link to the weapon changes and the player object stays, with its health, level and everything else
- **class explosion**: Alex is a warrior, and he can use a sword or a bow; no class has to combine a player type with a weapon, no `WarriorSwordPlayer` or `WarriorBowPlayer`, and the number of player classes stays fixed however many weapons exist
- **several players, one attack**: if Aegon the dragon, who breathed fire, now wants a sword as well, Alex has a sword and Aegon has a sword; inheritance would have needed a separate class for each of them

## A first attempt: a sword field

Here is has-a in its plainest form. A `Sword` class holds the attacking logic, which here only prints a line; in a real game it would be the code that swings a sword. `Player` keeps a `Sword` in a field, and its own `attack` does nothing but call the sword's.

```java
// src/game/composition/Sword.java
package game.composition;

public class Sword {

    public void attack() {
        System.out.println("Attacking with a sword");
    }
}
```

```java
// src/game/composition/Player.java
package game.composition;

public class Player {

    private final String name;
    private final Sword sword = new Sword();

    public Player(String name) {
        this.name = name;
    }

    public void attack() {
        System.out.print(name + ": ");
        sword.attack();
    }
}
```

```java
// src/game/composition/Main.java
package game.composition;

public class Main {

    public static void main(String[] args) {
        Player alex = new Player("Alex");
        Player aegon = new Player("Aegon");

        alex.attack();
        aegon.attack();
    }
}
```

```text
Alex: Attacking with a sword
Aegon: Attacking with a sword
```

The weapon is no longer part of the class name: there is one `Player` class, and any player, Alex or Aegon, can have a sword. But look at the field's type: `Sword`. To give a player a bow tomorrow, someone has to open `Player`, delete `Sword`, and write `Bow` in its place. The weapon is still fixed in the class; it has only moved from the class name to a field type. That breaks the **Open-Closed Principle**, which says a class should be open for extension but closed for modification: adding a new weapon should mean adding code, not editing `Player`. So has-a is the right direction, but this is not yet how to use it.

> [!info] SOLID
> Five design principles that keep classes easy to change, named by their initials. **Single Responsibility**: a class should have one reason to change. **Open-Closed**: a class should be open for extension but closed for modification. **Liskov Substitution**: any implementation of a type must work wherever the type is expected. **Interface Segregation**: no class should be forced to depend on methods it does not use, so large interfaces are split into smaller ones. **Dependency Inversion**: high-level code should depend on abstractions, not on low-level details.

## Separate what varies

The Strategy pattern supplies the how, in two rules.

1. **Separate what varies.** Take everything in a class that keeps changing out of it, and leave in it only what stays the same.
2. **Give each thing that varies a family of its own.** What was taken out goes into its own hierarchy of classes, one class per variant.

Apply the first rule to `Player`. The name stays. Health stays: it changes, but only through the player's own events, as the table above showed. `move` stays, since it is the same for every player. `attack` is the one that differs from player to player, so `attack` is taken out of `Player`.

```mermaid
flowchart LR
    subgraph KEEP["stays in Player"]
        N["name"]
        H["health"]
        M["move()"]
    end
    subgraph OUT["taken out: its own family"]
        AT["the attack:<br/>sword, bow, magic, fire..."]
    end
    KEEP -->|has a| OUT
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    class N,H,M mech
    class AT good
```

## The attack strategy

Apply the second rule. There are many ways to attack, and each becomes a class of its own: one class that attacks with a sword, one with a bow, and so on, each with an `attack` method saying how. For a player to accept any of them, they need a common type, so an interface sits on top:

```java
// src/game/delegation/AttackStrategy.java
package game.delegation;

public interface AttackStrategy {
    void attack();
}
```

An **interface** declares methods without defining them; any class that `implements` it promises to supply the bodies. `AttackStrategy` names the family: the different strategies a player can attack with. Each way of attacking implements it.

```java
// src/game/delegation/SwordAttack.java
package game.delegation;

public class SwordAttack implements AttackStrategy {

    @Override
    public void attack() {
        System.out.println("Swings a sword!");
    }
}
```

```java
// src/game/delegation/BowAttack.java
package game.delegation;

public class BowAttack implements AttackStrategy {

    @Override
    public void attack() {
        System.out.println("Shoots an arrow!");
    }
}
```

The names follow a convention. The interface carries the word strategy, `AttackStrategy`, because it stands for the whole family. The classes are named after what they do, `SwordAttack` and `BowAttack`, rather than `SwordStrategy` and `BowStrategy`: each one is a type of attack strategy. More can be added beside them at any time: an axe attack, a spear attack, a fire attack.

Now the player gets a has-a relationship with the family, not with one member of it. Its field has the interface type `AttackStrategy`, so it can hold any class that implements it. `Player` still has an `attack` method, but that method no longer knows how to attack. It **delegates**: it does not do the job itself, it hands the job to the strategy it holds and calls `attackStrategy.attack()`.

```java
// src/game/delegation/Player.java
package game.delegation;

public class Player {

    private final String name;
    private int health;
    private AttackStrategy attackStrategy;

    public Player(String name, AttackStrategy attackStrategy) {
        this.name = name;
        this.health = 100;
        this.attackStrategy = attackStrategy;
    }

    public void setAttackStrategy(AttackStrategy attackStrategy) {
        this.attackStrategy = attackStrategy;
    }

    public void attack() {
        System.out.print(name + " attacks: ");
        attackStrategy.attack();
    }

    public void takeDamage(int amount) {
        health = health - amount;
    }

    public int getHealth() {
        return health;
    }
}
```

`Player` is now a concrete class, not an abstract one, so `new Player(...)` works. The strategy arrives through the constructor, and `setAttackStrategy`, a setter, replaces it later.

```mermaid
---
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    autonumber
    participant M as Main
    box rgba(47,110,166,0.45) The player
        participant P as Player<br/>Alex
    end
    box rgba(176,138,46,0.45) Its current strategy
        participant S as SwordAttack
    end
    M->>P: attack()
    P->>P: print Alex attacks:
    P->>S: attackStrategy.attack()
    S-->>P: prints Swings a sword!
    P-->>M: done
```

Now replay Problem 1 from the previous note. Alex starts with a sword, loses 20 health in a fight, then picks up a bow:

```java
// src/game/delegation/Main.java
package game.delegation;

public class Main {

    public static void main(String[] args) {
        Player p1 = new Player("Alex", new SwordAttack());
        p1.attack();
        p1.takeDamage(20);
        System.out.println("Health after the fight: " + p1.getHealth());

        // Alex picks up a bow: same object, new strategy
        p1.setAttackStrategy(new BowAttack());
        p1.attack();
        System.out.println("Health after switching to the bow: " + p1.getHealth());
    }
}
```

```text
Alex attacks: Swings a sword!
Health after the fight: 80
Alex attacks: Shoots an arrow!
Health after switching to the bow: 80
```

The inheritance version printed 100 after the switch, because it had built a new Alex. This one prints **80**: the same object, with the same health, now holding a different strategy. Nothing had to be copied.

How does the game decide when to switch? With ordinary logic: when the player picks up a weapon, the code that handles the pickup calls `setAttackStrategy` with the matching strategy, a `BowAttack` if it was a bow, a spear attack if it was a spear, a fire attack if it was fire.

## Three families

Attacking was not the only thing that varied. The previous note also had player types (warrior, assassin, knight), which caused the class explosion, and flying, which caused the deep hierarchy. Each gets the same treatment: a family of its own, with an interface on top, and a has-a link from `Player`. The attack family below has fire and spear, the attacks the dragon and the newest weapon need; the axe from the previous note would be one more class in it, written exactly like the others.

| Family | Interface | Its methods | Members |
|---|---|---|---|
| how a player attacks | `AttackStrategy` | `attack()` | `SwordAttack`, `BowAttack`, `MagicAttack`, `FireAttack`, `SpearAttack` |
| what type a player is | `CharacterTypeStrategy` | `getTypeName()`, `specialMove()` | `WarriorType`, `AssassinType`, `KnightType` |
| how a player flies | `FlyStrategy` | `fly()` | `FlyWithWings`, `FlyWithJet`, `FlyNoWay` |

The type family reports the type's name and holds a special move for each type: an assassin performs a stealth strike, a knight a shield bash, a warrior a powerful battle roar. A type could carry more of its own behaviour the same way. `FlyNoWay` is the strategy for players who cannot fly at all, and it gets a section of its own below.

`Player` now holds three strategies and delegates to each: `attack` to the attack strategy, `fly` to the fly strategy, and the type's name, shown by `showStatus`, to the type strategy.

```mermaid
classDiagram
    direction LR
    class Player:::mech {
        -name: String
        -attackStrategy: AttackStrategy
        -flyStrategy: FlyStrategy
        -typeStrategy: CharacterTypeStrategy
        +attack() void
        +fly() void
        +showStatus() void
    }
    class AttackStrategy:::step {
        <<interface>>
        +attack() void
    }
    class FlyStrategy:::step {
        <<interface>>
        +fly() void
    }
    class CharacterTypeStrategy:::step {
        <<interface>>
        +getTypeName() String
        +specialMove() void
    }
    class SwordAttack:::good
    class BowAttack:::good
    class FireAttack:::good
    class FlyWithWings:::good
    class FlyWithJet:::good
    class FlyNoWay:::good
    class WarriorType:::good
    class AssassinType:::good
    class KnightType:::good
    Player --> AttackStrategy : has a
    Player --> FlyStrategy : has a
    Player --> CharacterTypeStrategy : has a
    AttackStrategy <|.. SwordAttack
    AttackStrategy <|.. BowAttack
    AttackStrategy <|.. FireAttack
    FlyStrategy <|.. FlyWithWings
    FlyStrategy <|.. FlyWithJet
    FlyStrategy <|.. FlyNoWay
    CharacterTypeStrategy <|.. WarriorType
    CharacterTypeStrategy <|.. AssassinType
    CharacterTypeStrategy <|.. KnightType
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
```

The dashed arrows with hollow heads mean implements; the solid arrows are the player's has-a links. (`MagicAttack` and `SpearAttack` are left out of the picture only to keep it readable.)

Every player is now one class with three strategies handed in, and every combination is a matter of what gets passed to the constructor:

| Player | Attack | Type | Flying |
|---|---|---|---|
| Alex | `new SwordAttack()` | `new WarriorType()` | `new FlyNoWay()` |
| Eddie, the bow player from the previous note, now an assassin | `new BowAttack()` | `new AssassinType()` | `new FlyNoWay()` |
| Aegon, the dragon | `new FireAttack()` | `new AssassinType()` | `new FlyWithWings()` |
| a sword-fighting assassin with wings | `new SwordAttack()` | `new AssassinType()` | `new FlyWithWings()` |
| a bow-fighting warrior with a jetpack | `new BowAttack()` | `new WarriorType()` | `new FlyWithJet()` |

Count what this buys. Five attacks, three types and three ways of flying make 5 × 3 × 3 = **45** different players. Inheritance would have needed a class for each of the 45. Here they come from **15** classes: one `Player`, three interfaces and eleven strategies. A sixth attack adds one class and 9 more possible players; it does not touch `Player` at all.

## FlyNoWay and the Liskov trade-off

Some players cannot fly, so they are given `FlyNoWay`, whose `fly` does nothing but report that the player cannot fly. It could equally throw an exception.

That raises the **Liskov Substitution Principle**: any implementation of a type must be usable wherever the type is expected, without surprising the code that uses it. Code holding a `FlyStrategy` calls `fly()` expecting the character to fly, and `FlyNoWay` refuses. By that reading the principle is broken here, and on purpose: it is the trade-off this design accepts in exchange for one `Player` class that also covers players who cannot fly. In practice nothing is surprised, because the same programmer writes the `Player` code and every fly strategy, and picks `FlyNoWay` precisely to stop a player flying; whoever assigns it knows that calling `fly` on that player will not make it fly.

> [!note] Whether it really breaks Liskov depends on the contract.
> If `FlyStrategy` promises that `fly()` moves the character through the air, `FlyNoWay` breaks that promise. If the contract says from the start that a strategy may be unable to fly, and callers are written for that, then `FlyNoWay` keeps the contract and nothing is violated. A refusal breaks Liskov only when the contract never announced it.

## Why not just an if-else

There is a way to avoid all these classes: keep every attack inside `Player`, and pick one by name with a condition.

```java
// src/game/conditional/Player.java
package game.conditional;

public class Player {

    private final String name;

    public Player(String name) {
        this.name = name;
    }

    public void attack(String type) {
        if (type.equals("SWORD")) {
            System.out.println(name + " swings a sword!");
        } else if (type.equals("BOW")) {
            System.out.println(name + " shoots an arrow!");
        } else {
            System.out.println(name + " has no attack called " + type);
        }
    }
}
```

```java
// src/game/conditional/Main.java
package game.conditional;

public class Main {

    public static void main(String[] args) {
        Player alex = new Player("Alex");
        alex.attack("SWORD");
        alex.attack("BOW");
        alex.attack("FIRE");
    }
}
```

```text
Alex swings a sword!
Alex shoots an arrow!
Alex has no attack called FIRE
```

(The strings are compared with `equals`, which compares their contents.) It runs, and no strategy classes were needed. The cost shows the moment fire is added: someone has to open `Player` and write another `else if` for `FIRE`, and the same again for every attack after it.

| Principle | What the if-else does to it | What Strategy does instead |
|---|---|---|
| **Open-Closed**: extend by adding code, not by editing it | every new attack is an edit to `Player` | a new attack is a new class; `Player` is untouched |
| **Dependency Inversion**: high-level code should depend on an abstraction, not on low-level details | `Player`, the high-level module, contains the low-level details of how every weapon attacks | `Player` depends only on the `AttackStrategy` interface and delegates the details |
| **Single Responsibility**: one class, one reason to change | `Player` changes when the player changes and whenever any weapon does | each attack lives in its own class, and each class has its own job |

So by following one pattern, the design ends up following three of the five SOLID principles without aiming at them, and breaking a fourth, Liskov, only with a reason. The fifth, Interface Segregation, is not at stake: each strategy interface is already small, one or two methods. A chain of conditions is still perfectly reasonable when the choices are few and unlikely to change. It becomes the problem when the game grows to many weapons, each with its own damage, effects and mechanics, and every one of them has to be edited into the same method.

## Inheritance is not the villain

Look again at the design: `SwordAttack implements AttackStrategy` is inheritance too. So the slogan that inheritance is bad is a generic line, and it needs defending rather than repeating.

Java has two kinds of inheritance:

| Kind | Keyword | What the child receives |
|---|---|---|
| inheriting from a class, concrete or abstract | `extends` | the parent's fields and the bodies of its methods |
| implementing an interface | `implements` | a list of methods it promises to write |

Implementing is the safer kind. An interface's ordinary methods are only declared, so the implementing class brings all of its own code, and there is no inherited behaviour for it to fight with, which is exactly what went wrong with `fly`. (Since Java 8 an interface can also define a method body of its own, marked `default`, which every implementing class receives:

```java
// DefaultMethod.java
interface Greeter {
    void greet();

    default void wave() {
        System.out.println("waving from the interface itself");
    }
}

public class DefaultMethod implements Greeter {

    @Override
    public void greet() {
        System.out.println("hello");
    }

    public static void main(String[] args) {
        DefaultMethod d = new DefaultMethod();
        d.greet();
        d.wave();
    }
}
```

```text
hello
waving from the interface itself
```

so an interface with default methods hands down behaviour much as a class does. The strategy interfaces here have none.)

The real lesson is knowing where inheritance belongs. A player and the way it attacks should be separate, so attacking became a family of its own instead of an is-a. A player and its type should be separate, so the type became a family. A player and the way it flies should be separate, so flying became a family. Inheritance stays, inside each family, where it expresses a true is-a: a sword attack is an attack strategy.

```mermaid
flowchart TB
    Q{"is it part of what<br/>the object is?"} -->|"yes: never changes,<br/>or changes from within"| F["keep it in the class<br/>name, health, move"]
    Q -->|"no: it is something<br/>the object uses"| S["give it its own family<br/>and a has-a link<br/>attack, type, flying"]
    S --> I["inheritance inside the family:<br/>SwordAttack implements AttackStrategy"]
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    class Q step
    class F mech
    class S,I good
```

## The definition and the standard diagram

With the whole design in view, here is the standard definition of the pattern:

> The Strategy Pattern defines a family of algorithms, encapsulates each one, and makes them interchangeable. It allows the algorithm to vary independently from the clients that use it.

Every phrase has already appeared. A **family of algorithms**: the attack family, the type family, the flying family. **Encapsulates each one**: each algorithm sits in its own class, apart from the others. **Interchangeable**: any player can be given any member of a family, and given another later. **Vary independently from the clients that use it**: the **client**, here `Player`, is the class that uses the algorithms, and new attacks can be written without it changing. The algorithms are the strategies.

| Role | What it does | In the game |
|---|---|---|
| **Strategy** | the interface every algorithm in a family implements | `AttackStrategy` |
| **Concrete strategy** | one algorithm in the family | `SwordAttack`, `BowAttack`, `FireAttack` |
| **Client**, also called the **context** | holds a strategy and delegates the work to it | `Player` |

Stripped of the game, the standard class diagram looks like this. The strategy is usually an interface, though an abstract class works too, and there can be as many concrete strategies as needed. Each one implements `method()`. The client holds a strategy in a field `s`, and its own method calls `s.method()`; which code runs depends on which strategy was passed to the client.

```mermaid
classDiagram
    direction LR
    class Client:::mech {
        -s: Strategy
        +method() void
    }
    class Strategy:::step {
        <<interface>>
        +method() void
    }
    class ConcreteStrategyA:::good {
        +method() void
    }
    class ConcreteStrategyB:::good {
        +method() void
    }
    Client --> Strategy : has a
    Strategy <|.. ConcreteStrategyA : implements
    Strategy <|.. ConcreteStrategyB : implements
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
```

## The complete game

Here is the whole game in code, with the three families in packages of their own under `game.strategy`.

The attack family:

```java
// src/game/strategy/attack/AttackStrategy.java
package game.strategy.attack;

public interface AttackStrategy {
    void attack();
}
```

```java
// src/game/strategy/attack/SwordAttack.java
package game.strategy.attack;

public class SwordAttack implements AttackStrategy {

    @Override
    public void attack() {
        System.out.println("Swings a sword!");
    }
}
```

```java
// src/game/strategy/attack/BowAttack.java
package game.strategy.attack;

public class BowAttack implements AttackStrategy {

    @Override
    public void attack() {
        System.out.println("Shoots an arrow!");
    }
}
```

```java
// src/game/strategy/attack/MagicAttack.java
package game.strategy.attack;

public class MagicAttack implements AttackStrategy {

    @Override
    public void attack() {
        System.out.println("Casts a fireball!");
    }
}
```

```java
// src/game/strategy/attack/FireAttack.java
package game.strategy.attack;

public class FireAttack implements AttackStrategy {

    @Override
    public void attack() {
        System.out.println("Breathes fire!");
    }
}
```

```java
// src/game/strategy/attack/SpearAttack.java
package game.strategy.attack;

public class SpearAttack implements AttackStrategy {

    @Override
    public void attack() {
        System.out.println("Throws a spear!");
    }
}
```

The flying family. `FlyNoWay` reports that the player cannot fly instead of throwing:

```java
// src/game/strategy/fly/FlyStrategy.java
package game.strategy.fly;

public interface FlyStrategy {
    void fly();
}
```

```java
// src/game/strategy/fly/FlyWithWings.java
package game.strategy.fly;

public class FlyWithWings implements FlyStrategy {

    @Override
    public void fly() {
        System.out.println("Flies using wings!");
    }
}
```

```java
// src/game/strategy/fly/FlyWithJet.java
package game.strategy.fly;

public class FlyWithJet implements FlyStrategy {

    @Override
    public void fly() {
        System.out.println("Flies using a jetpack!");
    }
}
```

```java
// src/game/strategy/fly/FlyNoWay.java
package game.strategy.fly;

public class FlyNoWay implements FlyStrategy {

    @Override
    public void fly() {
        System.out.println("Cannot fly!");
    }
}
```

The type family. Each type returns its name and has a special move:

```java
// src/game/strategy/type/CharacterTypeStrategy.java
package game.strategy.type;

public interface CharacterTypeStrategy {

    String getTypeName();

    void specialMove();
}
```

```java
// src/game/strategy/type/WarriorType.java
package game.strategy.type;

public class WarriorType implements CharacterTypeStrategy {

    @Override
    public String getTypeName() {
        return "Warrior";
    }

    @Override
    public void specialMove() {
        System.out.println("Uses a powerful battle roar!");
    }
}
```

```java
// src/game/strategy/type/AssassinType.java
package game.strategy.type;

public class AssassinType implements CharacterTypeStrategy {

    @Override
    public String getTypeName() {
        return "Assassin";
    }

    @Override
    public void specialMove() {
        System.out.println("Performs a stealth strike!");
    }
}
```

```java
// src/game/strategy/type/KnightType.java
package game.strategy.type;

public class KnightType implements CharacterTypeStrategy {

    @Override
    public String getTypeName() {
        return "Knight";
    }

    @Override
    public void specialMove() {
        System.out.println("Performs a shield bash!");
    }
}
```

The player. To keep the code short, its only own state here is the name; health, level and `move` would sit in it exactly as the table at the start of this note said, as ordinary fields and an ordinary method, since none of them varies by strategy. Everything that varies arrives from outside, through the constructor or through the three setters. `attack` prints who is attacking and delegates to the attack strategy, `fly` prints who is trying to fly and delegates to the fly strategy, and `showStatus` prints the name with the type strategy's name. `specialMove` is declared in the type family, but this `Player` never calls it; delegating to it would be one more method of the same shape as `fly`.

```java
// src/game/strategy/Player.java
package game.strategy;

import game.strategy.attack.AttackStrategy;
import game.strategy.fly.FlyStrategy;
import game.strategy.type.CharacterTypeStrategy;

public class Player {

    private final String name;

    private AttackStrategy attackStrategy;
    private FlyStrategy flyStrategy;
    private CharacterTypeStrategy typeStrategy;

    public Player(String name, AttackStrategy attackStrategy,
                  FlyStrategy flyStrategy, CharacterTypeStrategy typeStrategy) {

        this.name = name;
        this.attackStrategy = attackStrategy;
        this.flyStrategy = flyStrategy;
        this.typeStrategy = typeStrategy;
    }

    public void setAttackStrategy(AttackStrategy attackStrategy) {
        this.attackStrategy = attackStrategy;
    }

    public void setFlyStrategy(FlyStrategy flyStrategy) {
        this.flyStrategy = flyStrategy;
    }

    public void setTypeStrategy(CharacterTypeStrategy typeStrategy) {
        this.typeStrategy = typeStrategy;
    }

    public void showStatus() {
        System.out.println("Player: " + name + " | Type: " + typeStrategy.getTypeName());
    }

    public void attack() {
        System.out.print(name + " attacks: ");
        attackStrategy.attack();
    }

    public void fly() {
        System.out.print(name + " attempts to fly: ");
        flyStrategy.fly();
    }

}
```

`Main` creates Alex once and changes him level by level: a warrior with a sword who cannot fly, then a bow and a jetpack, then an assassin with wings, then a knight casting magic who cannot fly again.

```java
// src/game/strategy/Main.java
package game.strategy;

import game.strategy.attack.BowAttack;
import game.strategy.attack.MagicAttack;
import game.strategy.attack.SwordAttack;
import game.strategy.fly.FlyNoWay;
import game.strategy.fly.FlyWithJet;
import game.strategy.fly.FlyWithWings;
import game.strategy.type.AssassinType;
import game.strategy.type.KnightType;
import game.strategy.type.WarriorType;

public class Main {

    public static void main(String[] args) {

        // Alex begins as a Warrior, using a sword, without the ability to fly.
        Player alex = new Player("Alex", new SwordAttack(),
                new FlyNoWay(), new WarriorType());

        System.out.println("--- Level 1: Starting character ---");
        alex.showStatus();
        alex.attack();
        alex.fly();

        // Same player, new weapon and a jetpack.
        System.out.println("\n--- Level 2: Equipment upgrade ---");
        alex.setAttackStrategy(new BowAttack());
        alex.setFlyStrategy(new FlyWithJet());

        alex.showStatus();
        alex.attack();
        alex.fly();

        // Same player, new character mode and wings.
        System.out.println("\n--- Level 3: Change combat type ---");
        alex.setTypeStrategy(new AssassinType());
        alex.setFlyStrategy(new FlyWithWings());

        alex.showStatus();
        alex.attack();
        alex.fly();

        // Demonstrate the last type and attack strategy.
        System.out.println("\n--- Level 4: Knight mode ---");
        alex.setTypeStrategy(new KnightType());
        alex.setAttackStrategy(new MagicAttack());
        alex.setFlyStrategy(new FlyNoWay());

        alex.showStatus();
        alex.attack();
        alex.fly();
    }
}
```

```text
--- Level 1: Starting character ---
Player: Alex | Type: Warrior
Alex attacks: Swings a sword!
Alex attempts to fly: Cannot fly!

--- Level 2: Equipment upgrade ---
Player: Alex | Type: Warrior
Alex attacks: Shoots an arrow!
Alex attempts to fly: Flies using a jetpack!

--- Level 3: Change combat type ---
Player: Alex | Type: Assassin
Alex attacks: Shoots an arrow!
Alex attempts to fly: Flies using wings!

--- Level 4: Knight mode ---
Player: Alex | Type: Knight
Alex attacks: Casts a fireball!
Alex attempts to fly: Cannot fly!
```

One object was created, and its weapon, its flying and even its type changed four times without a single new `Player`.

`FireAttack` and `SpearAttack` were added to the attack family without one line of `Player` changing. Aegon, the dragon from the previous note, breathes fire, flies with wings and is an assassin, then picks up a spear:

```java
// src/game/strategy/DragonMain.java
package game.strategy;

import game.strategy.attack.FireAttack;
import game.strategy.attack.SpearAttack;
import game.strategy.fly.FlyWithWings;
import game.strategy.type.AssassinType;

public class DragonMain {

    public static void main(String[] args) {
        Player aegon = new Player("Aegon", new FireAttack(),
                new FlyWithWings(), new AssassinType());

        aegon.showStatus();
        aegon.attack();
        aegon.fly();

        aegon.setAttackStrategy(new SpearAttack());
        aegon.attack();
    }
}
```

```text
Player: Aegon | Type: Assassin
Aegon attacks: Breathes fire!
Aegon attempts to fly: Flies using wings!
Aegon attacks: Throws a spear!
```

The dragon that needed `DragonPlayer`, `FlyablePlayer` and a three-level hierarchy is now an ordinary `Player` with three strategies.

## Where else the pattern fits

Strategy fits wherever one job can be done by several algorithms and the code using it should be able to pick any of them, even at runtime. Make each algorithm a strategy, give the client the interface, and any strategy can be passed in.

**Compression.** A file can be compressed several ways, so each way becomes a strategy behind a `CompressionStrategy` interface, and the service that compresses files holds one:

```java
// src/compression/CompressionStrategy.java
package compression;

public interface CompressionStrategy {
    void compress(String fileName);
}
```

```java
// src/compression/ZipCompression.java
package compression;

public class ZipCompression implements CompressionStrategy {

    @Override
    public void compress(String fileName) {
        System.out.println("Compressing " + fileName + " into a ZIP archive");
    }
}
```

```java
// src/compression/GzipCompression.java
package compression;

public class GzipCompression implements CompressionStrategy {

    @Override
    public void compress(String fileName) {
        System.out.println("Compressing " + fileName + " with GZIP");
    }
}
```

```java
// src/compression/FileService.java
package compression;

public class FileService {

    private CompressionStrategy compressionStrategy;

    public FileService(CompressionStrategy compressionStrategy) {
        this.compressionStrategy = compressionStrategy;
    }

    public void setCompressionStrategy(CompressionStrategy compressionStrategy) {
        this.compressionStrategy = compressionStrategy;
    }

    public void archive(String fileName) {
        compressionStrategy.compress(fileName);
    }
}
```

```java
// src/compression/Main.java
package compression;

public class Main {

    public static void main(String[] args) {
        FileService service = new FileService(new ZipCompression());
        service.archive("report.pdf");

        service.setCompressionStrategy(new GzipCompression());
        service.archive("report.pdf");
    }
}
```

```text
Compressing report.pdf into a ZIP archive
Compressing report.pdf with GZIP
```

The two `compress` methods only print; real ones would hold the ZIP and GZIP algorithms. `FileService` is the client and never changes when a third format is added.

**Notifications.** A `NotificationService` interface with one method, `send`, which sends a message. Each way of sending is a strategy that overrides `send` its own way: `EmailNotification` sends an email, `SmsNotification` an SMS, `PopupNotification` a pop-up, `WhatsAppNotification` a WhatsApp message.

**Route planning.** A navigation app computes a route differently for driving, walking and cycling: `RouteStrategy` with `DrivingRoute`, `WalkingRoute` and `CyclingRoute`. The navigation service asks for a route through the interface, and the chosen strategy decides how it is calculated.

```mermaid
flowchart LR
    G["Player"] -->|has an| AS["AttackStrategy"]
    F["FileService"] -->|has a| CS["CompressionStrategy"]
    O["an order service"] -->|has a| NS["NotificationService"]
    N["a navigation service"] -->|has a| RS["RouteStrategy"]
    AS --> A1["SwordAttack, BowAttack..."]
    CS --> C1["ZipCompression, GzipCompression"]
    NS --> N1["Email, SMS, pop-up, WhatsApp"]
    RS --> R1["DrivingRoute, WalkingRoute, CyclingRoute"]
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    class G,F,O,N mech
    class AS,CS,NS,RS step
    class A1,C1,N1,R1 good
```

| Strategy is a good fit when | It may be unnecessary when |
|---|---|
| several algorithms perform the same overall operation | there is only one simple algorithm |
| the algorithm may need to change at runtime or through configuration | the set of choices is very small and stable |
| several objects need to reuse the same implementation | |
| a class has a growing chain of conditions choosing between behaviours | |
| new variants should be added without editing the client class each time | |

The pattern is worth it when the variation is real, not simply because a pattern is available.

## Problems to practise on

Each of these is solved with Strategy, and part of each problem is deciding what the strategies are, so none of them names its strategies. For each one, first sketch a small UML class diagram, then implement it in Java. A few terms they use: CSV (comma-separated values) is a text format with one record per line and fields separated by commas; JSON is a text format of nested name-value objects; a CRM (customer relationship management) application keeps a company's records about its customers; round-robin means handing out work in turn, in a fixed rotation; and a multi-tenant platform serves several separate companies, the tenants, from one system.

**1. Delivery fees** (easy: one interchangeable behaviour). A shopping app works out the delivery charge for an order. Standard delivery costs ₹40, and is free when the order total is ₹2,000 or more. Express costs ₹100 whatever the total. Store pickup costs nothing. A customer can change the delivery option while reviewing the order, and changing it must not recreate the order or lose its items. Implement the three options, switch the same order between them at runtime, and make it possible to add Weekend Delivery later without changing the order's calculation logic. Test: an order worth ₹1,500 costs ₹40, ₹100 and ₹0 under the three options, and an order worth ₹2,500 costs ₹0 with Standard. Think about which part of an order is stable and which should be replaceable.

**2. Report formatting** (easy: delegation instead of conditions). A dashboard shows a weekly report with an employee's name, completed tasks and pending tasks, displayed three ways. Compact: `Asha: 8 done, 2 pending`. Detailed: `Employee: Asha | Completed: 8 | Pending: 2`. Privacy mode: `Employee: [hidden] | Completed: 8 | Pending: 2`. The user can switch the display without rebuilding the report data, and more modes will come. Implement the three, switch at runtime on the same data, and show how a Manager Summary mode could be added without editing the formatting component. Test: from `Asha, 8, 2`, produce the three exact strings. Think about whether the data model should know every way it can be displayed.

**3. Course evaluation** (medium: two independent areas of change). A learning platform scores students. Quiz-based course: correct answers × 10, capped at 100. Attendance-based: the attendance percentage. Project-based: 60% of project quality plus 40% of on-time delivery, both from 0 to 100. A score of 60 or more is a pass. The result is shown to two audiences: a student view with the final score and pass or fail, and a mentor view that adds the inputs used. An administrator can change a course's evaluation rule and its presentation independently. Decide what belongs to the course, the evaluation and the presentation; implement all three rules and both views; change one without the other; and avoid a course class for every combination. Test: with 7 correct quiz answers, 82% attendance, project quality 80 and on-time delivery 90, show the score under each rule, then show one result in both views. Think about why one strategy interface may not be enough, and what happens as both rules and views grow.

**4. Customer data export** (medium: avoiding combinations of subclasses). A CRM application exports customers, each with a name, an email address and a city. Output formats: plain text, one readable line per customer; CSV, a header and comma-separated rows; JSON, an array of customer objects. Privacy rules: full data unchanged; masked, with the email replaced by `[masked]`; anonymous, with the name replaced by `Anonymous` and the email by `[hidden]`. Any format can be combined with any privacy rule, and the original customer objects must stay unchanged. Support all nine combinations without nine exporter subclasses, change format and privacy independently at runtime, keep the export coordinator free of format and privacy conditions, and explain how an XML format or a city-only privacy rule would be added without modifying the existing export logic. Test: with `Asha, asha@example.com, Delhi`, generate at least CSV with full data, JSON masked and plain text anonymous, and check the original record is unchanged; the CSV and JSON must be valid for this input, with no third-party library. Think about how `CsvMaskedExporter`, `JsonMaskedExporter` and similar subclasses would scale.

**5. Multi-tenant support desk** (hard: finding several strategy families in changing business rules). A customer-support platform serves several companies. A ticket has an ID, a company ID, a customer type (`REGULAR` or `PREMIUM`), a category (`BILLING` or `TECHNICAL`), a creation time and a status. Each company configures its own workflow.

- **Assignment**: round-robin among available agents; or the available agent with the fewest open tickets, ties going to the lowest agent ID; or an agent whose skill matches the ticket's category, leaving the ticket unassigned if none is available.
- **Escalation**: any still-open ticket after 30 minutes; or only premium tickets open after 15 minutes; or no automatic escalation.
- **Notification**: email, SMS or in-app, where sending means recording a formatted message in memory.

A company may change only its assignment, only its escalation or only its notification while the application runs, another company may use a completely different combination, and existing tickets keep their IDs, history and status through every change. Identify the stable responsibilities and the behaviours that vary, design the classes without being told the strategy boundaries, keep the rules out of one large support-service method, support two companies with different configurations at once, and handle cleanly a missing agent, an already-closed ticket and a duplicate escalation; a failure to record a notification must not erase the ticket's state. Demonstrate: Company A with round-robin, 30-minute escalation and email; Company B with skill-based assignment, premium-only 15-minute escalation and in-app notifications; switch Company A to least-busy assignment while running and show Company B unaffected; close a ticket and show it is not escalated afterwards; and show that switching any behaviour does not recreate an existing ticket. Use in-memory collections and a supplied current time, with no database, web framework, threads or queues. Think about which behaviours vary independently, where configuration should live, which objects own state and which only carry out a chosen policy, and whether inheritance belongs anywhere here.
