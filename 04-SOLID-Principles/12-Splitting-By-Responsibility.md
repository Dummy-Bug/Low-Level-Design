The previous note diagnosed the checkout: one class, `CheckoutService`, whose `placeOrder` method calculates the subtotal, applies the coupon, takes the payment, saves the order and sends the confirmation, and so has five reasons to change. The first fix is for the first principle. Single responsibility comes first because the other fixes need something to work on: until the payment logic is a class of its own, there is no class to put behind an interface.

## One class per reason to change

To follow the Single Responsibility Principle, the many reasons to change are separated, each given its own responsibility, which in practice means its own class. Calculating the subtotal gets a class. Applying the discount gets a class. Processing the payment, saving the order and sending the confirmation each get one.

| Class | Its one responsibility |
|---|---|
| `PriceCalculator` | calculate the cart subtotal |
| `DiscountCalculator` | calculate the discount for the coupon applied |
| `PaymentService` | validate and process the payment chosen |
| `OrderRepository` | save orders and fetch them back |
| `NotificationService` | send the order confirmation |
| `CheckoutService` | coordinate the checkout workflow |

That leaves the question of what `CheckoutService` itself is for, once all its work has been taken away. Its job becomes **orchestration**: deciding the order of the steps, calling the right class for each one and passing results between them. The single responsibility note asked whether a class that calls everyone else breaks the principle, and answered no: coordination is a responsibility of its own, as long as the coordinator contains none of the work. Splitting the code this way also separates the high-level module, the checkout workflow, from the low-level work beneath it.

```mermaid
flowchart LR
    CS["CheckoutService<br/>orchestrates the workflow"] --> PC["PriceCalculator<br/>pricing"]
    CS --> DC["DiscountCalculator<br/>discount"]
    CS --> PS["PaymentService<br/>payment"]
    CS --> OR["OrderRepository<br/>storing orders"]
    CS --> NS["NotificationService<br/>confirmation email"]
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    class CS mech
    class PC,DC,PS,OR,NS good
```

## Moving the code out

The refactored code lives in a package of its own, `checkout.srp`, beside the original. `CartItem` and `CheckoutRequest` come across unchanged apart from their package line. `Order` holds the same data as before and gains one getter, shown below where it is needed. Then each piece of `placeOrder` is lifted out into its new class.

### PriceCalculator

The subtotal loop moves first. In `placeOrder` it looped through `request.getItems()`, and that is all of the request it ever used. So the new method does not take the whole request, only the list of cart items. Handing it the request would tie the price calculator to coupon codes, payment details and email addresses it has no use for. The method returns the subtotal, so its return type is `BigDecimal`.

```java
// src/checkout/srp/PriceCalculator.java
package checkout.srp;

import java.math.BigDecimal;
import java.util.List;

public class PriceCalculator {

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

### DiscountCalculator

The discount logic moves next. It needs two things from the old method: the coupon code from the request and the subtotal just calculated, so those are its two parameters. It returns the discount.

```java
// src/checkout/srp/DiscountCalculator.java
package checkout.srp;

import java.math.BigDecimal;
import java.math.RoundingMode;

public class DiscountCalculator {

    public BigDecimal calculateDiscount(BigDecimal subtotal,
                                       String couponCode) {

        if ("SAVE10".equals(couponCode)) {
            return subtotal.multiply(new BigDecimal("0.10"))
                    .setScale(2, RoundingMode.HALF_UP);
        }

        if ("FLAT100".equals(couponCode)) {
            return new BigDecimal("100.00");
        }

        return BigDecimal.ZERO;
    }
}
```

The coupon conditions are still here, on purpose. The aim of this step is separating responsibilities, not yet extensibility; the conditions are dealt with when the open-closed principle is applied, in the next note.

### PaymentService

The payment branches move into `PaymentService.processPayment`. It needs the payment method and the payment details from the request, and the amount to charge. The old code called that amount `total`; here it is `amount`, because from the payment's point of view it is simply how much to take. Everything else in the branches stays the same: card first, then UPI, otherwise an exception.

```java
// src/checkout/srp/PaymentService.java
package checkout.srp;

import java.math.BigDecimal;

public class PaymentService {

    public void processPayment(String method,
                               String details,
                               BigDecimal amount) {

        if ("CARD".equals(method)) {

            if (details == null || !details.startsWith("card_")) {
                throw new IllegalArgumentException("Invalid card token");
            }

            System.out.println("Charging card: " + amount);

        } else if ("UPI".equals(method)) {

            if (details == null || !details.contains("@")) {
                throw new IllegalArgumentException("Invalid UPI ID");
            }

            System.out.println("Collecting UPI payment: " + amount);

        } else {
            throw new IllegalArgumentException(
                    "Unsupported payment method"
            );
        }
    }
}
```

Again the conditions remain, and a later refactoring removes them.

### OrderRepository

Storing orders moves into a class named for that job. A repository, as the single responsibility note named it, is a class whose job is talking to the storage: here, saving orders and reading them back. The map of orders and the `nextId` counter move with it, since they are storage. `save` takes the total and the email, creates the order with the next ID, puts it into the map and returns it.

```java
// src/checkout/srp/OrderRepository.java
package checkout.srp;

