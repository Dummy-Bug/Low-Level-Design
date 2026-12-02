The checkout now has a class for every responsibility, and coupons and payment methods grow by adding classes. The Liskov and interface segregation principles were tested against it and hold. One principle is still broken, the last one, dependency inversion. As the overlap note warned, where it is broken the open-closed principle usually breaks alongside it.

## What still depends on concrete classes

Look at the price calculator. `PriceCalculator` is a class, and the checkout assumes it is the only way to work out a price. If the existing pricing rule itself changes, editing `PriceCalculator` is fine: the open-closed note warned that closed does not mean the code never changes, and the single responsibility refactoring made that edit land in one class. The trouble is a second way of pricing. Suppose some orders must have tax added on top and others must not. Both rules would have to go into `PriceCalculator` as branches, the same if-else on a kind of thing that the coupons had, and the open-closed principle would be broken again. And `CheckoutService` holds a `PriceCalculator` field, so the high-level checkout workflow depends directly on a low-level class, the concrete implementation of one pricing method.

Recall the principle's two rules from its note. High-level modules should not depend on low-level modules; both should depend on abstractions. And abstractions should not depend on implementation details; the details should depend on the abstractions. Applied here: `CheckoutService` should not be handed a concrete calculator type. It should depend on an interface, and the concrete calculators should implement that interface.

> [!tip] Not every class needs this.
> The dependency inversion note gave the test: inverting pays where the low-level detail is likely to change, or where a test needs to replace it. On a design this small, applying it everywhere can be over-engineering, and that is the point to stop. What follows shows every place it could go.

## Abstracting the price calculator

The interface gets the signature of the calculator's one method, `calculateSubtotal`. Its name is `IPriceCalculator`. Some teams start an interface's name with `I` so that it is not mistaken for a class, since `PriceCalculator` on its own sounds like an ordinary class. It is a naming habit, not a Java rule: Java's own interfaces, `List`, `Map` and `Runnable` among them, carry no prefix. This codebase uses the prefix on this one interface only. The two interfaces that come next take over their classes' old names, `OrderRepository` and the new `OrderNotifier`, and the implementations get the descriptive names instead, `InMemoryOrderRepository` and `EmailNotifier`, which avoids the prefix altogether. Either convention works; a real codebase picks one and keeps to it.

```java
// src/checkout/dip/IPriceCalculator.java
package checkout.dip;

import java.math.BigDecimal;
import java.util.List;

public interface IPriceCalculator {

    BigDecimal calculateSubtotal(List<CartItem> items);
}
```

The existing calculator is renamed for what it is, one particular way of pricing, `SimplePriceCalculator`, and it implements the interface:

```java
// src/checkout/dip/SimplePriceCalculator.java
package checkout.dip;

import java.math.BigDecimal;
import java.util.List;

public class SimplePriceCalculator implements IPriceCalculator {

    @Override
    public BigDecimal calculateSubtotal(List<CartItem> items) {

        BigDecimal subtotal = BigDecimal.ZERO;

        for (CartItem item : items) {
            subtotal = subtotal.add(
                    item.getPrice().multiply(BigDecimal.valueOf(item.getQuantity())));
        }

        return subtotal;
    }
}
```

If a pricing method that includes tax arrives later, it is a new class implementing `IPriceCalculator`, and neither the original calculator nor the checkout is opened to add it. `CheckoutService` now has an `IPriceCalculator`, so the high-level module depends on an abstraction and the concrete calculator depends on that same abstraction.

```mermaid
classDiagram
    direction LR
    class CheckoutService:::actor
    class IPriceCalculator:::mech {
        <<interface>>
        +calculateSubtotal(items: List~CartItem~) BigDecimal
    }
    class SimplePriceCalculator:::good {
        +calculateSubtotal(items: List~CartItem~) BigDecimal
    }
    CheckoutService --> IPriceCalculator : has
    IPriceCalculator <|.. SimplePriceCalculator : implements
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
```

## Why the discount and payment classes stay concrete

