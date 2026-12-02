Interface segregation settled what belongs inside an interface. The fifth and last principle, the **Dependency Inversion Principle** or DIP, settles a different question: which classes should depend on which. Its example will look familiar, because the coupling note already fixed an `OrderService` that built its own `EmailService`. That fix was this principle at work. This note gives it its name, the vocabulary behind it, and the second benefit it brings, testing.

## An order service that sends an email

Take an e-commerce application, and implement just one piece of it: placing an order. Placing an order can involve many things, such as validating the order, saving it and taking the payment; assume for now that all of that happens in one place. The one extra requirement is this: as soon as an order is placed, the customer gets a confirmation email, a single line saying the order has been placed.

Sending email is usually given its own class. `EmailService` has one method, `sendEmail`, which needs to know where to send and what to send: the customer's email address and the message. Unlike the coupling note's version, which took only a message, this one takes the address too.

```java
// src/dip/badDesign/email/EmailService.java
package dip.badDesign.email;

public class EmailService {

    public void sendEmail(String email, String message) {

        System.out.println("Sending email to: " + email);

        System.out.println(message);
    }
}
```

Placing the order is a second class, `OrderService`, with one method, `placeOrder`. It first does whatever placing an order involves, then tells the email service to send the confirmation. So `OrderService` **has an** `EmailService`, kept in a field and created right there with `new`:

```java
// src/dip/badDesign/email/OrderService.java
package dip.badDesign.email;

public class OrderService {

    private EmailService emailService = new EmailService();

    public void placeOrder() {

        System.out.println("Order placed");

        emailService.sendEmail("customer@example.com",
                "Your order is placed");
    }
}
```

```java
// src/dip/badDesign/email/Main.java
package dip.badDesign.email;

public class Main {

    public static void main(String[] args) {

        OrderService orderService = new OrderService();

        orderService.placeOrder();
    }
}
```

```text
Order placed
Sending email to: customer@example.com
Your order is placed
```

The customer's address is written straight into the code here only to keep the example short; in a real application it would come from the order. The design works, and on its own there is nothing wrong with it: `OrderService` places orders, and `EmailService` sends emails.

## Dependency, in the coding sense

The word this principle is built on is **dependency**, and it is worth being precise about it, because a class diagram uses the same word more narrowly. In a class diagram, a dependency is the weakest link, the **uses** relationship: a class that needs another only for a moment, receiving it as a method argument and forgetting it afterwards. A class kept in a field is a has-a link instead, and class diagrams grade has-a by how tightly the two are tied: association when one simply holds a reference to the other, aggregation when it holds parts that can exist on their own, composition when the parts cannot exist without the whole. Which of those fits `OrderService` and `EmailService` is a question for the diagram.

Once the design is being discussed as code, those distinctions blur. In code, `EmailService` either sits in a field or arrives as an argument; there are only those two possibilities. So in the coding sense the word is broader:

> [!info] Dependency
> Any class that another class needs in order to do its whole job. If class A cannot complete its work without an object of class B, B is a dependency of A.

`EmailService` is a dependency of `OrderService`. `placeOrder` cannot do its full job until it has an `EmailService` object, because the last thing it does is call `sendEmail`. Until the `emailService` field points at a real object, `placeOrder` cannot finish.

The line `private EmailService emailService = new EmailService();` is where that dependency is **resolved**: the point where `OrderService` gets the object it needs. Here it resolves it by creating the object itself.

```mermaid
flowchart LR
    OS["OrderService<br/>placeOrder() needs an EmailService"] -->|"creates it with new,<br/>then calls sendEmail"| ES["EmailService"]
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    class OS actor
    class ES mech
```

## High-level and low-level modules

The principle is stated in terms of two more words, sometimes shortened to HLM and LLM (where LLM means low-level module, not large language model). A **module** here means any unit of code with one job: a single class, or a group of classes working together.

> [!info] High-level module
> A class, module or component that deals with the business logic: the application's policies, meaning what the application is actually expected to do.

> [!info] Low-level module
> A class, module or component that provides an implementation detail supporting those policies: how one part of the work is actually carried out.

Neither word is about size or importance; they describe what a class is responsible for. Placing an order is business logic. It may mean validating the order, validating the card, working out the total price, taking the payment and confirming to the customer, and `OrderService`, which decides all of that, is a high-level module.

