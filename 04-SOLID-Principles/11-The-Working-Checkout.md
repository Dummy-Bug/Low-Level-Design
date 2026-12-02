Each of the five principles has so far been shown on an example built to show that one principle. Real code does not arrive that way. It arrives already working, written by someone else, with several principles broken at once and nobody to say which. This note and the three after it take one such codebase, the checkout of an online shop, and refactor it one principle at a time. This first note only reads the code and diagnoses it; nothing is changed until the next one.

## Working on code that already exists

A common task, and a common interview format, is to be handed an existing codebase and asked to clean it up. The code will be functionally fine, with no bug in it: it does what it was asked to do. But it will be tightly coupled, with many design rules broken, and that makes every new feature hard to add. The job is to understand the code first, and only then apply design principles to it.

**Refactoring** is the name for that work:

> [!info] Refactoring
> Changing the structure of code without changing what it does. The program's output stays the same; what changes is how the work is divided among classes, and therefore how hard the next change will be.

The order of work matters, because changing code you have not understood tends to break it. Six steps, each one feeding the next:

```mermaid
flowchart LR
    A["1. Read the code<br/>and run it"] --> B["2. Draw its<br/>class diagram"]
    B --> C["3. Ask whether it works,<br/>then whether it is easy to change"]
    C --> D["4. Name each problem<br/>and the principle it breaks"]
    D --> E["5. Propose a fix<br/>for each problem"]
    E --> F["6. Apply the fixes<br/>and run it again"]
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    class A,B,C,D,E step
    class F good
```

This note covers steps 1 to 4. The next three notes cover steps 5 and 6, one principle at a time.

## The checkout requirement

The codebase is not a whole online shop, only one flow from it: **checkout**, the steps between a customer filling a cart and the order being placed. Anyone who has bought something online has been through it. The customer adds items to a **cart**. A discount may be applied to the cart. The customer pays on a payment page. Once the payment goes through, an order is created, and finally the customer is sent a notification, here an email saying the order was placed successfully.

```mermaid
flowchart LR
    C["Cart<br/>items added"] --> S["Subtotal<br/>calculated"] --> D["Coupon<br/>discount applied"] --> P["Payment<br/>card or UPI"] --> O["Order<br/>saved"] --> E["Confirmation<br/>email sent"]
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    class C actor
    class S,D,P,O,E mech
```

Written as requirements, the flow is six points:

