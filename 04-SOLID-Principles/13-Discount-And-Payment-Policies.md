After the single responsibility refactoring, every change to the checkout lands in one class. But two of those classes are still chains of conditions: `DiscountCalculator` compares the coupon code with every code it knows, and `PaymentService` compares the payment method with every method it knows. Each new coupon or payment method still means editing a working class. This note applies the Open-Closed Principle to both, then uses the new design to show where the Liskov and interface segregation principles could break.

## Discounts: from conditions to policies

Recall the open-closed fix from its own note: when code chooses behaviour with an if-else on a type, the type becomes an interface and each case becomes a class implementing it. Every branch of the discount logic does the same job, calculating a discount, in its own way. `SAVE10` takes 10% off and `FLAT100` takes ₹100 off, but both are working out a discount. So the job becomes an interface, `DiscountPolicy`, and each coupon becomes a class implementing it. `DiscountCalculator` stops calculating discounts itself and talks to the interface instead.

A first sketch gives the interface one method, `calculateDiscount`, and gives `DiscountCalculator` a field holding one `DiscountPolicy`, set through its constructor. That runs into a question at once. Which policy should be passed in? It depends on the coupon code, and the coupon code only arrives with each request, at runtime: one customer applies `SAVE10`, the next `FLAT100`. Something still has to match the code to the policy, and the old code did that matching with its `if`.

So the calculator cannot hold one policy. It has to know every coupon that can currently be applied, so it holds a **list** of all the active policies. And to choose from the list, each policy has to be able to say whether a given code is its own. That is a second method, `supports`, which returns `true` or `false`. The discount system has two jobs, finding which policy handles the coupon and running that policy's calculation, and the interface has one method for each:

```java
// src/checkout/ocp/DiscountPolicy.java
package checkout.ocp;

import java.math.BigDecimal;

public interface DiscountPolicy {

    boolean supports(String couponCode);

    BigDecimal calculateDiscount(BigDecimal subtotal);
}
```

`supports` takes a coupon code. `calculateDiscount` takes the subtotal, because that is what a discount is calculated from. The old method needed both the coupon code and the subtotal, and now each method takes the one it needs. Each coupon is a class:

```java
// src/checkout/ocp/Save10Discount.java
package checkout.ocp;

import java.math.BigDecimal;
import java.math.RoundingMode;

public class Save10Discount implements DiscountPolicy {

    @Override
    public boolean supports(String couponCode) {
        return "SAVE10".equals(couponCode);
    }

    @Override
    public BigDecimal calculateDiscount(BigDecimal subtotal) {
        return subtotal.multiply(new BigDecimal("0.10"))
                .setScale(2, RoundingMode.HALF_UP);
    }
}
```

```java
// src/checkout/ocp/Flat100Discount.java
package checkout.ocp;

import java.math.BigDecimal;

public class Flat100Discount implements DiscountPolicy {

    @Override
    public boolean supports(String couponCode) {
        return "FLAT100".equals(couponCode);
    }

    @Override
    public BigDecimal calculateDiscount(BigDecimal subtotal) {
        return new BigDecimal("100.00");
    }
}
```

`Save10Discount` supports exactly the code `SAVE10` and returns 10% of the subtotal, rounded to two decimal places. `Flat100Discount` supports `FLAT100` and returns ₹100. The calculator holds the list:

```java
// src/checkout/ocp/DiscountCalculator.java
package checkout.ocp;

import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.List;

public class DiscountCalculator {

    private final List<DiscountPolicy> policies;

    public DiscountCalculator(List<DiscountPolicy> policies) {
        this.policies = new ArrayList<>(policies);
    }

    public BigDecimal calculateDiscount(BigDecimal subtotal,
                                       String couponCode) {

        for (DiscountPolicy policy : policies) {

            if (policy.supports(couponCode)) {
                return policy.calculateDiscount(subtotal);
            }
        }

        return BigDecimal.ZERO;
    }
}
```

