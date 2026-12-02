The previous note set the goal: loose coupling between classes and high cohesion inside each one. The first SOLID principle, the **Single Responsibility Principle** or SRP, is the most direct route to high cohesion. As usual, the problem comes first.

## A billing system in one class

You are asked to build a small billing system, the kind that sits inside any app that bills customers: an e-commerce site, a food delivery app such as Swiggy or Zomato, or a ride-hailing app such as Uber or Ola. It has three jobs:

1. Calculate an invoice's total: the price plus 18% tax.
2. Save the invoice to the database, here MySQL.
3. Email the invoice to the customer.

Forget every design principle and use only the object-oriented basics, and the natural first design is one class with one method per job:

```java
// src/srp/badDesign/InvoiceManager.java
package srp.badDesign;

public class InvoiceManager {

    public double calculateTotal(double price) {
        double tax = price * 0.18;
        return price + tax;
    }

    public void saveInvoice(double total) {
        System.out.println("Saving invoice to MySQL with total: " +
                total);
    }

    public void sendInvoiceEmail(double total, String email) {

        System.out.println("Sending invoice of " + total
                + " to " + email);
    }
}
```

Each method prints instead of talking to a real database or mail server, which is enough to follow the flow. Call the three methods in turn with a price of 100 and the customer email `asha@example.com` (the `Main` that does this is shown further down, where it runs the bad and the good design side by side):

```text
Bad design:
Total: 118.0
Saving invoice to MySQL with total: 118.0
Sending invoice of 118.0 to asha@example.com
```

Is anything wrong? It compiles, runs, and gives the right answer, and for an application this small the design causes no trouble. The trouble arrives as the application grows, because this one class now changes for three unrelated reasons, each coming from a different part of the company:

| Who asks | The change | Where it lands |
|---|---|---|
| The finance department | the tax calculation changes | `InvoiceManager.calculateTotal` |
| The database administrators | the database moves from MySQL to MongoDB, or tables are renamed | `InvoiceManager.saveInvoice` |
| The communications team | invoices go by SMS or WhatsApp instead of email | `InvoiceManager.sendInvoiceEmail` |

Three departments, three separate reasons, and every one of them means opening and editing the same class. Each edit risks breaking the other two jobs living beside it.

## The principle

> A class should have only one reason to change.

That is the official definition. A class should carry one responsibility, so that there is exactly one kind of reason to open it and edit it. Another way to put it is that a class should serve one **actor**: one person or group whose requests drive its changes. `InvoiceManager` serves three, finance, database administration and communications, which is why it breaks the principle.

A class with several reasons to change has low cohesion: its methods belong to unrelated jobs. A class with one responsibility has high cohesion, because every method in it serves that one job.

> [!warning] Single responsibility does not mean one method per class.
> This is the most common misreading. A class with a hundred methods still follows SRP if all hundred serve one responsibility. A class with only two methods breaks it if those two serve two different responsibilities. Count responsibilities, not methods. How finely to draw a responsibility is a design judgement, and the better it is drawn, the better the code follows the principle.

## Refactoring the invoice system

First, the data that every job works on becomes a class of its own: a **model class**, also called a POJO (plain old Java object), whose only purpose is to hold data, here an invoice's subtotal and the customer's email. The subtotal is a `BigDecimal`, Java's class for exact decimal arithmetic, instead of a `double`; why money needs it gets its own section at the end of this note.

```java
// src/srp/goodDesign/Invoice.java
package srp.goodDesign;

import java.math.BigDecimal;

public class Invoice {

    private final BigDecimal subtotal;
    private final String customerEmail;

    public Invoice(BigDecimal subtotal, String customerEmail) {
        this.subtotal = subtotal;
        this.customerEmail = customerEmail;
    }

    public BigDecimal getSubtotal() {
        return subtotal;
    }

    public String getCustomerEmail() {
        return customerEmail;
    }
}
```

Then each responsibility moves into a class of its own. Calculating the total is one responsibility, so it gets its own class, and it takes the whole `Invoice` rather than a bare price:

```java
// src/srp/goodDesign/InvoiceCalculator.java
package srp.goodDesign;

import java.math.BigDecimal;

public class InvoiceCalculator {

    public BigDecimal calculateTotal(Invoice invoice) {

        BigDecimal taxRate = new BigDecimal("0.18");

        BigDecimal tax = invoice.getSubtotal()
                .multiply(taxRate);

        return invoice.getSubtotal().add(tax);
    }
}
```

Storing invoices in the database is another, and a class whose job is talking to the database is conventionally called a **repository**:

```java
// src/srp/goodDesign/InvoiceRepository.java
package srp.goodDesign;

import java.math.BigDecimal;

public class InvoiceRepository {

    public void save(Invoice invoice, BigDecimal total) {

        System.out.println("Saving invoice to MySQL with total: "
                + total);
    }
}
```

Emailing the invoice is the third:

```java
// src/srp/goodDesign/InvoiceEmailSender.java
package srp.goodDesign;

import java.math.BigDecimal;

public class InvoiceEmailSender {

    public void send(Invoice invoice, BigDecimal total) {

        System.out.println("Sending invoice of " + total
                        + " to " + invoice.getCustomerEmail());
    }
}
```

Something still has to run the three in order. That is a fourth class, an **orchestration class**: its job is to coordinate the others, calling each in turn and passing results along.

```java
// src/srp/goodDesign/InvoiceService.java
package srp.goodDesign;

import java.math.BigDecimal;

public class InvoiceService {

    private final InvoiceCalculator calculator;
    private final InvoiceRepository repository;
    private final InvoiceEmailSender emailSender;

    public InvoiceService(InvoiceCalculator calculator,
                          InvoiceRepository repository,
                          InvoiceEmailSender emailSender) {

        this.calculator = calculator;
        this.repository = repository;
        this.emailSender = emailSender;
    }

    public void issueInvoice(Invoice invoice) {
        BigDecimal total = calculator.calculateTotal(invoice);
        repository.save(invoice, total);
        emailSender.send(invoice, total);
    }
}
```

`issueInvoice` asks the calculator for the total, hands the invoice and total to the repository to save, then hands them to the email sender. `main` builds the service once and calls that one method:

```java
// src/srp/Main.java
package srp;

import srp.badDesign.InvoiceManager;
import srp.goodDesign.*;

import java.math.BigDecimal;

public class Main {
    public static void main(String[] args) {
        System.out.println("Bad design:");
        InvoiceManager invoiceManager = new InvoiceManager();
        double total = invoiceManager.calculateTotal(100);
        System.out.println("Total: " + total);
        invoiceManager.saveInvoice(total);
        invoiceManager.sendInvoiceEmail(total, "asha@example.com");

        System.out.println("Good design:");
        InvoiceService invoiceService = new InvoiceService(new InvoiceCalculator(),
                new InvoiceRepository(), new InvoiceEmailSender());
        invoiceService.issueInvoice(new Invoice(new BigDecimal("100"), "asha@example.com"));
    }
}
```

```text
Bad design:
Total: 118.0
Saving invoice to MySQL with total: 118.0
Sending invoice of 118.0 to asha@example.com
Good design:
Saving invoice to MySQL with total: 118.00
Sending invoice of 118.00 to asha@example.com
```

The same result, 118, now produced by four focused classes. The bad design prints `118.0` and the good one `118.00` because of the switch to `BigDecimal`, which remembers how many decimal places a number has: `100` has none and `0.18` has two, so the tax comes out as `18.00` and the total keeps both places.