`DiscountCalculator` is also a concrete class, and so is `PaymentService`. Neither needs an interface in front of it. What changes in discounts is the coupons, and new coupons are already handled: they are new classes appended behind the `DiscountPolicy` interface. What changes in payments is the way of paying, and a new way of paying changes the processors behind `PaymentProcessor`, not `PaymentService`. Each already has its own family of interchangeable rules behind an interface, one class for each way of doing the job, chosen at runtime. So keeping the two concrete costs nothing.

## Abstracting order storage

`OrderRepository` is more interesting. It stores orders in a map. If orders have to go into a SQL database tomorrow, `OrderRepository` has to be edited, and the open-closed principle breaks again. The reason is that the high-level `CheckoutService` depends directly on `OrderRepository`, a low-level module. So `OrderRepository` becomes an interface, and storing orders in a map becomes one way among several.

The interface takes the signatures of the two methods checkout uses:

```java
// src/checkout/dip/OrderRepository.java
package checkout.dip;

import java.math.BigDecimal;

public interface OrderRepository {

    Order save(BigDecimal total, String email);

    Order find(int id);
}
```

The existing class is renamed `InMemoryOrderRepository`, because it keeps its data in memory, and it implements the interface:

```java
// src/checkout/dip/InMemoryOrderRepository.java
package checkout.dip;

import java.math.BigDecimal;
import java.util.HashMap;
import java.util.Map;

public class InMemoryOrderRepository implements OrderRepository {

    private final Map<Integer, Order> orders = new HashMap<>();
    private int nextId = 1;

    @Override
    public Order save(BigDecimal total, String email) {

        Order order = new Order(nextId++, total, email);

        orders.put(order.getId(), order);

        System.out.println("Order saved: " + order.getId());

        return order;
    }

    @Override
    public Order find(int id) {
        return orders.get(id);
    }
}
```

A MySQL version implements the same interface. The one here is a stand-in, not a working database repository: it prints that it saved, gives every order the ID 1, and finds nothing. A real version would run SQL and let the database assign the ID.

```java
// src/checkout/dip/MySqlOrderRepository.java
package checkout.dip;

import java.math.BigDecimal;

public class MySqlOrderRepository implements OrderRepository {

    // A stand-in: a real version would run SQL against a MySQL database.
    @Override
    public Order save(BigDecimal total, String email) {

        System.out.println("Order saved to MySQL");

        return new Order(1, total, email);
    }

    @Override
    public Order find(int id) {
        return null;
    }
}
```

A MongoDB repository would be one more class of the same shape. The interface states the operations checkout needs and says nothing about the storage mechanism.

```mermaid
classDiagram
    direction LR
    class CheckoutService:::actor
    class OrderRepository:::mech {
        <<interface>>
        +save(total: BigDecimal, email: String) Order
        +find(id: int) Order
    }
    class InMemoryOrderRepository:::good
    class MySqlOrderRepository:::step
    CheckoutService --> OrderRepository : has
    OrderRepository <|.. InMemoryOrderRepository : implements
    OrderRepository <|.. MySqlOrderRepository : implements
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
```

## Abstracting the notification

The notification is the same story. Today there is one way to send a confirmation, by email, but other channels may be wanted later. So the sending becomes an interface, `OrderNotifier`, named for what checkout needs, and sending by email becomes one implementation of it, `EmailNotifier`:

```java
// src/checkout/dip/OrderNotifier.java
package checkout.dip;

public interface OrderNotifier {

    void sendOrderConfirmation(Order order);
}
```

```java
// src/checkout/dip/EmailNotifier.java
package checkout.dip;

public class EmailNotifier implements OrderNotifier {

    @Override
    public void sendOrderConfirmation(Order order) {

        System.out.println("Sending confirmation email to: " +
                order.getEmail());
    }
}
```

If an SMS notifier comes later, or a pop-up notifier inside the app, each is a separate class implementing `OrderNotifier`, plugged in without touching checkout.

## The checkout after inversion

This stage lives in the package `checkout.dip`. Thirteen classes come across from the open-closed stage unchanged apart from their package line: the three data classes, `DiscountCalculator` with `DiscountPolicy` and its three coupons, and `PaymentService` with `PaymentProcessor` and its three processors.