The constructor copies the list it is given into a new `ArrayList`, so the calculator keeps its own list. `calculateDiscount` keeps the same two parameters it had before. It goes through the policies one at a time and asks each one whether it supports this coupon code. Say the code is `SAVE10`. `Save10Discount` is asked first and says yes, so `policy.supports(couponCode)` is `true`, and the calculator calls that same policy's `calculateDiscount` and returns what it gives back. Had `Save10Discount` said no, the calculator would ask `Flat100Discount`, then any other policy on the list. If no policy supports the code, no active coupon matches and the discount is zero. If two policies ever claimed the same code, the first one on the list would win.

```mermaid
flowchart LR
    DC["DiscountCalculator<br/>calculateDiscount(2900.00, SAVE10)"] --> Q1{"Save10Discount<br/>supports SAVE10?"}
    Q1 -->|"yes"| R1["return 10% of 2900.00<br/>= 290.00"]
    Q1 -->|"no"| Q2{"Flat100Discount<br/>supports it?"}
    Q2 -->|"no, and no other<br/>policy does"| R0["return 0"]
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef inert fill:#3a3a3a,stroke:#5a5a5a,stroke-width:1.5px,color:#fff
    class DC mech
    class Q1,Q2 step
    class R1 good
    class R0 inert
```

The calculator no longer contains a single percentage or flat amount; the rules live in the policy classes. Now imagine the marketing team introduces `FESTIVE20`, 20% off. `DiscountCalculator` does not need to be touched. A new class implements `DiscountPolicy` and overrides its two methods:

```java
// src/checkout/ocp/Festive20Discount.java
package checkout.ocp;

import java.math.BigDecimal;
import java.math.RoundingMode;

public class Festive20Discount implements DiscountPolicy {

    @Override
    public boolean supports(String couponCode) {
        return "FESTIVE20".equals(couponCode);
    }

    @Override
    public BigDecimal calculateDiscount(BigDecimal subtotal) {
        return subtotal.multiply(new BigDecimal("0.20"))
                .setScale(2, RoundingMode.HALF_UP);
    }
}
```

and the new policy is added to the list passed to the calculator when the application is assembled. Adding a coupon now means adding a class and registering it. `SAVE20` would be the same: a `Save20Discount` that supports `SAVE20` and returns 20% of the subtotal.

```mermaid
classDiagram
    direction BT
    class DiscountPolicy:::mech {
        <<interface>>
        +supports(couponCode: String) boolean
        +calculateDiscount(subtotal: BigDecimal) BigDecimal
    }
    class Save10Discount:::good {
        +supports(couponCode: String) boolean
        +calculateDiscount(subtotal: BigDecimal) BigDecimal
    }
    class Flat100Discount:::good {
        +supports(couponCode: String) boolean
        +calculateDiscount(subtotal: BigDecimal) BigDecimal
    }
    class Festive20Discount:::step {
        +supports(couponCode: String) boolean
        +calculateDiscount(subtotal: BigDecimal) BigDecimal
    }
    class DiscountCalculator:::actor {
        -policies: List~DiscountPolicy~
        +calculateDiscount(subtotal: BigDecimal, couponCode: String) BigDecimal
    }
    DiscountPolicy <|.. Save10Discount : implements
    DiscountPolicy <|.. Flat100Discount : implements
    DiscountPolicy <|.. Festive20Discount : implements
    DiscountCalculator --> DiscountPolicy : has a list of
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
```

Implementing an interface is drawn, as in the coupling note, with a dashed line ending in a hollow triangle at the interface. `Festive20Discount`, the amber box, is the coupon added afterwards; nothing else in the diagram changed to admit it.

## Payments: from conditions to processors