```mermaid
classDiagram
    direction LR
    class InvoiceService:::mech {
        -calculator: InvoiceCalculator
        -repository: InvoiceRepository
        -emailSender: InvoiceEmailSender
        +issueInvoice(invoice: Invoice) void
    }
    class InvoiceCalculator:::good {
        +calculateTotal(invoice: Invoice) BigDecimal
    }
    class InvoiceRepository:::good {
        +save(invoice: Invoice, total: BigDecimal) void
    }
    class InvoiceEmailSender:::good {
        +send(invoice: Invoice, total: BigDecimal) void
    }
    class Invoice:::inert {
        -subtotal: BigDecimal
        -customerEmail: String
    }
    InvoiceService --> InvoiceCalculator : has
    InvoiceService --> InvoiceRepository : has
    InvoiceService --> InvoiceEmailSender : has
    InvoiceCalculator ..> Invoice : uses
    InvoiceRepository ..> Invoice : uses
    InvoiceEmailSender ..> Invoice : uses
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef inert fill:#3a3a3a,stroke:#5a5a5a,stroke-width:1.5px,color:#fff
```

The service holds the three workers in fields (has-a, a solid line), and each worker only receives an `Invoice` as an argument for the length of one call (uses, a dependency, the dashed arrow).

Now replay the three requests. A tax change edits `InvoiceCalculator` and nothing else. A database change edits `InvoiceRepository` and nothing else. Switching to SMS replaces `InvoiceEmailSender`. Each class has one reason to change.

Each class can still grow. `InvoiceCalculator` might gain helper methods for a bonus or a discount, and `InvoiceRepository` might gain `findInvoiceByNumber` and every other database query about invoices. Those additions keep SRP, because they serve the responsibility the class already has.

> [!question] Doesn't `InvoiceService` break SRP, since it calls all three?
> No. Its one responsibility is coordination: it delegates, passing each piece of work on to the class responsible for it, and contains none of that work itself. A tax change, a database change or a channel change does not touch it. Some class has to act as the manager that runs the request, and that is a responsibility of its own.

> [!tip] Switching channels could go one step further.
> An `InvoiceSmsSender` and an `InvoiceWhatsAppSender` would each be a new class beside `InvoiceEmailSender`. Putting them behind a common interface, as the previous note did with `NotificationService`, would let `InvoiceService` take any of them. That is left out here to keep the example about one principle.

## Why `BigDecimal` for money

The good design switched from `double` to `BigDecimal`. The reason is that `double` stores numbers in binary, and most decimal fractions, 0.1 among them, have no exact binary form:

```java
// src/srp/MoneyDemo.java
package srp;

import java.math.BigDecimal;

public class MoneyDemo {
    public static void main(String[] args) {
        double a = 0.10, b = 0.20;
        System.out.println("double:     0.10 + 0.20 = " + (a + b));
        System.out.println("BigDecimal: 0.10 + 0.20 = " + new BigDecimal("0.10").add(new BigDecimal("0.20")));

        double price = 19.99;
        System.out.println("double:     19.99 with 18% tax = " + (price + price * 0.18));
        BigDecimal exact = new BigDecimal("19.99");
        System.out.println("BigDecimal: 19.99 with 18% tax = " + exact.add(exact.multiply(new BigDecimal("0.18"))));
    }
}
```

```text
double:     0.10 + 0.20 = 0.30000000000000004
BigDecimal: 0.10 + 0.20 = 0.30
double:     19.99 with 18% tax = 23.588199999999997
BigDecimal: 19.99 with 18% tax = 23.5882
```

With `double`, 0.10 plus 0.20 is not 0.30, and a 19.99 invoice with tax comes out as 23.588199999999997. Over thousands of invoices those errors become money that does not add up. `BigDecimal` keeps every digit exact, which is why currency is handled with it. The values are created from strings, `new BigDecimal("0.10")`, because creating them from a `double` would copy the binary error in.

| SRP guarantees | It does not guarantee |
|---|---|
| A change from one source (finance, the database, communications) touches one class | That responsibilities are drawn well: that is a judgement, and drawing them too finely scatters one job across many classes |
| Each class can be tested on its own, with nothing unrelated alongside it | That the classes are loosely coupled: `InvoiceService` receives its workers through its constructor, but still names their three concrete classes rather than interfaces |