import java.math.BigDecimal;
import java.util.HashMap;
import java.util.Map;

public class OrderRepository {

    private final Map<Integer, Order> orders = new HashMap<>();
    private int nextId = 1;

    public Order save(BigDecimal total, String email) {

        Order order = new Order(nextId++, total, email);

        orders.put(order.getId(), order);

        System.out.println("Order saved: " + order.getId());

        return order;
    }

    public Order find(int id) {
        return orders.get(id);
    }
}
```

`find` assumes the order exists. `Map.get` returns `null` for an ID that is not in the map, so a caller asking for a missing order gets `null` back. A stricter version would validate the ID first, or use `getOrDefault`, which returns a fallback value of the caller's choosing instead of `null`. The run below shows the `null`.

### NotificationService

The confirmation moves into `NotificationService.sendOrderConfirmation`. This `NotificationService` is a concrete class, not the interface of the same name in the coupling note; the dependency inversion step at the end of this refactoring puts an interface in front of it. The old code needed only the email address, so the method could take a `String email`. It takes the whole `Order` instead. Today the confirmation only needs the address, but an order may later carry more that a notification wants, a phone number for an SMS, say, and passing the order means the method's signature does not have to change when that happens.

```java
// src/checkout/srp/NotificationService.java
package checkout.srp;

public class NotificationService {

    public void sendOrderConfirmation(Order order) {

        System.out.println("Sending confirmation email to: " +
                order.getEmail());
    }
}
```

That needs the order's email address, and the original `Order` had no getter for it. One method is added:

```java
// src/checkout/srp/Order.java
package checkout.srp;

import java.math.BigDecimal;

public class Order {

    private final int id;
    private final BigDecimal total;
    private final String email;

    public Order(int id, BigDecimal total, String email) {
        this.id = id;
        this.total = total;
        this.email = email;
    }

    public int getId() {
        return id;
    }

    public BigDecimal getTotal() {
        return total;
    }

    public String getEmail() {
        return email;
    }
}
```

## CheckoutService becomes an orchestrator

With the work gone, `CheckoutService` keeps one field for each collaborator. Each is set through the constructor, so the objects are handed in from outside, the **constructor injection** the dependency inversion note described. Who hands them in is `Main`, which builds the objects and passes them to the constructor.

```java
// src/checkout/srp/CheckoutService.java
package checkout.srp;

import java.math.BigDecimal;

public class CheckoutService {

    private final PriceCalculator priceCalculator;
    private final DiscountCalculator discountCalculator;
    private final PaymentService paymentService;
    private final OrderRepository orderRepository;
    private final NotificationService notificationService;

    public CheckoutService(
            PriceCalculator priceCalculator,
            DiscountCalculator discountCalculator,
            PaymentService paymentService,
            OrderRepository orderRepository,
            NotificationService notificationService) {

        this.priceCalculator = priceCalculator;
        this.discountCalculator = discountCalculator;
        this.paymentService = paymentService;
        this.orderRepository = orderRepository;
        this.notificationService = notificationService;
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
        notificationService.sendOrderConfirmation(order);

        return order;
    }

    public Order findOrder(int id) {
        return orderRepository.find(id);
    }
}
```

`placeOrder` still does one step itself: validating the request, which now also rejects a `null` request. After that it orchestrates and does none of the work.

1. It asks `priceCalculator` to calculate the subtotal, handing it the list of items.
2. It asks `discountCalculator` for the discount, handing it the subtotal and the coupon code, and subtracts the discount, with the same guard against a negative total.
3. It asks `paymentService` to process the payment, with the method, the details and the total. `processPayment` returns nothing; it prints its line, or throws if the payment is invalid.
4. It asks `orderRepository` to save the order and gets the saved `Order` back. How the order is saved, in MySQL, in MongoDB or in a map, is no longer its concern.
5. It asks `notificationService` to send the confirmation for that order.
6. It returns the order.

`findOrder` used to read the map, which no longer lives here, so it asks the repository's `find` instead.

```mermaid
---
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    autonumber
    participant M as Main
    box rgba(47,110,166,0.45) The orchestrator
        participant CS as Checkout<br/>Service
    end
    box rgba(176,138,46,0.45) The workers
        participant PC as Price<br/>Calculator
        participant DC as Discount<br/>Calculator
        participant PS as Payment<br/>Service
        participant OR as Order<br/>Repository
        participant NS as Notification<br/>Service
    end
    M->>CS: placeOrder(request)
    CS->>PC: calculateSubtotal(items)
    PC-->>CS: 2900.00
    CS->>DC: calculateDiscount(2900.00, SAVE10)
    DC-->>CS: 290.00
    CS->>PS: processPayment(UPI, rahul@upi, 2610.00)
    CS->>OR: save(2610.00, email)
    OR-->>CS: Order 1
    CS->>NS: sendOrderConfirmation(order)
    CS-->>M: Order 1