`PaymentService` gets the same treatment. Rather than handling every kind of payment itself, it should depend on an interface, `PaymentProcessor`, with each way of paying as a class implementing it. The name is the one the open-closed note used, but the roles are reversed: there `PaymentProcessor` was the class that took a `PaymentMethod` interface; here `PaymentProcessor` is the interface, and `PaymentService` is the class that uses it. Tomorrow's wallet, alongside card and UPI, should then be a new class and not an edit. And since `PaymentService` now depends on an abstraction instead of carrying the payment logic, the dependency inversion principle is being followed at the same time. The overlap note said open-closed is the goal and dependency inversion the process; here one change reaches both.

A first sketch gives the interface one method, `pay`, which needs the payment details and the amount, and gives `PaymentService` one `PaymentProcessor` passed in from outside. It hits the same question as the discounts. Which processor? It depends on the payment method, which arrives with each request. So `PaymentService` keeps all the processors, and each processor gets an extra method, `method()`, that says which payment method it handles: the card processor answers `CARD`, the UPI processor answers `UPI`.

```java
// src/checkout/ocp/PaymentProcessor.java
package checkout.ocp;

import java.math.BigDecimal;

public interface PaymentProcessor {

    String method();

    void pay(String paymentDetails, BigDecimal amount);
}
```

```java
// src/checkout/ocp/CardPaymentProcessor.java
package checkout.ocp;

import java.math.BigDecimal;

public class CardPaymentProcessor implements PaymentProcessor {

    @Override
    public String method() {
        return "CARD";
    }

    @Override
    public void pay(String details, BigDecimal amount) {

        if (details == null || !details.startsWith("card_")) {
            throw new IllegalArgumentException("Invalid card token");
        }

        System.out.println("Charging card: " + amount);
    }
}
```

```java
// src/checkout/ocp/UpiPaymentProcessor.java
package checkout.ocp;

import java.math.BigDecimal;

public class UpiPaymentProcessor implements PaymentProcessor {

    @Override
    public String method() {
        return "UPI";
    }

    @Override
    public void pay(String details, BigDecimal amount) {

        if (details == null || !details.contains("@")) {
            throw new IllegalArgumentException("Invalid UPI ID");
        }

        System.out.println("Collecting UPI payment: " + amount);
    }
}
```

Each `pay` is exactly what its branch in the old `if` used to do: the same validation, the same exception, the same printed line. The two classes share a contract and behave differently behind it, which is ordinary runtime polymorphism.

`PaymentService` could keep them in a list and do what the discount calculator does: for each payment, loop through the list, call `method()` on each processor until one returns the method that came with the request, and call that one's `pay`. It works, but every payment scans the list. A better structure is a **map**, built once in the constructor:

```java
// src/checkout/ocp/PaymentService.java
package checkout.ocp;

import java.math.BigDecimal;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

public class PaymentService {

    private final Map<String, PaymentProcessor> processors = new HashMap<>();

    public PaymentService(List<PaymentProcessor> availableProcessors) {

        for (PaymentProcessor processor : availableProcessors) {
            if (processors.put(processor.method(), processor) != null) {
                throw new IllegalArgumentException(
                        "Duplicate payment method: " + processor.method()
                );
            }
        }
    }

    public void processPayment(String method, String details,
                               BigDecimal amount) {

        PaymentProcessor processor = processors.get(method);

        if (processor == null) {
            throw new IllegalArgumentException(
                    "Unsupported payment method"
            );
        }

        processor.pay(details, amount);
    }
}
```

The constructor receives the list of available processors and turns it into a `Map<String, PaymentProcessor>`. Each processor's key is what its `method()` returns, and its value is the processor itself: the card processor is stored under the key `CARD`, the UPI processor under `UPI`. `processPayment` then looks the method up directly. If the method is `UPI`, `processors.get("UPI")` hands back the UPI processor object; if there is no such key, it hands back `null` and the service throws `Unsupported payment method`. Otherwise it calls that processor's `pay`. The loop is gone.

The map gives one more check for free. `Map.put` returns the value previously stored under the key, or `null` if there was none. So if two processors claim the same method, the second `put` returns the first processor, and the constructor throws `Duplicate payment method`. A mistake in assembling the application is caught the moment the service is created, not when a customer pays.