Only the types in `CheckoutService` change. Its price calculator becomes an `IPriceCalculator`, its repository the `OrderRepository` interface, and its notifier an `OrderNotifier`. The discount calculator and the payment service stay as they were, concrete classes, for the reason given above: what varies in them already sits behind `DiscountPolicy` and `PaymentProcessor`. Where something varies directly beneath checkout, in pricing, storage and notification, it now accepts an interface.

```java
// src/checkout/dip/CheckoutService.java
package checkout.dip;

import java.math.BigDecimal;

public class CheckoutService {

    private final IPriceCalculator priceCalculator;
    private final DiscountCalculator discountCalculator;
    private final PaymentService paymentService;
    private final OrderRepository orderRepository;
    private final OrderNotifier orderNotifier;

    public CheckoutService(
            IPriceCalculator priceCalculator,
            DiscountCalculator discountCalculator,
            PaymentService paymentService,
            OrderRepository orderRepository,
            OrderNotifier orderNotifier) {

        this.priceCalculator = priceCalculator;
        this.discountCalculator = discountCalculator;
        this.paymentService = paymentService;
        this.orderRepository = orderRepository;
        this.orderNotifier = orderNotifier;
    }

    public Order placeOrder(CheckoutRequest request) {

        if (request == null ||
                request.getItems() == null ||
                request.getItems().isEmpty()) {
            throw new IllegalArgumentException("Cart is empty");
        }

        // 1. Calculate subtotal
        BigDecimal subtotal = priceCalculator.calculateSubtotal(
                request.getItems()
        );

        // 2. Calculate discount
        BigDecimal discount = discountCalculator.calculateDiscount(
                subtotal,
                request.getCouponCode()
        );

        BigDecimal total = subtotal.subtract(discount).max(BigDecimal.ZERO);

        // 3. Process payment
        paymentService.processPayment(
                request.getPaymentMethod(),
                request.getPaymentDetails(),
                total
        );

        // 4. Save the order
        Order order = orderRepository.save(
                total,
                request.getEmail()
        );

        // 5. Send confirmation
        orderNotifier.sendOrderConfirmation(order);

        return order;
    }

    public Order findOrder(int id) {
        return orderRepository.find(id);
    }
}
```

Compared with the version from the single responsibility refactoring, six lines differ, and every one of them is a type or a name: the two fields, the two constructor parameters, the one assignment and the one call that mention the notifier and the price calculator. The workflow itself, the seven steps of `placeOrder`, is untouched.

To run it there has to be a `main` method, a **driver** that assembles the objects and runs a flow. All the decisions about concrete classes now live there:

```java
// src/checkout/dip/Main.java
package checkout.dip;

import java.math.BigDecimal;
import java.util.List;

public class Main {

    public static void main(String[] args) {

        // Register the available discount policies.
        List<DiscountPolicy> discounts = List.of(
                new Save10Discount(),
                new Flat100Discount(),
                new Festive20Discount()
        );

        // Register the available payment processors.
        List<PaymentProcessor> payments = List.of(
                new CardPaymentProcessor(),
                new UpiPaymentProcessor(),
                new WalletPaymentProcessor()
        );

        OrderRepository orderRepository = new InMemoryOrderRepository();

        CheckoutService checkoutService = new CheckoutService(
                new SimplePriceCalculator(),
                new DiscountCalculator(discounts),
                new PaymentService(payments),
                orderRepository,
                new EmailNotifier()
        );

        List<CartItem> items = List.of(
                new CartItem("Keyboard", new BigDecimal("1500.00"), 1),
                new CartItem("Mouse", new BigDecimal("700.00"), 2)
        );

        // Original checkout: same result after all refactorings.
        CheckoutRequest firstRequest = new CheckoutRequest(
                items, "SAVE10", "UPI",
                "rahul@upi", "rahul@example.com"
        );

        Order firstOrder = checkoutService.placeOrder(firstRequest);

        System.out.println("Order placed: " + firstOrder.getId());
        System.out.println("Final amount: " + firstOrder.getTotal());

        // The same workflow with a different repository: only Main changes.
        CheckoutService mySqlCheckout = new CheckoutService(
                new SimplePriceCalculator(),
                new DiscountCalculator(discounts),
                new PaymentService(payments),
                new MySqlOrderRepository(),
                new EmailNotifier()
        );

        Order secondOrder = mySqlCheckout.placeOrder(firstRequest);

        System.out.println("Final amount: " + secondOrder.getTotal());
    }
}
```