```

`Main` now does the assembly. It creates one object of each collaborator and passes all five to the constructor, then places the same order as before and looks up two IDs, one that exists and one that does not:

```java
// src/checkout/srp/Main.java
package checkout.srp;

import java.math.BigDecimal;
import java.util.List;

public class Main {

    public static void main(String[] args) {

        CheckoutService checkoutService = new CheckoutService(
                new PriceCalculator(),
                new DiscountCalculator(),
                new PaymentService(),
                new OrderRepository(),
                new NotificationService()
        );

        List<CartItem> items = List.of(
                new CartItem("Keyboard", new BigDecimal("1500.00"), 1),
                new CartItem("Mouse", new BigDecimal("700.00"), 2)
        );

        CheckoutRequest request = new CheckoutRequest(
                items, "SAVE10", "UPI",
                "rahul@upi", "rahul@example.com"
        );

        Order order = checkoutService.placeOrder(request);

        System.out.println("Order placed: " + order.getId());
        System.out.println("Final amount: " + order.getTotal());

        System.out.println("Order 1 found: " + checkoutService.findOrder(1).getTotal());
        System.out.println("Order 99 found: " + checkoutService.findOrder(99));
    }
}
```

```text
Collecting UPI payment: 2610.00
Order saved: 1
Sending confirmation email to: rahul@example.com
Order placed: 1
Final amount: 2610.00
Order 1 found: 2610.00
Order 99 found: null
```

The output is line for line what the original printed for the same order, which is the point of a refactoring: the structure changed and the behaviour did not. One difference is deliberate. A `null` request used to fail with a `NullPointerException` when `placeOrder` called `getItems` on it; the new validation rejects it with `IllegalArgumentException` and the message `Cart is empty`. Order 1 is found through the repository, and order 99, which was never placed, comes back as `null`.

## The design after single responsibility

```mermaid
classDiagram
    direction LR
    class CheckoutService:::mech {
        +placeOrder(request: CheckoutRequest) Order
        +findOrder(id: int) Order
    }
    class PriceCalculator:::good {
        +calculateSubtotal(items: List~CartItem~) BigDecimal
    }
    class DiscountCalculator:::step {
        +calculateDiscount(subtotal: BigDecimal, couponCode: String) BigDecimal
    }
    class PaymentService:::step {
        +processPayment(method: String, details: String, amount: BigDecimal) void
    }
    class OrderRepository:::good {
        -orders: Map~Integer, Order~
        -nextId: int
        +save(total: BigDecimal, email: String) Order
        +find(id: int) Order
    }
    class NotificationService:::good {
        +sendOrderConfirmation(order: Order) void
    }
    class CheckoutRequest:::actor
    class CartItem:::actor
    class Order:::inert
    CheckoutService --> PriceCalculator : has
    CheckoutService --> DiscountCalculator : has
    CheckoutService --> PaymentService : has
    CheckoutService --> OrderRepository : has
    CheckoutService --> NotificationService : has
    CheckoutService ..> CheckoutRequest : uses
    CheckoutService ..> Order : returns
    CheckoutRequest "1" --> "*" CartItem : has
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    classDef inert fill:#3a3a3a,stroke:#5a5a5a,stroke-width:1.5px,color:#fff
```

`CheckoutService` delegates to five classes, takes a `CheckoutRequest` (which holds the cart items) and produces an `Order`. The two amber classes still contain the conditions on coupon codes and payment methods.

Replay the changes from the previous note:

| If this changes | Before | Now |
|---|---|---|
| how the subtotal is worked out | edit `placeOrder` | edit `PriceCalculator` only |
| a new coupon | edit `placeOrder` | edit `DiscountCalculator` only |
| a new payment method | edit `placeOrder` | edit `PaymentService` only |
| storage moves to a database | edit `placeOrder` | edit `OrderRepository` only |
| the email provider changes | edit `placeOrder` | edit `NotificationService` only |

Changing the email no longer means touching the subtotal logic, and changing a coupon no longer means touching payment validation. Each responsibility has one clear place to live, and the three developers from the previous note would now be editing three different files.

## Injection is not yet inversion

> [!important] Constructor injection on its own is not dependency inversion.
> `CheckoutService` receives its collaborators from outside, but the constructor still asks for five concrete classes by name: `PriceCalculator`, `DiscountCalculator`, `PaymentService`, `OrderRepository`, `NotificationService`. The dependency inversion note separated the two ideas: injection is how an object is delivered, inversion is which way the dependency points. Here the high-level class still depends directly on low-level ones, so swapping the in-memory repository for a database one would still mean editing `CheckoutService`'s field and constructor types.

| This refactoring guarantees | It does not guarantee |
|---|---|
| each kind of change lands in one class, and only that class needs retesting | that a new coupon or payment method can be added without editing anything: `DiscountCalculator` and `PaymentService` are still chains of conditions |
| the checkout workflow reads as a list of steps, each delegated | that the collaborators can be swapped: `CheckoutService` still names their concrete classes |

The first gap is the open-closed principle's, and the next note closes it.