```mermaid
flowchart LR
    REQ["processPayment(UPI, rahul@upi, 2610.00)"] --> MAP["processors map<br/>CARD → CardPaymentProcessor<br/>UPI → UpiPaymentProcessor<br/>WALLET → WalletPaymentProcessor"]
    MAP -->|"get(UPI)"| UPI["UpiPaymentProcessor.pay"]
    MAP -->|"get(NETBANKING) is null"| ERR["throw Unsupported<br/>payment method"]
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef broken fill:#7a1f1f,stroke:#b03030,stroke-width:1.5px,color:#fff
    class REQ actor
    class MAP mech
    class UPI good
    class ERR broken
```

> [!note] No separate class to create the processors
> Choosing a processor here is a single map lookup, so no class whose only job is to create or pick processor objects is needed. If creating or choosing processors became more complicated, such a class could be introduced then.

Adding a wallet now touches nothing that exists. One new class implements `PaymentProcessor` and overrides its two methods:

```java
// src/checkout/ocp/WalletPaymentProcessor.java
package checkout.ocp;

import java.math.BigDecimal;

public class WalletPaymentProcessor implements PaymentProcessor {

    @Override
    public String method() {
        return "WALLET";
    }

    @Override
    public void pay(String details, BigDecimal amount) {

        if (details == null || !details.startsWith("wallet_")) {
            throw new IllegalArgumentException("Invalid wallet ID");
        }

        System.out.println("Debiting wallet: " + amount);
    }
}
```

and it is added to the list passed to `PaymentService`. The wallet's details are assumed to start with `wallet_`, the way card tokens start with `card_`.

### Running the open-closed version

`CheckoutService`, `PriceCalculator`, `OrderRepository`, `NotificationService` and the three data classes are unchanged from the previous note, apart from their package, `checkout.ocp`. `Main` registers three discount policies and three payment processors, then places four orders and makes one setup mistake on purpose:

```java
// src/checkout/ocp/Main.java
package checkout.ocp;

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

        CheckoutService checkoutService = new CheckoutService(
                new PriceCalculator(),
                new DiscountCalculator(discounts),
                new PaymentService(payments),
                new OrderRepository(),
                new NotificationService()
        );

        List<CartItem> items = List.of(
                new CartItem("Keyboard", new BigDecimal("1500.00"), 1),
                new CartItem("Mouse", new BigDecimal("700.00"), 2)
        );

        // The original checkout: same result as before
        Order first = checkoutService.placeOrder(new CheckoutRequest(
                items, "SAVE10", "UPI", "rahul@upi", "rahul@example.com"));
        System.out.println("Final amount: " + first.getTotal());

        // A new coupon and a new payment method, no existing class edited
        Order second = checkoutService.placeOrder(new CheckoutRequest(
                items, "FESTIVE20", "WALLET", "wallet_rahul", "rahul@example.com"));
        System.out.println("Final amount: " + second.getTotal());

        // An unknown coupon is no discount at all
        Order third = checkoutService.placeOrder(new CheckoutRequest(
                items, "NOSUCHCODE", "CARD", "card_4242", "rahul@example.com"));
        System.out.println("Final amount: " + third.getTotal());

        // A method nobody registered
        try {
            checkoutService.placeOrder(new CheckoutRequest(
                    items, "SAVE10", "NETBANKING", "hdfc_rahul", "rahul@example.com"));
        } catch (IllegalArgumentException e) {
            System.out.println("Checkout failed: " + e.getMessage());
        }

        // The same method registered twice
        try {
            new PaymentService(List.of(new CardPaymentProcessor(), new CardPaymentProcessor()));
        } catch (IllegalArgumentException e) {
            System.out.println("Setup failed: " + e.getMessage());
        }
    }
}
```