`Main` first builds the list of discount policies; that list goes to `DiscountCalculator`, just as the list of payment processors, card, UPI and wallet, goes to `PaymentService`. It tells the checkout to use the in-memory repository, and this is the place to change that to MySQL. It passes every concrete class to the `CheckoutService` constructor, which accepts them because each one implements the interface the constructor asks for. The email notifier could be swapped for an SMS notifier the same way. Then it places the same order as before, with the same items, coupon, UPI ID and email, and prints the order's ID and total. Finally it assembles a second checkout that differs in one argument, the MySQL repository, and places the order again:

```text
Collecting UPI payment: 2610.00
Order saved: 1
Sending confirmation email to: rahul@example.com
Order placed: 1
Final amount: 2610.00
Collecting UPI payment: 2610.00
Order saved to MySQL
Sending confirmation email to: rahul@example.com
Final amount: 2610.00
```

Collecting the UPI payment, saving the order, sending the confirmation, and the same ₹2,610.00 as the very first version. The second checkout stored the order through the MySQL stand-in instead, and not a line of `CheckoutService` changed for it. That is what depending on abstractions buys: checkout no longer depends directly on any low-level detail that is likely to change. Pricing, storage and notification sit behind interfaces, and the variation in discounts and payments sits behind the interfaces beneath its two concrete collaborators.

Price calculation has an interface of its own now. Discount and payment were left concrete, since each already has its own interface behind it. Order storage and notification each got an interface.

## The final design

```mermaid
classDiagram
    direction LR
    class CheckoutService:::mech {
        +placeOrder(request: CheckoutRequest) Order
        +findOrder(id: int) Order
    }
    class IPriceCalculator:::mech {
        <<interface>>
    }
    class SimplePriceCalculator:::good
    class DiscountCalculator:::actor
    class DiscountPolicy:::mech {
        <<interface>>
    }
    class Save10Discount:::good
    class Flat100Discount:::good
    class Festive20Discount:::good
    class PaymentService:::actor
    class PaymentProcessor:::mech {
        <<interface>>
    }
    class CardPaymentProcessor:::good
    class UpiPaymentProcessor:::good
    class WalletPaymentProcessor:::good
    class OrderRepository:::mech {
        <<interface>>
    }
    class InMemoryOrderRepository:::good
    class MySqlOrderRepository:::good
    class OrderNotifier:::mech {
        <<interface>>
    }
    class EmailNotifier:::good
    class CheckoutRequest:::actor
    class CartItem:::actor
    class Order:::inert
    CheckoutService --> IPriceCalculator : has
    CheckoutService --> DiscountCalculator : has
    CheckoutService --> PaymentService : has
    CheckoutService --> OrderRepository : has
    CheckoutService --> OrderNotifier : has
    CheckoutService ..> CheckoutRequest : uses
    CheckoutService ..> Order : returns
    CheckoutRequest "1" --> "*" CartItem : has
    IPriceCalculator <|.. SimplePriceCalculator
    DiscountCalculator --> DiscountPolicy : has a list of
    DiscountPolicy <|.. Save10Discount
    DiscountPolicy <|.. Flat100Discount
    DiscountPolicy <|.. Festive20Discount
    PaymentService --> PaymentProcessor : has a map of
    PaymentProcessor <|.. CardPaymentProcessor
    PaymentProcessor <|.. UpiPaymentProcessor
    PaymentProcessor <|.. WalletPaymentProcessor
    OrderRepository <|.. InMemoryOrderRepository
    OrderRepository <|.. MySqlOrderRepository
    OrderNotifier <|.. EmailNotifier
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    classDef inert fill:#3a3a3a,stroke:#5a5a5a,stroke-width:1.5px,color:#fff
```

