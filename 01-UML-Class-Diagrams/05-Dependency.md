The two notes before this one covered five of the six relationships. Association, aggregation and composition are has-a: one class keeps objects of another in its fields. Generalization and realization are is-a: one class inherits from a class or an interface. The sixth relationship is neither, and it gets its own name: **uses**.

## A class that needs another only for a moment

Take a class called `ReceiptService`. As the name says, its job is dealing with receipts: it creates them. It has a method, `generateReceipt`, which hands back a receipt in string form. To build that string it takes the help of a separate helper class, `ReceiptFormatter` — which you might have written yourself, or which might come from a third-party library.

```java
// src/dependency/ReceiptFormatter.java
package dependency;

public class ReceiptFormatter {
    public String format(int orderId, double amount) {
        return String.format("Order #%d | Total: Rs %.2f", orderId, amount);
    }
}
```

```java
// src/dependency/ReceiptService.java
package dependency;

public class ReceiptService {
    public String generateReceipt(int orderId, double amount, ReceiptFormatter formatter) {
        return formatter.format(orderId, amount);
    }
}
```

```java
// src/dependency/Main.java
package dependency;

public class Main {
    public static void main(String[] args) {
        ReceiptService service = new ReceiptService();
        System.out.println(service.generateReceipt(101, 54999.0, new ReceiptFormatter()));
    }
}
```

```text
Order #101 | Total: Rs 54999.00
```

What is the relationship between `ReceiptService` and `ReceiptFormatter`? Go down the list:

- **Is it has-a?** No. `ReceiptService` does not keep a `ReceiptFormatter` anywhere. Compare it with the has-a examples: `Order` needed its items permanently, so it had a proper field, `List<OrderItem> items`. `Room` needed a bed, a chair and a TV permanently, so it had a field for each. `Student` needed its courses, so it had `List<Course> courses`. `ReceiptService` has no field for a formatter at all.
- **Is it is-a?** No. `ReceiptService` neither extends `ReceiptFormatter` nor implements it.

The formatter arrives as a method argument. The service uses it to get its work done and then forgets it: once `generateReceipt` returns, the service holds no reference to the formatter. It took the formatter in from outside, for a short time, as a **dependency**. So `ReceiptService` **uses** `ReceiptFormatter`, and `ReceiptFormatter` is a dependency of `ReceiptService`. That is the whole relationship between them, and nothing more.

## How it is drawn

UML draws a dependency as a **dashed line with an open arrowhead**, pointing from the class that depends (here `ReceiptService`) to the class it depends on (`ReceiptFormatter`). The line can be labelled with what the relationship is: uses. The UML specification itself writes this kind of dependency with the keyword `«use»`.

```mermaid
classDiagram
    direction LR
    class ReceiptService:::mech {
        +generateReceipt(orderId: int, amount: double, formatter: ReceiptFormatter) String
    }
    class ReceiptFormatter:::actor {
        +format(orderId: int, amount: double) String
    }
    ReceiptService ..> ReceiptFormatter : uses
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
```

## Field or argument decides it

The question that separates a dependency from an association is whether the class **keeps** the other object or only **uses** it during an operation. It is about the relationship being modelled, not merely about which Java keyword appears, but the code usually shows it plainly:

| | Association | Dependency |
|---|---|---|
| What it describes | a lasting structural link between objects | reliance on another class to get an operation done |
| Usually appears in code as | a field that stores the other object | a method parameter, or an object used and dropped within a method |
| Example | `Student` keeps a `List<Course>` field | `ReceiptService` takes a `ReceiptFormatter` as an argument |
| UML line | solid line | dashed line with an open arrowhead |

```mermaid
flowchart LR
    Q{"Does the class keep the<br/>other object in a field?"}
    Q -->|"yes"| HAS["Has-a<br/>association, aggregation or composition<br/>solid line"]
    Q -->|"no, it only receives it<br/>for one operation"| USES["Uses<br/>dependency<br/>dashed arrow"]
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    class Q mech
    class HAS good
    class USES step
```

## All six, in three words

With dependency, all six relationships are covered, and they are the same three families the first relationship note sorted them into. They reduce to three phrases:

- **Has-a**: association, aggregation and composition, often all just called composition. One class holds an object of another class inside it.
- **Is-a**: generalization and realization, together just called inheritance. A parent class or interface exists, and the other class either extends it (when the parent is a class) or implements it (when it is an interface).
- **Uses**: dependency. One class uses the other for a while, typically received as a method argument.

```mermaid
flowchart TB
    subgraph HASA["Has-a — holds an object of another class"]
        AS["Association<br/>solid line"]
        AG["Aggregation<br/>hollow diamond"]
        CO["Composition<br/>filled diamond"]
    end
    subgraph ISA["Is-a — inherits"]
        GE["Generalization<br/>solid line, hollow triangle"]
        RE["Realization<br/>dashed line, hollow triangle"]
    end
    subgraph USES["Uses — needs it for one operation"]
        DE["Dependency<br/>dashed line, open arrowhead"]
    end
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    class AS,AG,CO mech
    class GE,RE good
    class DE step
```

Telling these six apart on a real problem is a matter of practice rather than memorising. Class diagrams are drawn for almost every design problem, so draw them often: each time, ask for every link whether one class keeps the other, inherits from it, or only uses it for a moment.

| A dependency arrow guarantees | It does not guarantee |
|---|---|
| A change to `ReceiptFormatter` may affect `ReceiptService`, so the arrow shows where a change ripples | That `ReceiptService` holds a formatter between calls (it does not) |
| The reader sees that one class cannot do its job without the other | Anything about how many formatters exist or who creates them |