```text
Collecting UPI payment: 2610.00
Order saved: 1
Sending confirmation email to: rahul@example.com
Final amount: 2610.00
Debiting wallet: 2320.00
Order saved: 2
Sending confirmation email to: rahul@example.com
Final amount: 2320.00
Charging card: 2900.00
Order saved: 3
Sending confirmation email to: rahul@example.com
Final amount: 2900.00
Checkout failed: Unsupported payment method
Setup failed: Duplicate payment method: CARD
```

The original order still comes to ₹2,610.00. The second order uses the coupon and the payment method that were added afterwards: 20% off ₹2,900 is ₹580, leaving ₹2,320.00, debited from the wallet, and neither `DiscountCalculator` nor `PaymentService` was edited to allow it. An unknown coupon matches no policy, so the discount is zero and the customer pays ₹2,900.00. A payment method nobody registered is rejected, and registering the card processor twice is caught when the service is built.

```mermaid
classDiagram
    direction BT
    class PaymentProcessor:::mech {
        <<interface>>
        +method() String
        +pay(paymentDetails: String, amount: BigDecimal) void
    }
    class CardPaymentProcessor:::good
    class UpiPaymentProcessor:::good
    class WalletPaymentProcessor:::step
    class PaymentService:::actor {
        -processors: Map~String, PaymentProcessor~
        +processPayment(method: String, details: String, amount: BigDecimal) void
    }
    PaymentProcessor <|.. CardPaymentProcessor : implements
    PaymentProcessor <|.. UpiPaymentProcessor : implements
    PaymentProcessor <|.. WalletPaymentProcessor : implements
    PaymentService --> PaymentProcessor : keys each by method()
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
```

The open-closed principle now holds in both places, the coupons and the payments.

| This refactoring guarantees | It does not guarantee |
|---|---|
| a new coupon or payment method is a new class plus one line of registration, and the calculator and the service are never edited for it | that nothing else changes: whoever assembles the lists, here `Main`, still has to name the new class |
| existing, tested policies and processors are untouched when one is added | that every new case fits the contract: a payment method that cannot pay at checkout, or a policy that needs more than the subtotal, would force the interface itself to change |

The second row of that table is not hypothetical. The next two sections are what happens when a new case does not fit.

## Where Liskov could break: cash on delivery

So far nothing here breaks the Liskov Substitution Principle, but the payment design is exactly where it could. Recall the principle from its note: a child must be usable wherever its parent is expected, without breaking the guarantees clients rely on. Here the parent is the `PaymentProcessor` interface and the children are its implementations.

Wallets would fit without trouble. Now suppose the business adds **cash on delivery**, COD: the customer pays in cash when the product arrives. That is still a way of paying, so it seems natural to make it one more processor. Its `method()` returns `COD`. But what should `pay` do? With cash on delivery no payment is taken at checkout; the money is collected later, after delivery. So `pay` cannot do its job, and the usual way to refuse is to throw:

```java
// src/checkout/lsp/CashOnDeliveryProcessor.java
package checkout.lsp;

import checkout.ocp.PaymentProcessor;

import java.math.BigDecimal;

public class CashOnDeliveryProcessor implements PaymentProcessor {

    @Override
    public String method() {
        return "COD";
    }

    @Override
    public void pay(String details, BigDecimal amount) {
        throw new UnsupportedOperationException(
                "Payment is collected on delivery"
        );
    }
}
```

It compiles. Registered with the others and used for an order, it does this:

```java
// src/checkout/lsp/Main.java
package checkout.lsp;

import checkout.ocp.*;

import java.math.BigDecimal;
import java.util.List;

public class Main {

    public static void main(String[] args) {

        List<PaymentProcessor> payments = List.of(
                new CardPaymentProcessor(),
                new UpiPaymentProcessor(),
                new CashOnDeliveryProcessor()
        );

        CheckoutService checkoutService = new CheckoutService(
                new PriceCalculator(),
                new DiscountCalculator(List.of(new Save10Discount())),
                new PaymentService(payments),
                new OrderRepository(),
                new NotificationService()
        );

        List<CartItem> items = List.of(
                new CartItem("Keyboard", new BigDecimal("1500.00"), 1));

        checkoutService.placeOrder(new CheckoutRequest(
                items, "SAVE10", "COD", null, "rahul@example.com"));
    }
}
```

