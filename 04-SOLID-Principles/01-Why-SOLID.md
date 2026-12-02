Object-oriented programming rests on four pillars. **Encapsulation** keeps an object's data and the methods that work on it together, and private. **Abstraction** shows what an object does while hiding how. **Inheritance** lets one class reuse and extend another. **Polymorphism** lets one method call behave differently depending on the object: statically, through overloaded methods (several methods sharing one name but taking different parameters) chosen at compile time, or dynamically, through overridden methods (a subclass replacing a method it inherited with its own version) chosen at run time. A program can use all four correctly and still be badly designed. This folder is about the five principles, together called SOLID, that close that gap.

## Four pillars, and still not clean

Take an e-commerce application with a class called `OrderService`. As the name says, it handles orders, and it has one method, `placeOrder`, which does everything needed to place one:

```java
// src/why/OrderService.java
package why;

public class OrderService {
    public void placeOrder() {
        // 1. validate the order
        // 2. calculate the total price
        // 3. apply any discount
        // 4. process the payment
        // 5. store the order in the database
        // 6. send the user a confirmation notification
    }
}
```

Does this follow the pillars? It does. The data and methods are encapsulated in one class, and objects of it are created and used. It is an abstraction: a caller just calls `placeOrder` on an `OrderService` object without knowing any of the six steps inside. There is no inheritance because there is only one class, but more classes could add it, and polymorphism could be added by overloading `placeOrder` or overriding it in a subclass.

And yet the method tries to handle six different jobs at once, and that has costs a reader can count:

- **Every change lands in one method.** A change to the discount rules, the payment provider, the database or the notification channel all mean editing `placeOrder`.
- **The steps are tightly bound together.** Payment depends on the three steps before it. A bug in the discount step breaks the whole of `placeOrder`, not just discounts.
- **A side job can wreck the main one.** If sending the notification throws an error, the whole order fails, so a customer loses an order only because a confirmation message could not go out. Ideally only the notification should fail.

> [!failure] One method doing six jobs fails as one.
> When every step lives inside `placeOrder`, the method can only succeed or fail as a whole. A notification error and a payment error look the same to the caller: the order did not go through.

> [!important] Satisfying the four pillars does not make code clean.
> `OrderService` uses every pillar it can and is still hard to change safely.

## Tools without instructions

The reason is that each pillar gives you a tool without saying how to use it well:

| Pillar | What it says | What it leaves unanswered |
|---|---|---|
| Encapsulation | keep related data and behaviour together | which responsibilities count as related: should validating, pricing and notifying sit in one class? |
| Abstraction | show what an object does and hide how | which details belong behind the abstraction, and what the caller should be allowed to depend on |
| Inheritance | a child class can inherit from a parent | which inheritance relationships are logically correct |
| Polymorphism | one abstraction can have many implementations | when a new abstraction should be introduced |

**The pillars are the tools; SOLID is how to use the tools.** The SOLID principles answer exactly those open questions, and the notes in this folder take them one at a time.

```mermaid
flowchart LR
    subgraph OOP["The four pillars: the tools"]
        E["Encapsulation"]
        A["Abstraction"]
        I["Inheritance"]
        P["Polymorphism"]
    end
    subgraph SOLID["SOLID: how to use them"]
        S["Five principles"]
    end
    OOP -->|"guided by"| SOLID
    SOLID -->|"leads to"| GOOD["Code that is easy<br/>to change"]
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    class E,A,I,P actor
    class S mech
    class GOOD good
```

## What makes software good or bad

Before the principles, a definition. When is a piece of software well designed?

Imagine an application you built six months ago with five features: notifications, ordering, payments and so on. It has run stably since, and you have forgotten most of the code. Now a sixth feature arrives. If adding it means changing code in many places throughout that old, tightly bound code, the design was not good. If the new feature slots in with little effort and few changes to existing code, it was.

So in design terms, **good software is software whose architecture takes in new features easily**: the developer works less, and changes less of the existing code, to add something new.

> [!warning] This is not the same good as fast.
> How fast a program runs and how little memory it uses is the concern of data structures and algorithms, and there good and bad mean something else entirely. A tightly coupled, badly designed program can be highly optimised, and a cleanly designed one can be slower. Design quality, as these notes use it, is about how easily the code can change, not how quickly it runs.

## The five principles

SOLID is an acronym, one letter per principle:

| Letter | Principle | Abbreviation |
|---|---|---|
| S | Single Responsibility Principle | SRP |
| O | Open-Closed Principle | OCP |
| L | Liskov Substitution Principle, named after the computer scientist Barbara Liskov | LSP |
| I | Interface Segregation Principle | ISP |
| D | Dependency Inversion Principle | DIP |

The names sound complicated on first reading, and each turns out to be simple once seen on an example. All five aim at the same two properties of a design, loose coupling and high cohesion, which the next note defines. Then the principles follow in order, starting with single responsibility.
