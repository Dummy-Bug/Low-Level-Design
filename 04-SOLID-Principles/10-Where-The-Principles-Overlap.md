With dependency inversion, all five SOLID principles have been covered. Studied one after another, they keep resembling each other: the same move, splitting something big into an interface and several small classes, fixed problems under four different names. This note sorts out how they differ: first what each one is for, then the pairs that are easiest to confuse.

## Five principles, one aim

When the five are read together, many examples collide. A single-responsibility fix can look like an open-closed one; the open-closed note set those two side by side, and the difference is that single responsibility splits a class by its reasons to change, while open-closed stops a new case from forcing edits. Dependency inversion produced the same shape of design as open-closed, an interface with one class per case handed to the class that uses it. Liskov looks like interface segregation. And a design produced while applying interface segregation will often be following open-closed as well.

That is expected, because they are all related. As the coupling note put it, every one of them aims at the same thing: loose coupling between components and high cohesion within each. They are five routes to clean code, so their results overlap. What separates them is mostly their **intent**: the particular problem each one is out to prevent.

| Principle | Its intent | The question it asks | Where this folder showed it |
|---|---|---|---|
| Single Responsibility | a class has one responsibility, one reason to change | does this class do more than one job? | `InvoiceManager` split into a calculator, a repository and an email sender |
| Open-Closed | a class is open for extension but closed for modification | does adding a new case force edits to existing code? | `PaymentProcessor` taking any `PaymentMethod` |
| Liskov Substitution | a child can be passed wherever its parent is expected, and the program still behaves correctly | can this subtype replace its supertype without surprising any client? | `FixedTermDepositAccount` taken out from under `Account` and given only `BankAccount`, with withdrawal moved to `WithdrawableAccount` |
| Interface Segregation | many small interfaces instead of one large one, so no class has to implement methods it cannot use | is a class or a client forced to depend on methods it does not need? | `OfficeMachine` split into `Printable`, `Scannable`, `Faxable` |
| Dependency Inversion | business logic depends on abstractions, not on the classes that carry out the details | does a high-level module name a low-level one directly? | `OrderService` taking an `OrderConfirmationSender` |

Because Liskov is about substitution, it came with its own guidelines for checking a substitution: the contract rules on preconditions, postconditions, invariants and expected failures. Interface segregation has no such checklist; its test is simply whether anyone is implementing or depending on methods they do not need.

```mermaid
flowchart LR
    S["Single Responsibility"] --> AIM["loose coupling<br/>and high cohesion"]
    O["Open-Closed"] --> AIM
    L["Liskov Substitution"] --> AIM
    I["Interface Segregation"] --> AIM
    D["Dependency Inversion"] --> AIM
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    class S,O,L,I,D mech
    class AIM good
```

## Interface segregation versus Liskov

Both principles ended with a large interface broken into smaller ones. The bank accounts split `Account` into `BankAccount` and `WithdrawableAccount`, so that accounts that cannot withdraw are no longer promised to; the office machines split `OfficeMachine` into `Printable`, `Scannable` and `Faxable`, so that no machine carries a contract it does not need. The designs look alike, and the bad versions even fail the same way, with an `UnsupportedOperationException`. The difference is in what each principle is checking:

| | Liskov Substitution | Interface Segregation |
|---|---|---|
| Main concern | whether substitution is correct | how wide a contract is |
| Question to ask | can this implementation safely be used everywhere the contract says it can? | is a class or client required to depend on operations it does not need? |
| What it inspects | the behaviour of each implementation against its parent's promises | the set of methods in each interface |

The clearest way to see that they are different is a case where one is broken and the other is not. Go back to the bad `OfficeMachine` design, where the basic printer throws from `scan` and `fax`. Is Liskov necessarily broken there? Not necessarily. Suppose the client was told from the start: an office machine offers print, scan and fax, but not every machine supports all three, so say which operation you need and you will be handed a machine that supports it. Then a refusal from `scan` is part of the contract. By the fourth of the contract rules, expected failure behaviour, a failure the contract announces is not a violation, so the basic printer substitutes correctly and Liskov holds.

Why is the refusal not a strengthened precondition, the rule the maturity-locked account broke? There, the written contract said a valid amount is always withdrawn, and the account refused one anyway. Here, the announced contract's precondition for `scan` already includes the machine supporting scanning, so a machine without a scanner that refuses asks nothing more of its caller than the contract does.

Interface segregation is broken all the same. The basic printer still has to implement `scan` and `fax`, and the printing client still depends on an interface carrying both. So the office example definitely breaks interface segregation, and only whether it breaks Liskov depends on what clients were promised. Fixing the interface usually fixes both at once, which is why it felt, while fixing it, as if Liskov were being repaired as well. One change can solve several problems, but the problems are still distinct.

Java's own collections are a real instance of this exact case. The documentation of the `Collection` interface says, of its own methods:

> Certain methods are specified to be optional.

An implementation that does not support an optional method is told to throw `UnsupportedOperationException` from it, and `add` is one of them. Its summary line reads:

> Ensures that this collection contains the specified element (optional operation).

A list made with `List.of` cannot be changed after it is created, and it refuses `add` exactly as announced:

```java
// src/overlap/OptionalOperation.java
package overlap;

import java.util.List;

public class OptionalOperation {
    public static void main(String[] args) {
        List<String> invoices = List.of("INVOICE-101");   // an unmodifiable list
        System.out.println(invoices.get(0));
        invoices.add("INVOICE-102");
    }
}
```