```text
Exception in thread "main" java.lang.UnsupportedOperationException: Payment is collected on delivery
	at checkout.lsp.CashOnDeliveryProcessor.pay(CashOnDeliveryProcessor.java:17)
	at checkout.ocp.PaymentService.processPayment(PaymentService.java:35)
	at checkout.ocp.CheckoutService.placeOrder(CheckoutService.java:50)
	at checkout.lsp.Main.main(Main.java:30)
```

`PaymentService` is the client of the interface. It was written on the understanding that any registered processor can simply be asked to `pay`, and `CheckoutService` goes on to save the order only once payment has gone through. Handed the COD processor, it calls `pay` as it would on any other, and gets an exception. Checkout fails for a payment method the business deliberately offers. That is the Liskov Substitution Principle broken: the COD processor cannot stand in for a `PaymentProcessor`.

The contract rules settle why. The fourth of them, expected failure behaviour, allows an implementation to refuse only when the contract announces that refusal. The overlap note showed an office machine whose refusal to scan was acceptable because every client was told in advance. `PaymentProcessor` announces nothing of the kind: as checkout uses it, `pay` means the payment is complete. The problem is not that cash on delivery is a bad business feature; it is that cash on delivery does not fit a contract whose use in checkout assumes payment is finished before a successful order is saved.

The fix is to keep it out of that contract. Do not make the COD processor implement `PaymentProcessor`; handle cash on delivery separately. It could have an interface of its own, but with only one kind of deferred payment there is no need. Two fuller designs are possible, and both are business decisions:

| Design | What changes |
|---|---|
| a separate checkout workflow for payment methods that collect money later | `PaymentProcessor` keeps its meaning, paid now, and deferred methods never enter that map |
| a payment result model with states such as `PAID`, `PENDING` and `FAILED` | `pay` reports what happened instead of promising completion, and checkout behaves differently for each state |

```mermaid
flowchart LR
    PS["PaymentService<br/>calls pay on any processor"] --> CARD["CardPaymentProcessor<br/>pays now"]
    PS --> UPI["UpiPaymentProcessor<br/>pays now"]
    PS --> COD["CashOnDeliveryProcessor<br/>throws: collected on delivery"]
    COD -.->|"fix: kept out of<br/>PaymentProcessor"| SEP["handled by its own<br/>checkout path"]
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef broken fill:#7a1f1f,stroke:#b03030,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    class PS actor
    class CARD,UPI good
    class COD broken
    class SEP step
```

No such requirement exists, so the checkout does not break the principle. The lesson is the one the Liskov notes kept returning to: an implementation is not compatible just because it implements the same Java interface. Its behaviour must also meet what clients expect.

## Where interface segregation could break: refunds and saved cards

The Interface Segregation Principle is not broken either, because `PaymentProcessor` has only two methods, `method` and `pay`, and every processor needs both. It can be broken just as easily. Imagine a new requirement: the platform will not only take payments but also handle **refunds**, money returned to a customer. And it will offer **saved cards**: the card's details are stored so that paying next time is quicker.

Hand that to a developer new to design and the obvious move is to put the new methods where the payment methods already are. `refund` takes a transaction ID and an amount and returns the money; `saveCard` takes the card's details and stores them. Since a processor already has `method` and `pay`, the result is one broad interface with all four:

```java
// src/checkout/isp/fat/PaymentOperations.java
package checkout.isp.fat;

import java.math.BigDecimal;

public interface PaymentOperations {

    String method();

    void pay(String paymentDetails, BigDecimal amount);

    void refund(String transactionId, BigDecimal amount);

    void saveCard(String cardToken);
}
```