Sending the confirmation is part of that business logic: the business requires it. But `placeOrder` does not know how to send an email itself. It only knows an email must go, and for the sending it depends on another class, `EmailService`. `EmailService` does not fulfil a business rule on its own; it implements one part of one, the how of communicating. That makes it a low-level module.

A real `OrderService` has several such helpers. Taking the payment would be another class, a payment service with a `pay` method; storing the order would be an **order repository**, a class whose job is to save orders to the database and read them back. `OrderService` orchestrates them: it decides when the payment happens and at which stage, when the email goes, and which class to ask for each step. The classes beneath it do the actual work. `placeOrder` may still do some steps itself, such as validating the order, but it delegates most of them.

```java
// src/dip/modules/OrderRepository.java
package dip.modules;

public class OrderRepository {
    public void save() {
        System.out.println("Order saved to the database");
    }
}
```

```java
// src/dip/modules/PaymentService.java
package dip.modules;

public class PaymentService {
    public void pay() {
        System.out.println("Payment taken");
    }
}
```

```java
// src/dip/modules/EmailService.java
package dip.modules;

public class EmailService {
    public void sendEmail(String email, String message) {
        System.out.println("Sending email to: " + email);
        System.out.println(message);
    }
}
```

```java
// src/dip/modules/OrderService.java
package dip.modules;

public class OrderService {

    private final OrderRepository orderRepository = new OrderRepository();
    private final PaymentService paymentService = new PaymentService();
    private final EmailService emailService = new EmailService();

    public void placeOrder() {
        System.out.println("Order validated");   // OrderService does this step itself

        paymentService.pay();                    // then hands each other step to a helper
        orderRepository.save();
        emailService.sendEmail("customer@example.com", "Your order is placed");
    }
}
```

```java
// src/dip/modules/Main.java
package dip.modules;

public class Main {
    public static void main(String[] args) {
        new OrderService().placeOrder();
    }
}
```

```text
Order validated
Payment taken
Order saved to the database
Sending email to: customer@example.com
Your order is placed
```

In a production system those helpers would be specific: the repository written for one database, say a `MySqlOrderRepository` for MySQL, and the payment service written for one payment gateway (a company whose service processes card and UPI payments on behalf of other businesses), say a `RazorpayPaymentService` for Razorpay. Each `new` inside `OrderService` would then tie the order workflow to a particular database, a particular email provider and a particular payment gateway.

```mermaid
flowchart TB
    OS["OrderService<br/>high-level: decides the steps<br/>and when each happens"]
    OS -->|"pay()"| PS["PaymentService"]
    OS -->|"save()"| OR["OrderRepository"]
    OS -->|"sendEmail(...)"| ES["EmailService"]
    subgraph LOW["Low-level modules: how each step is done"]
        PS
        OR
        ES
    end
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    class OS mech
    class PS,OR,ES actor
```

## The requirement changes

Back to the order service with one helper. The business now says the confirmation should go by SMS, not by email. What has to change?

First, a new class, `SmsService`, with a `sendSms` method. An SMS needs a message too, but not an email address; it needs a mobile number:

```java
// src/dip/badDesign/sms/SmsService.java
package dip.badDesign.sms;

public class SmsService {

    public void sendSms(String phone, String message) {

        System.out.println("Sending SMS to: " + phone);

        System.out.println(message);
    }
}
```

That much is unavoidable. But `OrderService` has to change as well, because it names `EmailService` directly:

```java
// src/dip/badDesign/sms/OrderService.java
package dip.badDesign.sms;

public class OrderService {

    private SmsService smsService = new SmsService();

    public void placeOrder() {

        System.out.println("Order placed");

        smsService.sendSms("9876543210",
                "Your order is placed");
    }
}
```

```text
Order placed
Sending SMS to: 9876543210
Your order is placed
```

| Line in `OrderService` | Email version | SMS version |
|---|---|---|
| the field's type and object | `EmailService emailService = new EmailService()` | `SmsService smsService = new SmsService()` |
| the call | `emailService.sendEmail(...)` | `smsService.sendSms(...)` |
| the first argument | the customer's email address | the customer's phone number |