```text
INVOICE-101
Exception in thread "main" java.lang.UnsupportedOperationException
	at java.base/java.util.ImmutableCollections.uoe(ImmutableCollections.java:159)
	at java.base/java.util.ImmutableCollections$AbstractImmutableCollection.add(ImmutableCollections.java:164)
	at overlap.OptionalOperation.main(OptionalOperation.java:10)
```

Because the refusal is documented, an unmodifiable list is a legitimate `List` by Liskov's standard. But every class implementing `List` must still provide `add`, and code that only ever reads a list still depends on a type that offers `add`: by interface segregation's standard, that is the fat-interface cost, accepted here by the library's designers.

```mermaid
flowchart TB
    BP["BasicPrinter implements OfficeMachine<br/>and throws from scan and fax"] --> Q{"Was every client told<br/>scan and fax may be refused?"}
    Q -->|"yes"| LOK["Liskov holds:<br/>the refusal is in the contract"]
    Q -->|"no"| LBAD["Liskov broken:<br/>an unexpected exception"]
    BP --> ISP["Interface segregation broken either way:<br/>BasicPrinter must still implement scan and fax"]
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef broken fill:#7a1f1f,stroke:#b03030,stroke-width:1.5px,color:#fff
    class BP actor
    class Q step
    class LOK good
    class LBAD,ISP broken
```

## Dependency inversion versus open-closed

The same question, why a separate principle for a move already seen, comes up between dependency inversion and open-closed. Open-closed already introduced an interface and one class per case, and the inverted `OrderService` looks just like the open-closed `PaymentProcessor`. Why a separate principle? The usual answer is a short saying:

> If the Open-Closed Principle is the goal, the Dependency Inversion Principle is the process for achieving that goal.

Open-closed is the end state: the code can take in new behaviour without being modified. It is broken at a specific moment. In the bad `OrderService`, open-closed is not yet broken while email is the only channel; it breaks when the move from email to SMS forces an edit to the code of `OrderService`. Dependency inversion is the step that keeps that moment from ever arriving: when a high-level class names a hard-coded low-level one, put a common interface in front of all the implementations, make the high-level class depend on that interface, and inject the implementation from outside.

With that done, a new channel really is an extension and nothing more. A WhatsApp confirmation is one new class:

```java
// src/dip/goodDesign/WhatsAppConfirmationSender.java
package dip.goodDesign;

public class WhatsAppConfirmationSender implements OrderConfirmationSender {

    @Override
    public void sendConfirmation(Order order) {

        System.out.println("Sending WhatsApp message to: "
                + order.getCustomerPhone());

        System.out.println("Your order " + order.getOrderId() + " is placed");
    }
}
```

```java
// src/dip/goodDesign/WhatsAppMain.java
package dip.goodDesign;

public class WhatsAppMain {

    public static void main(String[] args) {

        Order order = new Order("ORD-101", "customer@example.com", "9876543210");

        OrderService orderService = new OrderService(new WhatsAppConfirmationSender());
        orderService.placeOrder(order);
    }
}
```

```text
Order placed: ORD-101
Sending WhatsApp message to: 9876543210
Your order ORD-101 is placed
```

`OrderService` gained a third way of confirming orders without a single edit, which is open-closed achieved by way of dependency inversion. The link is strong but not automatic. Dependency inversion makes this kind of extension easy by separating the stable business workflow from the replaceable technical details; it does not by itself guarantee that every future change will be an extension rather than an edit.

```mermaid
flowchart LR
    DIP["Dependency inversion: the process<br/>an interface in front of the senders,<br/>the sender injected from outside"] -->|"achieves"| OCP["Open-closed: the goal<br/>a WhatsApp sender added,<br/>OrderService not edited"]
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    class DIP mech
    class OCP good
```

## Interface segregation and open-closed

The office machines show the last overlap from the opening. In the split design, stapling arrives as a new `Stapleable` interface, implemented only by machines that can staple, and no existing class is edited. That is open-closed achieved through interface segregation. The intents still differ: interface segregation asks whether a contract is wider than its users need, open-closed asks whether a new case forces edits to working code, and here one design answered both.

## Dependency inversion versus loose coupling

The fixed `OrderService` is also the loosely coupled `OrderService` of the coupling note, so it is fair to ask what the principle adds to that idea:

| | Loose coupling | Dependency inversion |
|---|---|---|
| What it is | a property of a design | a rule about the direction of dependencies |
| The question it asks | how much does a change in one component force changes in another? | does business logic name a low-level class directly, and who owns the interface between them? |
| Example in this folder | `OrderService` taking any `NotificationService` | the same move, with the interface named for the business need, `OrderConfirmationSender` |

Loose coupling is the result to look for. Dependency inversion says how to get it between business logic and its technical details: the business side defines the interface it needs, and the low-level classes depend on that interface instead of the business class depending on them.

## Interface segregation and dependency inversion side by side

The last two principles also work as a pair, one shaping contracts and the other deciding who depends on them:

| | Interface Segregation | Dependency Inversion |
|---|---|---|
| Main concern | interfaces that are too broad | business classes tied to concrete implementations |
| The design question | which methods should a client depend on? | which type should a module depend on? |
| Problem example | a basic printer forced to implement scan and fax | `OrderService` creating its own `EmailService` |
| Main fix | split a broad interface into focused capability contracts | introduce an abstraction, and make both the business code and the implementations depend on it |
| Result | less unnecessary coupling through interfaces | replaceable details, and classes that can be tested on their own |

> [!tip] One line to keep.
> Interface segregation helps design the right contracts. Dependency inversion makes modules depend on those contracts instead of on concrete implementations.

Once these five are settled in mind, much of what comes after them in design becomes simpler. **Design patterns**, the named, reusable solutions to design problems that come up again and again, are to a large extent ways of fulfilling these same principles.