As soon as these methods exist, every class implementing the interface has to override all of them, the card processor, the UPI processor and every other way of paying. The card processor can do all four. But UPI has no such thing as a saved card, so the UPI processor has to throw from `saveCard`. Refunds may not work for UPI the way they do for cards either, so it may well throw from `refund` too. A wallet would be in the same position as UPI: saving a card means nothing to it.

```java
// src/checkout/isp/fat/CardPaymentProcessor.java
package checkout.isp.fat;

import java.math.BigDecimal;

public class CardPaymentProcessor implements PaymentOperations {

    @Override
    public String method() {
        return "CARD";
    }

    @Override
    public void pay(String details, BigDecimal amount) {
        System.out.println("Charging card: " + amount);
    }

    @Override
    public void refund(String transactionId, BigDecimal amount) {
        System.out.println("Refunding " + amount + " for " + transactionId);
    }

    @Override
    public void saveCard(String cardToken) {
        System.out.println("Saving card " + cardToken);
    }
}
```

```java
// src/checkout/isp/fat/UpiPaymentProcessor.java
package checkout.isp.fat;

import java.math.BigDecimal;

public class UpiPaymentProcessor implements PaymentOperations {

    @Override
    public String method() {
        return "UPI";
    }

    @Override
    public void pay(String details, BigDecimal amount) {
        System.out.println("Collecting UPI payment: " + amount);
    }

    @Override
    public void refund(String transactionId, BigDecimal amount) {
        throw new UnsupportedOperationException(
                "Refunds not supported by this provider"
        );
    }

    @Override
    public void saveCard(String cardToken) {
        throw new UnsupportedOperationException(
                "UPI processor does not save cards"
        );
    }
}
```

Classes are being forced to override methods they never use: this is the **fat interface** of the interface segregation note. And a refund job that trusts the interface fails on the first processor that cannot refund:

```java
// src/checkout/isp/fat/Main.java
package checkout.isp.fat;

import java.math.BigDecimal;
import java.util.List;

public class Main {

    public static void main(String[] args) {

        List<PaymentOperations> processors = List.of(
                new CardPaymentProcessor(),
                new UpiPaymentProcessor()
        );

        // A refund job that trusts the interface
        for (PaymentOperations processor : processors) {
            processor.refund("TXN-501", new BigDecimal("290.00"));
        }
    }
}
```

```text
Refunding 290.00 for TXN-501
Exception in thread "main" java.lang.UnsupportedOperationException: Refunds not supported by this provider
	at checkout.isp.fat.UpiPaymentProcessor.refund(UpiPaymentProcessor.java:20)
	at checkout.isp.fat.Main.main(Main.java:18)
```

This is where the two principles meet. A fat interface pushes its implementers into unsupported methods, and the overlap note showed that whether such a method also breaks Liskov depends on what the contract announced: a refusal every client was told about is allowed. Nothing here announces one. `PaymentOperations` promises a `refund` on every processor, and the refund job relies on that promise, so the UPI processor breaks Liskov as well as interface segregation. Interface segregation addresses how broad the contract is; Liskov addresses whether each implementation fulfils it.

The fix is to break the interface by capability. `PaymentProcessor` keeps only payment. Refunds get an interface of their own, `RefundProcessor`. Saving cards gets a third, here named `CardSaver`. A class implements exactly the capabilities it has: the card processor implements all three interfaces, the UPI processor only `PaymentProcessor`.

```java
// src/checkout/isp/split/PaymentProcessor.java
package checkout.isp.split;

import java.math.BigDecimal;

public interface PaymentProcessor {

    String method();

    void pay(String paymentDetails, BigDecimal amount);
}
```

```java
// src/checkout/isp/split/RefundProcessor.java
package checkout.isp.split;

import java.math.BigDecimal;

public interface RefundProcessor {

    void refund(String transactionId, BigDecimal amount);
}
```

