The previous note ended on a claim: all five SOLID principles aim at loose coupling and high cohesion. Those two terms come up constantly in design discussions, and every principle in this folder is easier to follow once they are clear.

## Coupling: how much two components depend on each other

A **component** is any single, individual unit of an application: a class, a service, a module. An `OrderService` is one component, a `NotificationService` another. **Coupling** describes how strongly two components are related, meaning how much each depends on the other. The stronger the dependency, the higher the coupling.

- **Tightly coupled** components depend on each other heavily: changing one forces changes in the other.
- **Loosely coupled** components depend on each other lightly: one can change without the other noticing.

The difference is clearest in code.

### Tight coupling

Take a smaller `OrderService` than the previous note's six-step one. This one places orders, and after placing one it tells the user by email. The email part lives in its own class:

```java
// src/coupling/tight/EmailService.java
package coupling.tight;

public class EmailService {
    public void sendEmail(String message) {
        System.out.println("Email: " + message);
    }
}
```

`OrderService` needs an `EmailService` object to call, so it creates one itself, in a field:

```java
// src/coupling/tight/OrderService.java
package coupling.tight;

public class OrderService {
    private final EmailService es = new EmailService();   // OrderService builds its own EmailService

    public void placeOrder() {
        System.out.println("Order placed");
        es.sendEmail("Your order is placed");
    }
}
```

```java
// src/coupling/tight/Main.java
package coupling.tight;

public class Main {
    public static void main(String[] args) {
        new OrderService().placeOrder();
    }
}
```

```text
Order placed
Email: Your order is placed
```

It works. As a class diagram, `OrderService` has an `EmailService`: a has-a link, because one holds the other in a field.

Now the business decides that order notifications should go by SMS instead of email, or by WhatsApp. How much code changes?

1. A new class, `SmsService`, with a `sendSms` method. That much is unavoidable.
2. **And `OrderService` must change too**: the field `new EmailService()` becomes `new SmsService()`, and the call `es.sendEmail(...)` becomes the new method's call.

The second change is the problem. `OrderService` is business logic: it describes how this application places an order. The way users are notified is a separate concern, a piece of utility logic like storing data in a database. Yet changing the notification channel forced an edit to the order logic. Two places change for one decision, and that is **tight coupling**.

### Loose coupling

The fix is to make `OrderService` depend on what all notifiers have in common rather than on one particular notifier. Email, SMS and WhatsApp all do the same job, getting a message to a user, so that job becomes an interface, a contract any notifier can implement:

```java
// src/coupling/loose/NotificationService.java
package coupling.loose;

public interface NotificationService {
    void send(String message);
}
```

```java
// src/coupling/loose/EmailService.java
package coupling.loose;

public class EmailService implements NotificationService {
    @Override
    public void send(String message) {
        System.out.println("Email: " + message);
    }
}
```

```java
// src/coupling/loose/SmsService.java
package coupling.loose;

public class SmsService implements NotificationService {
    @Override
    public void send(String message) {
        System.out.println("SMS: " + message);
    }
}
```

An interface cannot be instantiated with `new`, so `OrderService` can no longer create its own notifier. Instead it receives one through its constructor, from whoever creates the `OrderService`:

```java
// src/coupling/loose/OrderService.java
package coupling.loose;

public class OrderService {
    private final NotificationService ns;

    public OrderService(NotificationService ns) {   // whichever implementation is passed in
        this.ns = ns;
    }

    public void placeOrder() {
        System.out.println("Order placed");
        ns.send("Your order is placed");
    }
}
```

```java
// src/coupling/loose/Main.java
package coupling.loose;

public class Main {
    public static void main(String[] args) {
        new OrderService(new EmailService()).placeOrder();
        new OrderService(new SmsService()).placeOrder();   // OrderService itself did not change
    }
}
```

```text
Order placed
Email: Your order is placed
Order placed
SMS: Your order is placed
```

The same `OrderService`, unchanged, sent an email the first time and an SMS the second. Which `send` runs is decided at run time by the object passed into the constructor: that is dynamic polymorphism. A WhatsApp notifier tomorrow is one new class implementing `NotificationService`, and `OrderService` never has to be opened. The order logic is now independent of the communication logic, and that is **loose coupling**.