All of that for a small change, and the change was entirely in the low-level module: only the way of communicating moved, from email to SMS. Tomorrow it could be an OTP (a one-time password, a short code sent to the customer's phone) over WhatsApp, or a pop-up notification. Each time, the order logic itself is the same, and each time `OrderService` has to be opened and edited. A change in a low-level module should not force a change in the high-level business logic.

Two principles are broken here. One is the Open-Closed Principle, recalled from its note as open for extension, closed for modification: adding a new way of confirming forced a modification of `OrderService`. The other is the subject of this note, and the design breaks it from the start, before any requirement changes.

Depending directly on a low-level module costs two things:

1. **Changes travel upward.** Any change in a low-level module, a new channel or a changed method signature, has to be carried up into the high-level module that names it.
2. **Testing becomes hard.** A **unit test** checks one class on its own, apart from the rest of the system. To unit-test `placeOrder`, the test cannot avoid creating a real `EmailService`, because `OrderService` creates one itself, so every test run would actually try to send an email. A test would rather hand `OrderService` a **mock**, the kind of stand-in met in the interface segregation note: an object that takes the place of the real dependency and only records what it was asked to do. With `new EmailService()` written into the field, there is no way to hand it one. A real email integration would also make every test depend on a network connection, credentials, and an outside service being up and responding in time.

```mermaid
flowchart BT
    SMS["SmsService<br/>new low-level module"] -->|"forces an edit in"| OS["OrderService<br/>high-level module"]
    TEST["a unit test of placeOrder"] -->|"cannot swap in a mock for"| ES["the EmailService<br/>it creates itself"]
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef broken fill:#7a1f1f,stroke:#b03030,stroke-width:1.5px,color:#fff
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    class SMS step
    class OS,ES broken
    class TEST actor
```

## The principle

The Dependency Inversion Principle makes two statements. An **abstraction** here means an interface: a description of what is needed that says nothing about how it is done. An abstract class can play the same role, as `Account` did in the Liskov note, but an interface is the usual choice, since a class can implement several.

> 1. High-level modules should not depend on low-level modules. Both should depend on abstractions.
> 2. Abstractions should not depend on implementation details. Implementation details should depend on abstractions.

The design above breaks the first rule in its very first version: the high-level `OrderService` depends on the low-level `EmailService`, and after the change on the low-level `SmsService`. Because the rule is broken from the start, every change of channel turns into an edit of `OrderService`. Fix the dependency first, and the channel changes stop mattering. The second rule is easiest to see once the fix exists.

> [!tip] When is the inversion worth it?
> The coupling and open-closed notes warned against an interface that only one class will ever implement. The rule says which way a dependency should point, not that every class needs an interface in front of it. Inverting pays where the low-level detail is likely to change, as a notification channel is, or where a test needs to replace it. For the email service the second reason alone is enough: without it, every test of `placeOrder` sends a real email. A helper that never varies and is harmless in a test can stay a plain `new`.

## Inverting the dependency

Until now `OrderService` named the low-level module it needed and created it inside itself. The fix has two parts that are easy to blur, so they are named separately here. The first is an abstraction that both sides depend on, which reverses the direction of the dependency: that reversal is the **inversion** the principle is named after, and the next section shows exactly what turns around. The second is how `OrderService` gets its object once it no longer creates one: it is handed one from outside. That handing-in is **dependency injection**, the mechanism that makes the inversion usable. The inversion is often explained simply as giving the class its dependency from outside, and the two do travel together, but the inversion is the direction and the injection is the delivery.

Start from what `OrderService` should care about. It validates the order, takes the payment, and then tells something to send a confirmation. What that something is, and how the confirmation travels, should not concern it, because every time it does, `OrderService` has to change. So the something becomes an interface, named after the business need rather than a technology. It could be called a notification service; here it is `OrderConfirmationSender`, because what it sends is an order confirmation. It has one method, `sendConfirmation`.

That raises a question: send the confirmation to whom? An email needs an email address and an SMS needs a phone number, so neither can be the parameter. The answer is to pass the order itself. `Order` is a **model class**, a class whose job is only to hold data, here all the details of one order: its ID, the customer's email address and the customer's phone number.

```java
// src/dip/goodDesign/Order.java
package dip.goodDesign;

public class Order {

    private final String orderId;
    private final String customerEmail;
    private final String customerPhone;

    public Order(String orderId, String customerEmail, String customerPhone) {
        this.orderId = orderId;
        this.customerEmail = customerEmail;
        this.customerPhone = customerPhone;
    }

    public String getOrderId() {
        return orderId;
    }

    public String getCustomerEmail() {
        return customerEmail;
    }

    public String getCustomerPhone() {
        return customerPhone;
    }
}
```

```java
// src/dip/goodDesign/OrderConfirmationSender.java
package dip.goodDesign;

public interface OrderConfirmationSender {

    void sendConfirmation(Order order);
}
```

The email and SMS classes stop being unrelated classes with different methods. Both implement `OrderConfirmationSender`, both have the same method, `sendConfirmation(Order)`, and each takes from the order the detail it needs:

```java
// src/dip/goodDesign/EmailConfirmationSender.java
package dip.goodDesign;

public class EmailConfirmationSender implements OrderConfirmationSender {

    @Override
    public void sendConfirmation(Order order) {

        System.out.println("Sending email to: "
                + order.getCustomerEmail());

        System.out.println("Your order " + order.getOrderId() + " is placed");
    }
}
```

```java
// src/dip/goodDesign/SmsConfirmationSender.java
package dip.goodDesign;

public class SmsConfirmationSender implements OrderConfirmationSender {

    @Override
    public void sendConfirmation(Order order) {

        System.out.println("Sending SMS to: "
                + order.getCustomerPhone());

        System.out.println("Your order " + order.getOrderId() + " is placed");
    }
}
```

Now `OrderService` has an `OrderConfirmationSender`, not any concrete class. It does not create one; it receives one through its constructor and keeps it. `placeOrder` takes the `Order`, does its work, and asks the sender to confirm:

```java
// src/dip/goodDesign/OrderService.java
package dip.goodDesign;

public class OrderService {

    private final OrderConfirmationSender confirmationSender;

    public OrderService(OrderConfirmationSender confirmationSender) {
        this.confirmationSender = confirmationSender;
    }

    public void placeOrder(Order order) {

        System.out.println("Order placed: " + order.getOrderId());

        confirmationSender.sendConfirmation(order);
    }
}
```

This is the dependency injection named above; doing it through the constructor, as here, is called **constructor injection**. `OrderService` does not know, and does not care, whether the `sendConfirmation` it calls belongs to the email sender or the SMS sender. That depends entirely on which object was passed in, and the choice is made outside, in `Main`:

```java
// src/dip/goodDesign/Main.java
package dip.goodDesign;

public class Main {

    public static void main(String[] args) {

        Order order = new Order("ORD-101",
                "customer@example.com",
                "9876543210"
        );

        OrderConfirmationSender sender = new EmailConfirmationSender();
        OrderService orderService = new OrderService(sender);
        orderService.placeOrder(order);

        sender = new SmsConfirmationSender();   // for SMS, only the sender object is different
        orderService = new OrderService(sender);
        orderService.placeOrder(order);
    }
}
```

```text
Order placed: ORD-101
Sending email to: customer@example.com
Your order ORD-101 is placed
Order placed: ORD-101
Sending SMS to: 9876543210
Your order ORD-101 is placed
```

Switching from email to SMS meant handing `OrderService` a different sender: the SMS lines in `Main` repeat the email lines with `SmsConfirmationSender` in place of `EmailConfirmationSender`, and `OrderService` was not touched. If the requirement changes again, the classes beside it change and `Main` passes a different object; the code of `OrderService` stays exactly as it is. This is the loosely coupled `OrderService` from the coupling note, where a `NotificationService` interface played the part `OrderConfirmationSender` plays here. What the principle adds to loose coupling is a rule about direction. Loose coupling describes how lightly two classes depend on each other; dependency inversion says which way the dependency must point and who owns the interface between them. The interface belongs to the business side and is named for what the business needs, a confirmation for an order, and the low-level classes are written to fit it. The high-level and low-level vocabulary is what tells a designer which side is which.

## What exactly was inverted

Draw the two designs side by side and look at which way the arrows point.

```mermaid
classDiagram
    direction TB
    class OrderService_before["OrderService (before)"]:::broken {
        -emailService: EmailService
        +placeOrder() void
    }
    class EmailService:::actor {
        +sendEmail(email: String, message: String) void
    }
    OrderService_before --> EmailService : creates and calls
    classDef broken fill:#7a1f1f,stroke:#b03030,stroke-width:1.5px,color:#fff
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
```

```mermaid
classDiagram
    direction BT
    class OrderConfirmationSender:::mech {
        <<interface>>
        +sendConfirmation(order: Order) void
    }
    class OrderService:::good {
        -confirmationSender: OrderConfirmationSender
        +placeOrder(order: Order) void
    }
    class EmailConfirmationSender:::actor {
        +sendConfirmation(order: Order) void
    }
    class SmsConfirmationSender:::actor {
        +sendConfirmation(order: Order) void
    }
    OrderService --> OrderConfirmationSender : has a, injected
    EmailConfirmationSender ..|> OrderConfirmationSender : implements
    SmsConfirmationSender ..|> OrderConfirmationSender : implements
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
```

Before, the arrow ran from the high-level class straight down to the low-level one. After, the high-level class points at the interface, and so do the low-level classes. Three things changed:

| | Before | After |
|---|---|---|
| What `OrderService` names | `EmailService`, a concrete class | `OrderConfirmationSender`, an interface |
| Who creates the sender | `OrderService` itself, with `new` | whoever creates the `OrderService`, here `Main` |
| What the low-level classes depend on | nothing: only `OrderService` depends on them | the interface the business logic needs, which each sender implements |

That last row is the second rule in action. The interface describes what the business logic needs, to send an order confirmation, and says nothing about email or SMS. Compare its method with the old one: `sendEmail(String email, String message)` is shaped by one technology, while `sendConfirmation(Order order)` would fit email, SMS, WhatsApp or a pop-up equally well. The abstraction does not depend on the details; the details, the email and SMS classes, are written to fit the abstraction.

> [!important] The inversion in one sentence.
> The implementation details now conform to a contract that the business logic needs, instead of the business logic depending directly on the implementation details.

## Testing without sending anything

The testing problem disappears for the same reason. A test can now hand `OrderService` a stand-in sender, built like the stand-in printer of the interface segregation note, that remembers each order instead of contacting anyone:

```java
// src/dip/goodDesign/RecordingConfirmationSender.java
package dip.goodDesign;

import java.util.ArrayList;
import java.util.List;

// A stand-in for tests: remembers each order instead of contacting anyone
public class RecordingConfirmationSender implements OrderConfirmationSender {

    private final List<Order> confirmed = new ArrayList<>();

    @Override
    public void sendConfirmation(Order order) {
        confirmed.add(order);
    }

    public List<Order> getConfirmed() {
        return confirmed;
    }
}
```

```java
// src/dip/goodDesign/OrderServiceCheck.java
package dip.goodDesign;

public class OrderServiceCheck {

    public static void main(String[] args) {

        RecordingConfirmationSender recorder = new RecordingConfirmationSender();
        OrderService orderService = new OrderService(recorder);

        orderService.placeOrder(new Order("ORD-102", "test@example.com", "0000000000"));

        boolean passed = recorder.getConfirmed().size() == 1
                && recorder.getConfirmed().get(0).getOrderId().equals("ORD-102");
        System.out.println(passed ? "PASS: one confirmation requested, for ORD-102"
                                  : "FAIL");
    }
}
```

```text
Order placed: ORD-102
PASS: one confirmation requested, for ORD-102
```

The check confirms that placing an order asked for exactly one confirmation, for the right order, and no email or SMS was sent. Nothing in `OrderService` had to change to make this possible: the constructor that lets `Main` choose email or SMS is the same one that lets a test choose a stand-in.

| Dependency inversion guarantees | It does not guarantee |
|---|---|
| A change of channel, email to SMS to WhatsApp, never edits `OrderService` | That nothing changes anywhere: whatever creates the `OrderService`, here `Main`, still has to name the concrete sender |
| `OrderService` can be tested with a stand-in, with no email or SMS sent | That the abstraction is right: if a new channel needs something `sendConfirmation(Order)` cannot express, the interface itself has to change |
| The business logic reads in business terms: it confirms an order, rather than sending an email | That the senders behave: an SMS sender that silently sends nothing still breaks the contract |