1. A customer can purchase several products in one checkout.
2. The system calculates the cart's **subtotal**, the total price before any discount.
3. The customer can apply a discount coupon. Only two exist for now, `SAVE10` (10% off) and `FLAT100` (₹100 off), but more may be added later.
4. The customer pays by card or by UPI (India's instant bank-to-bank payment system). Those are the only two options on the payment page.
5. Once the payment succeeds, the order is saved. A real system would save it to a database; this one keeps orders in memory, in a `HashMap`, to imitate one.
6. The customer receives an order confirmation by email. No real email provider is connected; the email is imitated by printing a line.

Inventory, shipping, taxes, message queues, real databases and real payment services are all left out on purpose. The subject is how the work is divided among classes, not building a payment platform.

One order is used throughout, a keyboard and two mice with the `SAVE10` coupon:

| Item | Unit price | Quantity | Line total |
|---|--:|--:|--:|
| Keyboard | ₹1,500 | 1 | ₹1,500 |
| Mouse | ₹700 | 2 | ₹1,400 |
| **Subtotal** | | | **₹2,900** |
| `SAVE10` discount | | 10% | −₹290 |
| **Payable amount** | | | **₹2,610** |

## The code as written

The checkout's classes are its own. Where a name such as `PaymentService`, `PaymentProcessor`, `NotificationService` or `Order` appeared in an earlier note, it belongs to a different example there, and the next notes say where the role differs.

The code was written by a developer with strong problem-solving skills, well practised in data structures and algorithms, but with little experience of low-level design and none of the SOLID principles. Asked to build the checkout, that developer reached for the obvious structure: one class, `CheckoutService`, whose job is to handle the whole flow, and inside it one method, `placeOrder`, that does everything in turn. It calculates the subtotal, applies the discount, takes the payment, saves the order and sends the notification.

### What placeOrder receives: the checkout request

Before `placeOrder` can do anything it needs input. Thought of the way a web application works, the customer's browser sends the server a request when the customer clicks to check out, a POST request (an HTTP request that carries data to the server). That request has to carry five things:

1. which items are in the cart
2. which coupon the customer applied, `SAVE10` or `FLAT100`
3. which payment method the customer chose, card or UPI
4. the payment details: the card number for a card, the UPI ID for UPI
5. the customer's email address, so the confirmation can be sent to exactly that address

Those five pieces become a class of their own, `CheckoutRequest`. The items are a list, and each item in the cart is itself an object, a `CartItem`. A cart item needs two things to be priced: its unit price and how many of it were added. If a mouse costs ₹700 and two were added, that line of the cart is worth ₹1,400, so both numbers are needed. It also carries a name, the name of the product.

The price is a `BigDecimal` rather than a `double`. The single responsibility note showed why: a `double` cannot hold most decimal amounts exactly, so money is kept in `BigDecimal`. The quantity is a whole number, an `int`.

```java
// src/checkout/badDesign/CartItem.java
package checkout.badDesign;

import java.math.BigDecimal;

public class CartItem {

    private final String name;
    private final BigDecimal price;
    private final int quantity;

    public CartItem(String name, BigDecimal price, int quantity) {
        this.name = name;
        this.price = price;
        this.quantity = quantity;
    }

    public BigDecimal getPrice() {
        return price;
    }

    public int getQuantity() {
        return quantity;
    }
}
```

```java
// src/checkout/badDesign/CheckoutRequest.java
package checkout.badDesign;

import java.util.List;

public class CheckoutRequest {

    private final List<CartItem> items;
    private final String couponCode;
    private final String paymentMethod;
    private final String paymentDetails;
    private final String email;

    public CheckoutRequest(
            List<CartItem> items,
            String couponCode,
            String paymentMethod,
            String paymentDetails,
            String email) {

        this.items = items;
        this.couponCode = couponCode;
        this.paymentMethod = paymentMethod;
        this.paymentDetails = paymentDetails;
        this.email = email;
    }

    public List<CartItem> getItems() {
        return items;
    }

    public String getCouponCode() {
        return couponCode;
    }

    public String getPaymentMethod() {
        return paymentMethod;
    }

    public String getPaymentDetails() {
        return paymentDetails;
    }

    public String getEmail() {
        return email;
    }
}
```

The coupon code, payment method and payment details are all plain strings, to keep the example simple. The class has a constructor that sets every field and a getter for each one.

`placeOrder` finally returns an `Order`. `Order` is a model class, the kind the single responsibility note introduced (also called a POJO): a class whose only job is to hold data, here the data that would be stored in the database for one order. An order has an ID, kept as an `int` for now, though a `long` or a `String` would also do; a total amount; and the customer's email address.

```java
// src/checkout/badDesign/Order.java
package checkout.badDesign;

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
}
```

### The class diagram of the existing code

Drawing the code's class diagram is the second step, and it raises one real decision: how should the link between `CheckoutRequest` and `CartItem` be drawn? The dependency inversion note recalled how class diagrams grade a has-a link: **association** when one class simply holds a reference to another, **aggregation** when it holds parts that can exist on their own, **composition** when the parts cannot exist without the whole.

A checkout request holds a list of cart items, so the link is has-a, and one request has many cart items. Composition is ruled out: a cart item does not belong to the request in that strong sense. The request is only a request, a message that arrives and is gone, and a cart item can exist without it. Aggregation is defensible, since the request does store the list. The diagram uses plain association, the simplest grade that is true.

`CheckoutService` and `CheckoutRequest` are linked differently. `placeOrder` receives the request as a parameter and does not keep it, so this is the weakest link, a dependency, labelled **uses**. And `placeOrder` creates the `Order` it returns.

```mermaid
classDiagram
    direction LR
    class CheckoutService:::broken {
        -orders: Map~Integer, Order~
        -nextId: int
        +placeOrder(request: CheckoutRequest) Order
        +findOrder(id: int) Order
    }
    class CheckoutRequest:::actor {
        -items: List~CartItem~
        -couponCode: String
        -paymentMethod: String
        -paymentDetails: String
        -email: String
    }
    class CartItem:::actor {
        -name: String
        -price: BigDecimal
        -quantity: int
    }
    class Order:::inert {
        <<model>>
        -id: int
        -total: BigDecimal
        -email: String
    }
    CheckoutService ..> CheckoutRequest : uses
    CheckoutService ..> Order : creates
    CheckoutRequest "1" --> "*" CartItem : has
    classDef broken fill:#7a1f1f,stroke:#b03030,stroke-width:1.5px,color:#fff
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    classDef inert fill:#3a3a3a,stroke:#5a5a5a,stroke-width:1.5px,color:#fff
```

Two labels in the diagram are new. `<<model>>` above `Order` is a **stereotype**, a word in double angle brackets that says what kind of class this is, the way `<<interface>>` marks an interface; here it marks a model class. The `1` and `*` at the two ends of the has link are **multiplicities**: how many objects on each side take part. One checkout request has any number of cart items, `*` meaning zero or more.

Four classes in all. `CheckoutService` does all the work: it takes a `CheckoutRequest`, which holds strings and a list of cart items, each with a price and a quantity, and it returns an `Order`.

### placeOrder, step by step

```java
// src/checkout/badDesign/CheckoutService.java
package checkout.badDesign;

import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.HashMap;
import java.util.Map;

public class CheckoutService {

    private final Map<Integer, Order> orders = new HashMap<>();
    private int nextId = 1;

    public Order placeOrder(CheckoutRequest request) {

        if (request.getItems() == null || request.getItems().isEmpty()) {
            throw new IllegalArgumentException("Cart is empty");
        }

        // Step 1: Calculate subtotal
        BigDecimal subtotal = BigDecimal.ZERO;

        for (CartItem item : request.getItems()) {
            subtotal = subtotal.add(
                    item.getPrice().multiply(BigDecimal.valueOf(item.getQuantity())));
        }

        // Step 2: Apply discount
        BigDecimal discount = BigDecimal.ZERO;

        if ("SAVE10".equals(request.getCouponCode())) {
            discount = subtotal.multiply(new BigDecimal("0.10"))
                    .setScale(2, RoundingMode.HALF_UP);
        } else if ("FLAT100".equals(request.getCouponCode())) {
            discount = new BigDecimal("100.00");
        }

        BigDecimal total = subtotal.subtract(discount).max(BigDecimal.ZERO);

        // Step 3: Process payment
        if ("CARD".equals(request.getPaymentMethod())) {

            if (request.getPaymentDetails() == null ||
                    !request.getPaymentDetails().startsWith("card_")) {
                throw new IllegalArgumentException("Invalid card token");
            }

            System.out.println("Charging card: " + total);

        } else if ("UPI".equals(request.getPaymentMethod())) {

            if (request.getPaymentDetails() == null ||
                    !request.getPaymentDetails().contains("@")) {
                throw new IllegalArgumentException("Invalid UPI ID");
            }

            System.out.println("Collecting UPI payment: " + total);

        } else {
            throw new IllegalArgumentException(
                    "Unsupported payment method"
            );
        }

        // Step 4: Save order
        Order order = new Order(nextId++, total, request.getEmail());
        orders.put(order.getId(), order);

        System.out.println("Order saved: " + order.getId());

        // Step 5: Send confirmation
        System.out.println("Sending confirmation email to: " + request.getEmail());

        return order;
    }

    public Order findOrder(int id) {
        return orders.get(id);
    }
}
```

**The order store.** At the top, `orders` is a `Map<Integer, Order>`: the key is an order's ID and the value is the whole `Order`. It holds every order placed so far. In a real system orders would go to a database; the map only imitates one, and an order can be fetched back by its ID. `nextId` gives each order a unique ID. It starts at 1, so the first order gets ID 1 and the counter moves on, the second gets 2, the third 3, and so on.

**Validation.** The method first checks the request. If the list of items is `null` or empty, the cart is empty, and it throws `IllegalArgumentException` with the message `Cart is empty`.

**Step 1, the subtotal.** It starts a running total at zero and loops through the cart's items. For each item it multiplies the price by the quantity and adds the result to the running total. For the running order, two mice at ₹700 make ₹1,400, the keyboard at ₹1,500 adds ₹1,500 more, and the subtotal ends up holding the price of the whole cart, ₹2,900. A `BigDecimal` cannot be changed once created: `add` returns a new `BigDecimal` and leaves the old one as it was, which is why each result is assigned back to `subtotal`. `BigDecimal.valueOf` turns the `int` quantity into a `BigDecimal` so the two can be multiplied.

**Step 2, the discount.** The discount starts at zero. The method then compares the request's coupon code with the codes it knows. If it is `SAVE10`, the discount is 10% of the subtotal, so a ₹100 subtotal gets ₹10 off. If it is `FLAT100`, the discount is ₹100 whatever the subtotal. With `BigDecimal`, 10% of a price can come out with more decimal places than a currency has: 10% of ₹1,234.55 is 123.4550 exactly. `setScale(2, RoundingMode.HALF_UP)` rounds it to two decimal places, the way money is written, giving ₹123.46. That rounding rule is a business decision, and here it is made in one line.

The total is then the subtotal minus the discount, with a guard. `max(BigDecimal.ZERO)` keeps the larger of the two values, so a negative total becomes zero. Without it, a customer who spent less than ₹100 and applied `FLAT100` would get a negative total: the company would owe the customer money. Real coupons usually carry conditions as well, such as `FLAT100` applying only above a minimum purchase. Business rules like that change all the time, and the example keeps them out so the flow stays in focus.

**Step 3, the payment.** The method checks the request's payment method. If it is `CARD`, it validates the payment details. Card details here are a token, a stand-in for the card number that the system is assumed to store starting with `card_`; if the details are `null` or do not start with `card_`, it throws `Invalid card token`. Otherwise it prints `Charging card` with the amount. In a real system, that line is where a payment gateway, which the dependency inversion note described as a company processing card and UPI payments for other businesses, would be called to actually charge the card. If the method is `UPI`, the check is that the details are not `null` and contain `@`, because every UPI ID does; otherwise it throws `Invalid UPI ID`. Anything other than card or UPI throws `Unsupported payment method`, since those were the only two allowed.

**Step 4, saving the order.** An `Order` is created with three things: the ID, the total and the email. The ID is `nextId++`, which uses the current value and then increments it, so the first order is 1, the next 2. The order is put into the map with its ID as the key. A real application would store it in a database such as MySQL or MongoDB. It prints `Order saved` with the ID.

**Step 5, the confirmation.** The customer is to be notified, and that too is imitated by printing `Sending confirmation email to:` with the request's email address.

Finally `placeOrder` returns the order. `findOrder` takes an ID and returns that order from the map. Nothing calls it yet; it is there for when an order has to be looked up.

### Running it

`Main` imitates the whole flow. It builds the list of cart items, a keyboard at ₹1,500 and two mice at ₹700, wraps them in a `CheckoutRequest` with the `SAVE10` coupon, UPI, the UPI ID `rahul@upi` and the email `rahul@example.com`, creates a `CheckoutService` and calls `placeOrder`. It then tries two harder cases: a single ₹80 mouse pad with the `FLAT100` coupon, and a payment method nobody wrote a branch for.

```java
// src/checkout/badDesign/Main.java
package checkout.badDesign;

import java.math.BigDecimal;
import java.util.List;

public class Main {

    public static void main(String[] args) {

        List<CartItem> items = List.of(
                new CartItem("Keyboard", new BigDecimal("1500.00"), 1),
                new CartItem("Mouse", new BigDecimal("700.00"), 2)
        );

        CheckoutRequest request = new CheckoutRequest(
                items,
                "SAVE10",
                "UPI",
                "rahul@upi",
                "rahul@example.com"
        );

        CheckoutService checkoutService = new CheckoutService();

        Order order = checkoutService.placeOrder(request);

        System.out.println("Order placed: " + order.getId());
        System.out.println("Final amount: " + order.getTotal());

        // A coupon worth more than the cart: the total stops at zero
        CheckoutRequest smallCart = new CheckoutRequest(
                List.of(new CartItem("Mouse pad", new BigDecimal("80.00"), 1)),
                "FLAT100", "CARD", "card_4242", "rahul@example.com");

        System.out.println("Final amount: " + checkoutService.placeOrder(smallCart).getTotal());

        // A payment method nobody wrote a branch for
        CheckoutRequest walletRequest = new CheckoutRequest(
                items, "SAVE10", "WALLET", "wallet_rahul", "rahul@example.com");

        try {
            checkoutService.placeOrder(walletRequest);
        } catch (IllegalArgumentException e) {
            System.out.println("Checkout failed: " + e.getMessage());
        }
    }
}
```

```text
Collecting UPI payment: 2610.00
Order saved: 1
Sending confirmation email to: rahul@example.com
Order placed: 1
Final amount: 2610.00
Charging card: 0
Order saved: 2
Sending confirmation email to: rahul@example.com
Final amount: 0
Checkout failed: Unsupported payment method
```

The arithmetic checks out. The keyboard is ₹1,500 and the two mice ₹1,400, so the subtotal is ₹2,900; 10% off leaves 0.9 of it, ₹2,610. The order is saved with ID 1, the confirmation goes to the customer's address, and the order's ID and total are printed. The mouse pad shows the guard working: ₹80 minus ₹100 would be −₹20, and the total stops at 0 instead. A `BigDecimal` keeps the number of decimal places it was given, and `BigDecimal.ZERO` has none, which is why that total prints as `0` rather than `0.00`. The wallet request is rejected, because only card and UPI have branches.

## Does it work, and is it well designed?

At this point there is no right to look at the code and simply declare it bad. A reason is needed. The requirements have not changed yet, and for requirements this small, this much code may well be enough. So the questions come in two kinds.

| | Functional correctness | Design quality |
|---|---|---|
| The question | does the code do what it is supposed to do? | how easily can the code accommodate changes? |
| Asked of this code | does the code work? is the discount calculated properly? can a customer place an order? | can a new payment method be added easily? a new discount coupon? can it be tested easily? |
| The answer here | yes, to all three | no, to all three |

Functionally the code is correct: every requirement is met and the run above proves it. On design quality the answer is no, and the word easily needs care. Adding a payment method is not hard in the sense of typing: it is one more `else if`. What makes it hard is that the `else if` goes inside an existing, working class. At first that looks convenient, one file to edit, but each edit makes `CheckoutService` more complicated, and each edit means the whole method must be tested again. Any change to code goes through testing, and a developer checks a change with **unit tests**, which the dependency inversion note described as tests of one class on its own. Change anything in `placeOrder` and the unit tests have to prove all of it again: that the discount is still right, that payment still works, and so on.

Now picture a team. Developer A is adding a payment method. Developer B is adding a discount coupon. Developer C is adding a new kind of notification, SMS alongside email. All three are editing the same class, often the same method. When each one opens a **pull request**, a request to merge their changes into the shared code, the edits collide: version control finds two changes to the same lines that it cannot combine on its own, a **merge conflict**, and someone has to resolve it by hand. Then the whole class is unit-tested again, three times over.

```mermaid
flowchart LR
    A["Developer A<br/>new payment method"] -->|"edits"| CS["CheckoutService.placeOrder"]
    B["Developer B<br/>new discount coupon"] -->|"edits"| CS
    C["Developer C<br/>SMS notification"] -->|"edits"| CS
    CS --> M["merge conflicts,<br/>whole class retested each time"]
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef broken fill:#7a1f1f,stroke:#b03030,stroke-width:1.5px,color:#fff
    class A,B,C actor
    class CS step
    class M broken
```

Every likely change lands in the same place:

| New requirement | Change needed in the existing design |
|---|---|
| a new coupon, say `FESTIVE20` | another branch in the discount logic of `CheckoutService` |
| wallet payments | another payment branch, with its validation, in `CheckoutService` |
| a different email provider | edit the confirmation step in `CheckoutService` |
| a database instead of the in-memory map | replace the storage code owned by `CheckoutService` |

These are independent changes, and they all lead back to one class. The conclusion: the code is functionally correct and its design quality is poor. It needs refactoring.

## Identifying the problems

Before refactoring, the problems are named one by one, with the principle each one breaks, so that each fix can be argued for. Reduced to its steps, `placeOrder` does seven things:

1. validate the cart
2. calculate the subtotal
3. apply the discount
4. process the payment
5. save the order
6. send the confirmation
7. return the order

### Too many reasons to change

The first problem is the first principle. Recall the Single Responsibility Principle as one class, one reason to change. `CheckoutService` has many:

| If this changes | `placeOrder` must be edited at |
|---|---|
| how the subtotal is worked out, say tax is added on top of price times quantity | calculating the subtotal |
| a new coupon arrives | applying the discount |
| a new payment method arrives, a wallet alongside card and UPI | processing the payment |
| orders move from the in-memory map to a SQL database | saving the order |
| the confirmation channel changes | sending the confirmation |

Too many reasons to change: the Single Responsibility Principle is broken.

### Open for modification

Look again at the discount step. Each new coupon means a new condition: `SAVE20` tomorrow, a Diwali offer, `DIWALI40`, the day after. Recall the Open-Closed Principle: a class should be open for extension and closed for modification. This class is open for modification instead.

> [!question] Are conditionals the problem?
> No. A few conditions are normal, and nothing is wrong with an `if` as such. The problem is that coupons arrive often and old ones cannot simply be deleted, so every new code makes an already large structure larger, and testing it harder. Coupons and payment methods are exactly the things expected to keep growing, which is what makes them candidates for a design that grows by adding classes.

The same is true of the payment step, which is another chain of conditions on a type.

### It knows too much

Stay with the payment step. `CheckoutService` knows how each kind of payment works: that a card token starts with `card_`, how a card gets charged, when to throw for a bad UPI ID, how UPI is collected. Here charging is one printed line, but in real code the whole card-charging logic and the payment gateway integration would sit there. `CheckoutService` simply has too much information.

That is the Dependency Inversion Principle's territory. Recall its first rule: high-level modules should not depend on low-level modules, and both should depend on abstractions. `CheckoutService` is a high-level module, because it holds the business logic of checkout. There are no separate low-level classes yet: how a card or UPI payment is carried out is written straight into the high-level class. That work does not belong there; `CheckoutService` should not care how a card payment happens or how a UPI payment happens. So the first move will be to pull those responsibilities out into classes of their own, and only then fix which way the dependency points.

Storing the order is the same. `CheckoutService` stores orders itself, so if the storage changes, say MySQL has to be integrated, the class is edited again: the Open-Closed Principle breaks, and the Dependency Inversion Principle with it, because storing an order is low-level logic living inside high-level logic. The overlap note gave the reason the two break together: if open-closed is the goal, dependency inversion is the process that reaches it. The confirmation step is the same again: if the way confirmations are sent changes, `CheckoutService` changes.

The confirmation step has one more problem, and it is not about which class owns it. Today it prints a line. A real version would talk to an email provider and try to send an email, and that code could throw an exception. An uncaught exception stops the method: nothing after it runs, and the caller sees `placeOrder` fail. But by then the payment has been taken and the order stored. Should an order be cancelled because its confirmation email did not go out? Certainly not. The notification can be retried later. Some steps have to happen in order and finish before checkout carries on, the payment before the order is saved, for instance; others do not. Sending the confirmation should be **asynchronous**: handed off to run separately, so that checkout does not wait for it or fail with it. That is usually done with a message queue, such as Kafka, a platform that carries messages between services. This example does not add one, but in any design discussion it is worth saying that the confirmation step should not be able to fail the order. The last of the four notes runs exactly that failure.

### Testing is complicated

The fourth problem follows from the others. Change the subtotal logic and the whole class has to be tested. Change how orders are saved and the whole class has to be tested. Every time, all of it. A discount test should not have to run the whole checkout path, a payment test should not have to create orders, and a checkout test should not need a live email provider.

### Three principles broken

```mermaid
flowchart LR
    P1["Too many reasons to change"] --> SRP["Single Responsibility"]
    P2["Open for modification<br/>coupons, payments, storage"] --> OCP["Open-Closed"]
    P3["It knows too much<br/>payment, storage, notification"] --> DIP["Dependency Inversion"]
    P2 --> DIP
    P4["Testing is complicated"] --> ALL["follows from<br/>all three"]
    classDef broken fill:#7a1f1f,stroke:#b03030,stroke-width:1.5px,color:#fff
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    class P1,P2,P3,P4 broken
    class SRP,OCP,DIP mech
    class ALL step
```

So the four problems are too many reasons to change, open for modification, it knows too much, and testing is complicated, and three principles are broken outright: single responsibility, open-closed and dependency inversion.

> [!note] Why Liskov and interface segregation are not on the list
> The Liskov Substitution Principle is about a subtype standing in for its parent, and this code has no subtypes at all: there is nothing to substitute. The Interface Segregation Principle is about interfaces too wide for their users, and this code has no interfaces. Both become live once the code is split into classes and interfaces, and the refactoring will show where each one could break.

The design objective follows from the diagnosis: keep the checkout workflow stable, and confine each change to the class that owns the behaviour being changed.