```mermaid
classDiagram
    direction BT
    class NotificationService:::mech {
        <<interface>>
        +send(message: String) void
    }
    class EmailService:::good {
        +send(message: String) void
    }
    class SmsService:::good {
        +send(message: String) void
    }
    class OrderService:::actor {
        -ns: NotificationService
        +placeOrder() void
    }
    NotificationService <|.. EmailService : implements
    NotificationService <|.. SmsService : implements
    OrderService --> NotificationService : has
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
```

`OrderService` has a `NotificationService` (an association, drawn with the arrow), and each concrete notifier (a **concrete** class is one that can be instantiated with `new`, unlike an interface) implements the interface (a realization, the dashed line with a hollow triangle).

| | Tight coupling | Loose coupling |
|---|---|---|
| `OrderService` holds | an `EmailService` it created itself | any `NotificationService`, passed in |
| Switching email to SMS changes | the new class and `OrderService` | only the new class |
| Order logic depends on | how notifications are sent | only that they can be sent |

## Cohesion: how related one component's responsibilities are

Coupling is about the relationship **between** components. **Cohesion** is about what happens **inside** one: how closely related all the responsibilities of a single component are to each other.

Here is a class whose methods have little to do with one another:

```java
// src/cohesion/UtilityManager.java
package cohesion;

// Low cohesion: four jobs with nothing in common
public class UtilityManager {
    public void calculateSalary() {
        System.out.println("Calculating salary");
    }

    public void sendEmail() {
        System.out.println("Sending email");
    }

    public void saveToDb() {
        System.out.println("Saving to the database");
    }

    public void generateReport() {
        System.out.println("Generating report");
    }
}
```

It calculates salaries, sends emails, saves to the database, and generates reports. Ask what this class is responsible for, and there is no single answer: it is a payroll class, a notification class, a persistence class and a reporting class at once. Its responsibilities are barely related, so its cohesion is **low**.

Compare a class where every method serves one purpose:

```java
// src/cohesion/SalaryCalculator.java
package cohesion;

// High cohesion: every method serves the one job of working out a salary
public class SalaryCalculator {
    public double calculateBaseSalary(double monthly) {
        return monthly * 12;
    }

    public double calculateBonus(double baseSalary) {
        return baseSalary * 0.10;
    }

    public double calculateTotalSalary(double monthly) {
        double base = calculateBaseSalary(monthly);
        return base + calculateBonus(base);
    }
}
```

```java
// src/cohesion/Main.java
package cohesion;

public class Main {
    public static void main(String[] args) {
        System.out.println("Total salary: " + new SalaryCalculator().calculateTotalSalary(50000));
    }
}
```

```text
Total salary: 660000.0
```

Base salary, bonus and total salary are all parts of one job, working out what someone is paid, and `calculateTotalSalary` uses the other two. This class's cohesion is **high**.

```mermaid
flowchart LR
    subgraph LOW["Low cohesion: UtilityManager"]
        L1["calculateSalary"]
        L2["sendEmail"]
        L3["saveToDb"]
        L4["generateReport"]
    end
    subgraph HIGH["High cohesion: SalaryCalculator"]
        H3["calculateTotalSalary"] -->|"uses"| H1["calculateBaseSalary"]
        H3 -->|"uses"| H2["calculateBonus"]
    end
    classDef broken fill:#7a1f1f,stroke:#b03030,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    class L1,L2,L3,L4 broken
    class H1,H2,H3 good
```

## The goal: loose coupling, high cohesion

Every SOLID principle serves one aim: a design with **low coupling between components and high cohesion within each one**.

- **Loose coupling** keeps the business logic independent of the utility logic around it, so that changing how notifications are sent or where data is stored does not force the business logic to change.
- **High cohesion** keeps each class focused, with all its responsibilities related, instead of one class doing several unrelated jobs.

A design that achieves both is clean, and each of the five principles is one concrete way of getting there.

| Loose coupling and high cohesion guarantee | They do not guarantee |
|---|---|
| A change to one concern, such as the notification channel, stays inside the classes for that concern | That the program is fast: that is a separate question |
| Each class can be understood by asking one question: what is it for? | That the design is right for the problem: an interface introduced where only one implementation will ever exist adds a layer for nothing |