`CheckoutService`, the main service, talks to the price calculator interface, directly to the discount calculator and the payment service, and to two more interfaces, the order repository and the order notifier. The discount calculator and the payment service each have a hierarchy of their own beneath them.

| Responsibility | Component | Depends on |
|---|---|---|
| checkout orchestration | `CheckoutService` | the price, discount, payment, repository and notification collaborators |
| cart subtotal | `SimplePriceCalculator` | the cart items, through the `IPriceCalculator` contract |
| discount selection | `DiscountCalculator` | `DiscountPolicy` implementations |
| individual discounts | `Save10Discount`, `Flat100Discount`, `Festive20Discount` | the `DiscountPolicy` contract |
| payment selection | `PaymentService` | `PaymentProcessor` implementations |
| individual payments | `CardPaymentProcessor`, `UpiPaymentProcessor`, `WalletPaymentProcessor` | the `PaymentProcessor` contract |
| order storage | `InMemoryOrderRepository` | the `OrderRepository` contract |
| confirmation delivery | `EmailNotifier` | the `OrderNotifier` contract |

`CheckoutService` itself now reads as a workflow: reject an empty cart, calculate the subtotal, calculate the discount and the final amount, request the payment, save the order, request the confirmation, return the saved order. It does not create a payment provider, store orders in its own map or send emails itself.

## The failure the design still allows

The diagnosis noted that the confirmation step should not be able to fail an order. The refactoring moved that step into `OrderNotifier`, but it did not change when it runs: `placeOrder` still calls it last and waits for it. A stand-in notifier whose email provider is down shows what that means:

```java
// src/checkout/dip/UnavailableEmailNotifier.java
package checkout.dip;

public class UnavailableEmailNotifier implements OrderNotifier {

    // A stand-in for an email provider that is down.
    @Override
    public void sendOrderConfirmation(Order order) {
        throw new IllegalStateException("Email provider unavailable");
    }
}
```

```java
// src/checkout/dip/NotifierFailureCheck.java
package checkout.dip;

import java.math.BigDecimal;
import java.util.List;

public class NotifierFailureCheck {

    public static void main(String[] args) {

        OrderRepository orderRepository = new InMemoryOrderRepository();

        CheckoutService checkoutService = new CheckoutService(
                new SimplePriceCalculator(),
                new DiscountCalculator(List.of(new Save10Discount())),
                new PaymentService(List.of(new UpiPaymentProcessor())),
                orderRepository,
                new UnavailableEmailNotifier()
        );

        List<CartItem> items = List.of(
                new CartItem("Keyboard", new BigDecimal("1500.00"), 1),
                new CartItem("Mouse", new BigDecimal("700.00"), 2)
        );

        try {
            checkoutService.placeOrder(new CheckoutRequest(
                    items, "SAVE10", "UPI", "rahul@upi", "rahul@example.com"));
        } catch (IllegalStateException e) {
            System.out.println("Checkout failed: " + e.getMessage());
        }

        Order saved = orderRepository.find(1);
        System.out.println("Order 1 in the repository: " + saved.getTotal());
    }
}
```

```text
Collecting UPI payment: 2610.00
Order saved: 1
Checkout failed: Email provider unavailable
Order 1 in the repository: 2610.00
```

```mermaid
---
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    autonumber
    participant C as Caller
    box rgba(47,110,166,0.45) Checkout
        participant CS as Checkout<br/>Service
    end
    box rgba(176,138,46,0.45) Collaborators
        participant PS as Payment<br/>Service
        participant OR as Order<br/>Repository
        participant N as Unavailable<br/>EmailNotifier
    end
    C->>CS: placeOrder(request)
    CS->>PS: processPayment(UPI, 2610.00)
    Note over PS,OR: money collected
    CS->>OR: save(2610.00, email)
    OR-->>CS: Order 1
    CS->>N: sendOrderConfirmation(order)
    N--xCS: IllegalStateException
    CS--xC: the same exception
    Note over C,CS: caller sees a failed checkout
```