```java
// src/checkout/isp/split/CardSaver.java
package checkout.isp.split;

public interface CardSaver {

    void saveCard(String cardToken);
}
```

```java
// src/checkout/isp/split/CardPaymentProcessor.java
package checkout.isp.split;

import java.math.BigDecimal;

public class CardPaymentProcessor
        implements PaymentProcessor, RefundProcessor, CardSaver {

    @Override
    public String method() {
        return "CARD";
    }

    @Override
    public void pay(String details, BigDecimal amount) {
        System.out.println("Charging card: " + amount);
    }

    @Override
    public void refund(String transactionId, BigDecimal amount) {
        System.out.println("Refunding " + amount + " for " + transactionId);
    }

    @Override
    public void saveCard(String cardToken) {
        System.out.println("Saving card " + cardToken);
    }
}
```

```java
// src/checkout/isp/split/UpiPaymentProcessor.java
package checkout.isp.split;

import java.math.BigDecimal;

public class UpiPaymentProcessor implements PaymentProcessor {

    @Override
    public String method() {
        return "UPI";
    }

    @Override
    public void pay(String details, BigDecimal amount) {
        System.out.println("Collecting UPI payment: " + amount);
    }
}
```

A refund job now holds a list of `RefundProcessor`, and only processors that can refund belong in it:

```java
// src/checkout/isp/split/Main.java
package checkout.isp.split;

import java.math.BigDecimal;
import java.util.List;

public class Main {

    public static void main(String[] args) {

        CardPaymentProcessor card = new CardPaymentProcessor();
        UpiPaymentProcessor upi = new UpiPaymentProcessor();

        // Every processor can pay
        List<PaymentProcessor> payers = List.of(card, upi);
        for (PaymentProcessor processor : payers) {
            processor.pay("details", new BigDecimal("2610.00"));
        }

        // Only processors that can refund are in this list
        List<RefundProcessor> refunders = List.of(card);
        for (RefundProcessor processor : refunders) {
            processor.refund("TXN-501", new BigDecimal("290.00"));
        }
    }
}
```

```text
Charging card: 2610.00
Collecting UPI payment: 2610.00
Refunding 290.00 for TXN-501
```

And the mistake that crashed at runtime before is now caught by the compiler. A separate class, `RefundProbe`, tries to treat the UPI processor as something that can refund:

```java
// src/checkout/isp/split/RefundProbe.java
package checkout.isp.split;

public class RefundProbe {

    public static void main(String[] args) {

        RefundProcessor refunder = new UpiPaymentProcessor();
    }
}
```

```text
checkout/isp/split/RefundProbe.java:8: error: incompatible types: UpiPaymentProcessor cannot be converted to RefundProcessor
        RefundProcessor refunder = new UpiPaymentProcessor();
                                   ^
1 error
```

```mermaid
classDiagram
    direction BT
    class PaymentProcessor:::mech {
        <<interface>>
        +method() String
        +pay(paymentDetails: String, amount: BigDecimal) void
    }
    class RefundProcessor:::mech {
        <<interface>>
        +refund(transactionId: String, amount: BigDecimal) void
    }
    class CardSaver:::mech {
        <<interface>>
        +saveCard(cardToken: String) void
    }
    class CardPaymentProcessor:::good
    class UpiPaymentProcessor:::good
    PaymentProcessor <|.. CardPaymentProcessor : implements
    RefundProcessor <|.. CardPaymentProcessor : implements
    CardSaver <|.. CardPaymentProcessor : implements
    PaymentProcessor <|.. UpiPaymentProcessor : implements
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
```

That is how interface segregation would be followed if the problem arrived. It has not: the checkout has no refund or saved-card requirement, so its `PaymentProcessor` stays as it is.

> [!tip] Packages
> The checkout now has many classes, all sitting side by side in one package. A real project would not leave them at the root like that: services, repositories and model classes each go into packages of their own. The examples here keep one package per stage so each stage can be run on its own.
