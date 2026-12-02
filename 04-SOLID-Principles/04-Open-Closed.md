The Single Responsibility Principle split a class by the reasons it changes. The second principle, the **Open-Closed Principle** or OCP, deals with the most common reason of all: a new kind of thing arriving that the code has to handle. Its fix will look familiar, because it is the same move that turned the tightly coupled `OrderService` into a loosely coupled one.

## A payment processor built on if-else

An e-commerce application takes payments. At first customers pay in two ways, by UPI (India's instant bank-to-bank payment system) or by credit card, and the natural design is a processor that checks which one it was given:

```java
// src/ocp/badDesign/PaymentProcessor.java
package ocp.badDesign;

public class PaymentProcessor {

    public void processPayment(String paymentType, double amount) {

        if (paymentType.equals("CREDIT_CARD")) {
            System.out.println("Processing credit card payment");

        } else if (paymentType.equals("UPI")) {
            System.out.println("Processing UPI payment");

        } else {
            throw new TransactionNotSupportedException(paymentType);
        }
    }
}
```

```java
// src/ocp/badDesign/TransactionNotSupportedException.java
package ocp.badDesign;

public class TransactionNotSupportedException extends RuntimeException {
    public TransactionNotSupportedException(String paymentType) {
        super("Payment type not supported: " + paymentType);
    }
}
```

The type arrives as a string. If it is `CREDIT_CARD`, the card logic runs; if `UPI`, the UPI logic; anything else throws `TransactionNotSupportedException`, an exception class written for this. It extends `RuntimeException`, which makes it an unchecked exception: Java does not make `processPayment` declare it with `throws`, and does not make callers catch it. For two payment types this works, and nothing looks wrong.

Then the business adds net banking. Then wallets. Each one means opening `processPayment` and adding another `else if`. The design has three problems, and they grow with every addition:

| Problem | What it means here |
|---|---|
| Every new requirement changes existing code | each payment type is another branch inside the same method |
| The processor knows every implementation detail | UPI logic, card logic and every future logic all live in one method, instead of the processor handing each payment to something responsible for it |
| Testing gets harder each time | every new branch means retesting all the old ones, to prove the edit did not change an existing path |

The last one deserves a closer look. The existing branches were written, tested and shipped to production; they work. Every edit to the method risks a bug in the new branch, and also in the old ones sitting beside it.

## The principle

> A class should be open for extension, but closed for modification.

**Open for extension** means the application can keep gaining new behaviour, here new payment types, as many as needed. **Closed for modification** means gaining that behaviour should not require editing the existing, working class.

> [!warning] Closed does not mean the code never changes.
> Existing code still changes for bug fixes, and when the UPI logic itself changes, the UPI code changes. The principle is narrower than that: adding a new kind of payment should not require editing the code that handles the old ones.

## Replacing the conditionals with polymorphism

The if-else chain asks which payment this is so it can pick the right logic. Polymorphism can make that choice instead. Every payment type does the same job, taking a payment, in its own way, so that job becomes an interface:

```java
// src/ocp/goodDesign/PaymentMethod.java
package ocp.goodDesign;

import java.math.BigDecimal;

public interface PaymentMethod {

    void pay(BigDecimal amount);
}
```

Each payment type becomes a class implementing it, carrying the logic that used to sit in one branch:

```java
// src/ocp/goodDesign/UpiPayment.java
package ocp.goodDesign;

import java.math.BigDecimal;

public class UpiPayment implements PaymentMethod {

    @Override
    public void pay(BigDecimal amount) {

        System.out.println("Processing UPI payment: " + amount);
    }
}
```

```java
// src/ocp/goodDesign/CreditCardPayment.java
package ocp.goodDesign;

import java.math.BigDecimal;

public class CreditCardPayment implements PaymentMethod {

    @Override
    public void pay(BigDecimal amount) {

        System.out.println("Processing credit card payment: "
                 + amount);
    }
}
```

And the processor shrinks to a single line. It receives a `PaymentMethod` along with the amount and calls `pay`; which `pay` runs depends on the object it was given:

```java
// src/ocp/goodDesign/PaymentProcessor.java
package ocp.goodDesign;

import java.math.BigDecimal;

public class PaymentProcessor {

    public void processPayment(PaymentMethod paymentMethod,
                               BigDecimal amount) {

        paymentMethod.pay(amount);
    }
}
```

The processor could equally hold the `PaymentMethod` in a field, set through its constructor, as the loosely coupled `OrderService` did. Either way it depends only on the interface.

Now add wallets. That is a new class, and nothing else:

```java
// src/ocp/goodDesign/WalletPayment.java
package ocp.goodDesign;

import java.math.BigDecimal;

public class WalletPayment implements PaymentMethod {

    @Override
    public void pay(BigDecimal amount) {

        System.out.println("Processing wallet payment: " + amount);
    }
}
```

A `Main` runs both designs side by side. Both have a class named `PaymentProcessor`, so the new one is imported under its short name and the old one is written out in full, `ocp.badDesign.PaymentProcessor`:

```java
// src/ocp/Main.java
package ocp;

import ocp.badDesign.TransactionNotSupportedException;
import ocp.goodDesign.CreditCardPayment;
import ocp.goodDesign.PaymentProcessor;
import ocp.goodDesign.UpiPayment;
import ocp.goodDesign.WalletPayment;

import java.math.BigDecimal;

public class Main {
    public static void main(String[] args) {
        System.out.println("Bad design:");
        ocp.badDesign.PaymentProcessor oldProcessor = new ocp.badDesign.PaymentProcessor();
        oldProcessor.processPayment("UPI", 1000.00);
        try {
            oldProcessor.processPayment("WALLET", 1000.00);
        } catch (TransactionNotSupportedException e) {
            System.out.println(e.getMessage());
        }

        System.out.println("Good design:");
        PaymentProcessor processor = new PaymentProcessor();
        processor.processPayment(new UpiPayment(), new BigDecimal("1000.00"));
        processor.processPayment(new CreditCardPayment(), new BigDecimal("1000.00"));
        processor.processPayment(new WalletPayment(), new BigDecimal("1000.00"));   // new class, processor unchanged
    }
}
```

```text
Bad design:
Processing UPI payment
Payment type not supported: WALLET
Good design:
Processing UPI payment: 1000.00
Processing credit card payment: 1000.00
Processing wallet payment: 1000.00
```

The old processor rejects a wallet until someone edits it. The new processor accepted `WalletPayment` without a single change to `PaymentProcessor`, because `PaymentProcessor` never names a payment type. Net banking would be one more class, the same way. This is what **replacing conditionals with polymorphism** means: an if-else on a type code becomes one interface and one class per case.

```mermaid
classDiagram
    direction BT
    class PaymentMethod:::mech {
        <<interface>>
        +pay(amount: BigDecimal) void
    }
    class UpiPayment:::good {
        +pay(amount: BigDecimal) void
    }
    class CreditCardPayment:::good {
        +pay(amount: BigDecimal) void
    }
    class WalletPayment:::step {
        +pay(amount: BigDecimal) void
    }
    class PaymentProcessor:::actor {
        +processPayment(paymentMethod: PaymentMethod, amount: BigDecimal) void
    }
    PaymentMethod <|.. UpiPayment : implements
    PaymentMethod <|.. CreditCardPayment : implements
    PaymentMethod <|.. WalletPayment : implements
    PaymentProcessor ..> PaymentMethod : uses
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
```

`WalletPayment`, the class added after the fact, is the amber box and the only new one; nothing else in the diagram changed to admit it.

This is the same design as the loosely coupled `OrderService` from the coupling note, with a `PaymentMethod` interface in place of `NotificationService`. Loosening the coupling between two components is, in effect, applying the Open-Closed Principle: once the processor depends only on an interface, new implementations extend it without modifying it.

## When not to apply it

> [!tip] Do not over-engineer a simple case.
> If the application will only ever accept UPI and card, and there is genuinely no plan for net banking or wallets, an interface plus a class per type is complexity bought for nothing; an if-else is fine. Reach for this design when new cases keep arriving, or clearly will. Moving to it later, when the second or third new type shows up, is a reasonable path.

| The Open-Closed Principle guarantees | It does not guarantee |
|---|---|
| A new payment type is a new class, and `PaymentProcessor` is never edited for it | That nothing else changes: whatever creates the payment objects, here `main`, still has to know about the new class |
| Existing, tested payment classes are untouched when one is added | That the abstraction was the right one: if a new type needs something `pay(amount)` cannot express, the interface itself has to change |

## Going further: SRP and OCP side by side

The two principles are often confused, because both end with more, smaller classes. They answer different questions:

| | Single Responsibility | Open-Closed |
|---|---|---|
| Question it asks | does this class have more than one reason to change? | does adding a new case force edits to existing code? |
| Problem it removes | unrelated jobs living in one class | a growing if-else on a type |
| Typical fix | split the class by responsibility | introduce an interface and one class per case |
| Example here | `InvoiceManager` split into calculator, repository and email sender | `PaymentProcessor` taking any `PaymentMethod` |