> [!warning] Paid, saved, and reported as a failure
> The UPI payment was collected and order 1 was saved with its ₹2,610.00, yet `placeOrder` threw and the caller was told checkout failed. A customer seeing that might try again, and a second checkout would collect the payment a second time. Failing to send an email should not undo or hide an order that succeeded.

A payment failing before the order is saved is a different situation from a notification failing after payment and saving, and a real system has to decide each case explicitly. The usual answer for the notification is the one the diagnosis gave: make it asynchronous, handing it to a queue so it can be retried later without the checkout waiting on it. This example keeps those decisions simplified rather than pretending to be production-ready. The same stand-in shows the testing benefit too: the checkout ran without any real email provider, because the notifier is an interface a test can fill with anything.

## Is this over-engineering?

Faced with this many classes, it is fair to wonder. For a design this small, it can look like over-engineering, and for now it partly is. But imagine real implementations everywhere: actual card-charging code with a payment gateway, an actual email provider, actual database code. In the original design, all of that would sit in one enormous `placeOrder`, the way of paying and the way of notifying side by side. Now each piece lives in its own class behind its own interface, and integrating something new, whether an email provider, a way of applying discounts or a way of calculating prices, is a matter of adding a class.

| Principle | The concern in the checkout | The decision taken |
|---|---|---|
| Single Responsibility | `CheckoutService` owned pricing, discounts, payments, storage and notifications | separate classes by responsibility, with checkout as the orchestrator |
| Open-Closed | new coupons and payment methods required editing chains of conditions | extensible discount policies and payment processors |
| Liskov Substitution | a cash-on-delivery processor cannot meet the pay-now expectation | keep incompatible behaviour out of the contract, or redesign the payment outcome |
| Interface Segregation | one broad payment interface would force refunds and saved cards on every provider | focused contracts for paying, refunding and saving cards |
| Dependency Inversion | checkout was coupled to concrete pricing, storage and notification classes | depend on the price calculator, repository and notifier abstractions |

| The refactored design guarantees | It does not guarantee |
|---|---|
| each kind of change lands in the class that owns that behaviour, and checkout changes only when the checkout workflow itself changes | that the abstractions are the right ones: a requirement that does not fit an interface, as cash on delivery did not fit `PaymentProcessor`, still forces a redesign |
| storage, notification and pricing can be swapped, or replaced by stand-ins in tests, without editing `CheckoutService` | correct failure handling: the notifier can still fail an order that was paid for and saved |
| the business behaviour is unchanged, the same ₹2,610.00 for the same cart | that every class should get an interface: where nothing varies, an interface is cost without benefit |

> [!important] What the refactoring changed
> The business goal did not change. A customer still submits a cart, receives a calculated total, pays and gets an order confirmation. The original implementation was small, readable and correct for its first requirements; its weakness was that every changing responsibility was concentrated in one class. What changed is where each decision lives, and which classes have to change when requirements evolve: pricing logic changes with pricing requirements, payment implementations with payment requirements, and checkout only when the checkout workflow itself changes.

A few lessons carry beyond this example:

1. **Working code can still be expensive to change.** Functional correctness and maintainability are different concerns.
2. **Do not split a class only because it has many lines.** Split it when its responsibilities have different reasons to change.
3. **Do not remove every conditional.** Use polymorphism where new variants are expected to keep arriving.
4. **An interface is a promise about behaviour.** An implementation that throws for an operation clients expect may not be a safe substitute.
5. **Keep interfaces as narrow as their clients need.** A broad contract creates dependencies on things a client never uses.
6. **Constructor injection is not the whole of dependency inversion.** What type the dependency has, and who owns that abstraction, matter as much as how it is delivered.
7. **Avoid unnecessary abstractions.** An interface for every class is not the goal.
8. **Decide what each failure means.** A payment failing before the order is saved and a notification failing after it are different events and deserve different handling.
