The Open-Closed Principle made `PaymentProcessor` depend on an interface and gave each payment type a class of its own. That only works if every class behind the interface actually does what the interface promises. The third principle, the **Liskov Substitution Principle** or LSP, is about exactly that promise, and the place it is broken most often is inheritance. Inheritance is not always a good idea: the first note listed it as a tool that never says which inheritance relationships are logically correct, and LSP is the test that answers it.

## Type compatibility and behavioural compatibility

**Inheritance** lets one class reuse and extend another: the child class is written `class Dog extends Animal`, it receives every method of the parent, and it may override any of them with its own version. The relationship reads as is-a, because a dog is an animal.

```java
// src/lsp/animals/Animal.java
package lsp.animals;

public class Animal {
    public void eat() {
        System.out.println("Animal is eating");
    }
}
```

```java
// src/lsp/animals/Dog.java
package lsp.animals;

public class Dog extends Animal {
    @Override
    public void eat() {
        System.out.println("Dog is eating");
    }
}
```

`@Override`, used here and throughout this folder, asks the compiler to check that the method really replaces one the class inherited (or one an interface requires). Misspell it as `eats` and the class fails to compile with `method does not override or implement a method from a supertype`, instead of quietly gaining a second method that nobody calls.

Java allows a variable of the parent's type to hold an object of the child's type:

```java
// src/lsp/animals/Main.java
package lsp.animals;

public class Main {
    public static void main(String[] args) {
        Animal animal = new Dog();   // a parent-type variable holding a child object
        animal.eat();
    }
}
```

```text
Dog is eating
```

This is a rule of the language, and nothing about design yet. It is called **type compatibility**: `Dog` and `Animal` are type compatible, so wherever an `Animal` is expected, the compiler will accept a `Dog`. C++ has the same rule, and so do most object-oriented languages.

Type compatibility does not settle a second question. If a method or a class expects an `Animal` and is handed a `Dog`, does it still work? Does the program keep running, without a crash or an error, and does it still get the results the code expects? If it does, the two are **behaviourally compatible**. A wrong answer with no error at all counts as a failure too, and later examples show it is the harder kind to notice. No compiler checks this, because it depends on what the child's methods actually do, not on their names and parameter types.

The Liskov Substitution Principle is about behavioural compatibility:

> Wherever an object of a parent type is expected, an object of any of its child types must be usable in its place, without the code that uses it failing or getting a wrong result.

```mermaid
flowchart LR
    P["A Dog is passed<br/>where an Animal<br/>is expected"] --> T{"Type compatible?<br/>checked by the compiler"}
    T -->|no| E["compile error"]
    T -->|yes| B{"Behaviourally compatible?<br/>checked by nobody"}
    B -->|yes| OK["the code still works:<br/>LSP holds"]
    B -->|no| BAD["it compiles, then crashes<br/>or gives wrong results:<br/>LSP broken"]
    class P actor
    class T,B mech
    class OK good
    class BAD broken
    class E inert
    classDef mech   fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good   fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef broken fill:#7a1f1f,stroke:#b03030,stroke-width:1.5px,color:#fff
    classDef actor  fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    classDef inert  fill:#3a3a3a,stroke:#5a5a5a,stroke-width:1.5px,color:#fff
```

The rest of this note is one example of the bottom-right box, in a banking application, and how to fix it.

## A bank with several kinds of account

A banking application has bank accounts, and the two operations on an account are **deposit** and **withdraw**. Both change the **balance**: a deposit raises it, a withdrawal lowers it. As encapsulation requires, nothing outside the account changes the balance directly; it only changes through those two methods.

Accounts come in several kinds: a **savings account**, a **current account**, a **salary account**. Each is a bank account, so the natural design is a parent class for what they share and a child class for each kind.

The kinds can follow different rules. A savings account might cap how much can be deposited in one day while a salary account has no such cap, and rules like these change over time. So the parent does not implement deposit and withdraw at all. It only declares them, and leaves each child to implement them its own way. That makes it an **abstract class**: a class that cannot be instantiated with `new`, and that may contain **abstract methods**, methods with a signature but no body, which every child class that is not itself abstract is forced to override.

```java
// src/lsp/badDesign/Account.java
package lsp.badDesign;

import java.math.BigDecimal;

public abstract class Account {

    protected BigDecimal balance;

    public Account(BigDecimal balance) {
        this.balance = balance;
    }

    public BigDecimal getBalance() {
        return balance;
    }

    public abstract void deposit(BigDecimal amount);

    public abstract void withdraw(BigDecimal amount);
}
```

The balance is a `BigDecimal`, for the reason the single responsibility note showed: a `double` cannot hold most decimal amounts exactly, and money has to be exact. `protected` means the child classes can read and change `balance` directly, and so can any other class in the same package, here `lsp.badDesign`; classes in other packages cannot.

The savings account implements both methods:

```java
// src/lsp/badDesign/SavingsAccount.java
package lsp.badDesign;

import java.math.BigDecimal;

public class SavingsAccount extends Account {

    public SavingsAccount(BigDecimal balance) {
        super(balance);
    }

    @Override
    public void deposit(BigDecimal amount) {
        if (amount.signum() <= 0) {
            throw new IllegalArgumentException("Invalid deposit amount");
        }
        balance = balance.add(amount);
        System.out.println("Deposit successful: " + amount);
    }

    @Override
    public void withdraw(BigDecimal amount) {
        if (amount.signum() <= 0 || amount.compareTo(balance) > 0) {
            throw new IllegalArgumentException("Invalid withdrawal amount");
        }
        balance = balance.subtract(amount);
        System.out.println("Withdrawal successful: " + amount);
    }
}
```

`super(balance)` passes the opening balance up to the `Account` constructor. A `BigDecimal` cannot be compared with `<` or `>`, so the checks use its methods instead. `signum()` returns `-1`, `0` or `1` for a negative, zero or positive value, so `amount.signum() <= 0` means the amount is zero or negative. `a.compareTo(b)` returns a negative number, `0` or a positive number when `a` is smaller than, equal to or larger than `b`, so `amount.compareTo(balance) > 0` means the amount is more than the balance. Both checks guard against an edge case: a deposit of minus 100 rupees, or a withdrawal larger than what the account holds. Either one throws `IllegalArgumentException`, Java's built-in exception for a bad argument.

A salary account or a current account is one more class of the same shape, with its own rules inside `deposit` and `withdraw`; the example needs only one of them. So far there is no problem: each kind of account is a bank account, and each does what a bank account does.

## A fixed deposit account that cannot withdraw

Then the bank launches a new kind of account, a **fixed deposit** account, an FD. A customer hands the bank an amount of money for a fixed term, say ten months, one year or two years, and cannot withdraw it until the term ends; that end date is the **maturity**. Money can still be added during the term. In return the bank pays more interest than on a savings or salary account, for example 6 to 8 percent where a savings account pays 3 or 4.

An FD is also a bank account, so it extends `Account` like the others. And because `Account` declares two abstract methods, the FD must override both. Leaving `withdraw` out is a compile error:

```text
error: FixedTermDepositAccount is not abstract and does not override abstract method withdraw(BigDecimal) in Account
public class FixedTermDepositAccount extends Account {
       ^
1 error
```

Depositing is fine. Withdrawing is the one thing this account cannot do, so its `withdraw` throws an exception:

```java
// src/lsp/badDesign/FixedTermDepositAccount.java
package lsp.badDesign;

import java.math.BigDecimal;

public class FixedTermDepositAccount extends Account {

    public FixedTermDepositAccount(BigDecimal balance) {
        super(balance);
    }

    @Override
    public void deposit(BigDecimal amount) {
        if (amount.signum() <= 0) {
            throw new IllegalArgumentException("Invalid deposit amount");
        }
        balance = balance.add(amount);
        System.out.println("Deposit successful: " + amount);
    }

    @Override
    public void withdraw(BigDecimal amount) {
        throw new UnsupportedOperationException(
                "Withdrawal is not allowed before maturity");
    }
}
```

`UnsupportedOperationException` is Java's built-in exception for an operation an object does not support. Like the `TransactionNotSupportedException` of the previous note, it extends `RuntimeException`, so it is unchecked: nobody is forced to declare it or catch it. The method could also have been left empty, but throwing at least makes the refusal visible.

It compiles, and it looks as if the problem has been solved. It has in fact been created.

```mermaid
classDiagram
    direction BT
    class Account:::mech {
        <<abstract>>
        #balance: BigDecimal
        +getBalance() BigDecimal
        +deposit(amount: BigDecimal)* void
        +withdraw(amount: BigDecimal)* void
    }
    class SavingsAccount:::good {
        +deposit(amount: BigDecimal) void
        +withdraw(amount: BigDecimal) void
    }
    class SalaryAccount:::good {
        +deposit(amount: BigDecimal) void
        +withdraw(amount: BigDecimal) void
    }
    class FixedTermDepositAccount:::broken {
        +deposit(amount: BigDecimal) void
        +withdraw(amount: BigDecimal) void
    }
    Account <|-- SavingsAccount : extends
    Account <|-- SalaryAccount : extends
    Account <|-- FixedTermDepositAccount : extends
    classDef mech   fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good   fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef broken fill:#7a1f1f,stroke:#b03030,stroke-width:1.5px,color:#fff
```

The solid line with a hollow triangle is inheritance (a generalization, in UML), drawn from child to parent. `<<abstract>>` marks the abstract class, and its two abstract methods are drawn slanted, the UML convention for abstract. All three children have the same two methods, so the diagram cannot show the difference; the red box is the one whose `withdraw` only throws.

## The client finds out at run time

A **client** is any code that uses this code. It can be another class, a user, or a third party; here it is a class. A bill payment service pays a bill by withdrawing the amount from whatever account it is given:

```java
// src/lsp/badDesign/BillPaymentService.java
package lsp.badDesign;

import java.math.BigDecimal;

public class BillPaymentService {

    public void payBill(Account account, BigDecimal amount) {
        account.withdraw(amount);
        System.out.println("Bill payment successful");
    }
}
```

The service takes an `Account`, of any kind. From the client's point of view an `Account` supports two operations, deposit and withdraw, and that was true of every account it had ever been given. Before the FD existed it was always handed a savings or a salary account, and nobody told it that a new kind of account had been added since.

```java
// src/lsp/badDesign/Main.java
package lsp.badDesign;

import java.math.BigDecimal;

public class Main {
    public static void main(String[] args) {
        BillPaymentService billPaymentService = new BillPaymentService();

        Account savings = new SavingsAccount(new BigDecimal("1000"));
        billPaymentService.payBill(savings, new BigDecimal("500"));

        Account fixedDeposit = new FixedTermDepositAccount(new BigDecimal("1000"));
        billPaymentService.payBill(fixedDeposit, new BigDecimal("500"));
    }
}
```

```text
Withdrawal successful: 500
Bill payment successful
Exception in thread "main" java.lang.UnsupportedOperationException: Withdrawal is not allowed before maturity
	at lsp.badDesign.FixedTermDepositAccount.withdraw(FixedTermDepositAccount.java:23)
	at lsp.badDesign.BillPaymentService.payBill(BillPaymentService.java:9)
	at lsp.badDesign.Main.main(Main.java:14)
```

The savings account paid the bill. The FD, with the same balance and the same amount, crashed the program. An exception from a withdrawal is not surprising in itself, since a withdrawal of more than the balance throws too. The problem is that this amount was perfectly valid, and the client had no way of knowing that an account existed which refuses every withdrawal.

```mermaid
---
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    autonumber
    box rgba(75,85,99,0.45) Client
        participant BPS as BillPayment<br/>Service
    end
    box rgba(176,48,48,0.45) Handed in as an Account
        participant FD as FixedTerm<br/>DepositAccount
    end
    BPS->>FD: withdraw(500)
    FD--xBPS: UnsupportedOperationException
    Note over BPS: Bill payment never completes
```

The client was promised two operations and one of them was taken away without telling it. That is what breaking the Liskov Substitution Principle looks like. Wherever an `Account` is expected, any child should be usable: a savings account, a salary account, or an FD. Here passing the FD causes a failure, so the FD is not behaviourally compatible with `Account`, even though every FD is, in plain language, a bank account.

> [!important] An is-a in plain language is not enough for inheritance.
> A fixed deposit is conceptually a bank account, but it does not support everything the `Account` class promises. LSP judges the relationship by behaviour, and by behaviour this one is wrong.

## Patching the client with instanceof

The quick fix is to change the client so that it checks what it was given before withdrawing. Java's `instanceof` operator checks whether an object is an instance of a particular class (or of one of its children):

```java
// src/lsp/badDesign/CheckingBillPaymentService.java
package lsp.badDesign;

import java.math.BigDecimal;

public class CheckingBillPaymentService {

    public void payBill(Account account, BigDecimal amount) {
        if (account instanceof FixedTermDepositAccount) {
            System.out.println("Bill payment not supported from this account");
        } else {
            account.withdraw(amount);
            System.out.println("Bill payment successful");
        }
    }
}
```

The FD no longer crashes it. But the client now has to know that a class called `FixedTermDepositAccount` exists and that it cannot withdraw. That is tight coupling, as the coupling note defined it: the client is tied to one particular account class instead of to `Account`. And it has to be kept up to date by hand. Suppose the bank adds a recurring deposit account, where the customer pays in every month and also cannot withdraw until the plan ends:

```java
// src/lsp/badDesign/RecurringDepositAccount.java
package lsp.badDesign;

import java.math.BigDecimal;

public class RecurringDepositAccount extends Account {

    public RecurringDepositAccount(BigDecimal balance) {
        super(balance);
    }

    @Override
    public void deposit(BigDecimal amount) {
        if (amount.signum() <= 0) {
            throw new IllegalArgumentException("Invalid deposit amount");
        }
        balance = balance.add(amount);
        System.out.println("Deposit successful: " + amount);
    }

    @Override
    public void withdraw(BigDecimal amount) {
        throw new UnsupportedOperationException(
                "Withdrawal is not allowed until the plan ends");
    }
}
```

```java
// src/lsp/badDesign/CheckingMain.java
package lsp.badDesign;

import java.math.BigDecimal;

public class CheckingMain {
    public static void main(String[] args) {
        CheckingBillPaymentService checkingService = new CheckingBillPaymentService();

        Account fixedDeposit = new FixedTermDepositAccount(new BigDecimal("1000"));
        checkingService.payBill(fixedDeposit, new BigDecimal("500"));

        Account recurringDeposit = new RecurringDepositAccount(new BigDecimal("1000"));
        checkingService.payBill(recurringDeposit, new BigDecimal("500"));
    }
}
```

```text
Bill payment not supported from this account
Exception in thread "main" java.lang.UnsupportedOperationException: Withdrawal is not allowed until the plan ends
	at lsp.badDesign.RecurringDepositAccount.withdraw(RecurringDepositAccount.java:23)
	at lsp.badDesign.CheckingBillPaymentService.payBill(CheckingBillPaymentService.java:12)
	at lsp.badDesign.CheckingMain.main(CheckingMain.java:14)
```

The FD is caught by the check, and the recurring deposit walks straight past it and crashes. Every new account of this kind means another condition in the client, and in every other client that withdraws. The application changes, and the client has to change with it, when the client should not need to care which accounts the application contains.

```mermaid
flowchart LR
    BPS["CheckingBillPaymentService"] -->|"instanceof FD?<br/>yes: refuse"| FD["FixedTermDepositAccount"]
    BPS -->|"no: withdraw"| S["SavingsAccount"]
    BPS -->|"no: withdraw"| RD["RecurringDepositAccount<br/>added later: crashes"]
    class BPS actor
    class FD step
    class S good
    class RD broken
    classDef good   fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef broken fill:#7a1f1f,stroke:#b03030,stroke-width:1.5px,color:#fff
    classDef step   fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef actor  fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
```

> [!warning] An instanceof check on a child class in client code is a sign that LSP is already broken.
> The client is asking what it was really given because the parent type's promise cannot be trusted. Patching the client hides the broken relationship; it does not repair it.

## Splitting the promise in two

The real fix is to break the relationship that is not worth keeping. The FD cannot be an `Account` as `Account` is defined, because `Account` promises a withdrawal that the FD cannot make.

But an FD is a kind of account, so how does it stay one? The answer is in where the mistake was made. All the common behaviour was put into the parent first, and only later did it turn out that withdrawing is not common. Deposit is: every account accepts money, even one that caps how much in a day. Withdraw is not. So the parent was drawn wrongly when it was created, and the code has to be **refactored**, restructured without changing what it does for the cases that already worked. The parent keeps only what every account can genuinely do, and the behaviour that varies moves out of it.

This time the parent is an **interface**, since it no longer holds anything but promises. From here on, parent covers interfaces as well. A class that implements an interface, or an interface that extends another, is a child type of it: the compiler lets a variable of the interface's type hold it, exactly as with `extends`, so LSP applies in the same way. It has two methods, deposit and a getter for the balance:

```java
// src/lsp/goodDesign/BankAccount.java
package lsp.goodDesign;

import java.math.BigDecimal;

public interface BankAccount {

    BigDecimal getBalance();

    void deposit(BigDecimal amount);
}
```

Withdrawal is not something every account supports, but a whole family of accounts does: savings, salary, current. They get a hierarchy of their own, a second interface for accounts that can be withdrawn from. An interface can extend another interface, which gives it all the parent's methods plus its own, so `WithdrawableAccount` only has to add `withdraw`:

```java
// src/lsp/goodDesign/WithdrawableAccount.java
package lsp.goodDesign;

import java.math.BigDecimal;

public interface WithdrawableAccount extends BankAccount {

    // Promise to every caller:
    //  - an amount above 0 and up to the balance is always withdrawn
    //  - afterwards the balance is exactly the old balance minus the amount
    //  - the balance is never below 0
    //  - a refused withdrawal throws IllegalArgumentException and nothing else,
    //    and only an amount that is not above 0 or is more than the balance
    //    may be refused
    void withdraw(BigDecimal amount);
}
```

The comment spells out what a `WithdrawableAccount` promises, which the old `Account` left to the reader's assumptions. The next note takes those four promises one at a time.

The savings account now implements `WithdrawableAccount`, and so does a salary or current account. Through it, it must provide all three methods: `deposit` and `getBalance` arrive from `BankAccount`, and `withdraw` from `WithdrawableAccount` itself.

```java
// src/lsp/goodDesign/SavingsAccount.java
package lsp.goodDesign;

import java.math.BigDecimal;

public class SavingsAccount implements WithdrawableAccount {

    private BigDecimal balance;

    public SavingsAccount(BigDecimal balance) {
        this.balance = balance;
    }

    @Override
    public BigDecimal getBalance() {
        return balance;
    }

    @Override
    public void deposit(BigDecimal amount) {
        if (amount.signum() <= 0) {
            throw new IllegalArgumentException("Invalid deposit amount");
        }
        balance = balance.add(amount);
        System.out.println("Deposit successful: " + amount);
    }

    @Override
    public void withdraw(BigDecimal amount) {
        if (amount.signum() <= 0 || amount.compareTo(balance) > 0) {
            throw new IllegalArgumentException("Invalid withdrawal amount");
        }
        balance = balance.subtract(amount);
        System.out.println("Withdrawal successful: " + amount);
    }
}
```

And the FD implements only `BankAccount`. It has no `withdraw` to write, so it has no exception to throw:

```java
// src/lsp/goodDesign/FixedTermDepositAccount.java
package lsp.goodDesign;

import java.math.BigDecimal;

public class FixedTermDepositAccount implements BankAccount {

    private BigDecimal balance;

    public FixedTermDepositAccount(BigDecimal balance) {
        this.balance = balance;
    }

    @Override
    public BigDecimal getBalance() {
        return balance;
    }

    @Override
    public void deposit(BigDecimal amount) {
        if (amount.signum() <= 0) {
            throw new IllegalArgumentException("Invalid deposit amount");
        }
        balance = balance.add(amount);
        System.out.println("Deposit successful: " + amount);
    }

    // No withdraw method: this account never promised one.
}
```

Now the client says what it actually needs. Paying a bill means withdrawing, so the bill payment service takes a `WithdrawableAccount`, not a `BankAccount`:

```java
// src/lsp/goodDesign/BillPaymentService.java
package lsp.goodDesign;

import java.math.BigDecimal;

public class BillPaymentService {

    public void payBill(WithdrawableAccount account, BigDecimal amount) {
        account.withdraw(amount);
        System.out.println("Bill payment successful");
    }
}
```

A client that needs both operations, adding money and taking it out, holds a `WithdrawableAccount`, and both calls work on whatever it is given. A client that only ever deposits holds a plain `BankAccount`, and it can be given an FD, because an FD does everything a `BankAccount` promises:

```java
// src/lsp/goodDesign/Main.java
package lsp.goodDesign;

import java.math.BigDecimal;

public class Main {
    public static void main(String[] args) {
        BillPaymentService billPaymentService = new BillPaymentService();

        WithdrawableAccount savings = new SavingsAccount(new BigDecimal("1000"));
        BankAccount fixedDeposit = new FixedTermDepositAccount(new BigDecimal("1000"));

        billPaymentService.payBill(savings, new BigDecimal("500"));
        System.out.println("Savings balance: " + savings.getBalance());

        fixedDeposit.deposit(new BigDecimal("200"));
        System.out.println("Fixed deposit balance: " + fixedDeposit.getBalance());
    }
}
```

```text
Withdrawal successful: 500
Bill payment successful
Savings balance: 500
Deposit successful: 200
Fixed deposit balance: 1200
```

And the mistake from before can no longer be made. Passing the FD to the bill payment service, the line that crashed the bad design at run time, does not even compile:

```text
error: incompatible types: BankAccount cannot be converted to WithdrawableAccount
        billPaymentService.payBill(fixedDeposit, new BigDecimal("500"));
                                   ^
```

The incompatibility has moved from a crash in production to an error at compile time, where the compiler finds it.

```mermaid
classDiagram
    direction BT
    class BankAccount:::mech {
        <<interface>>
        +getBalance() BigDecimal
        +deposit(amount: BigDecimal) void
    }
    class WithdrawableAccount:::mech {
        <<interface>>
        +withdraw(amount: BigDecimal) void
    }
    class SavingsAccount:::good {
        -balance: BigDecimal
    }
    class SalaryAccount:::good {
        -balance: BigDecimal
    }
    class FixedTermDepositAccount:::good {
        -balance: BigDecimal
    }
    class BillPaymentService:::actor {
        +payBill(account: WithdrawableAccount, amount: BigDecimal) void
    }
    WithdrawableAccount --|> BankAccount : extends
    SavingsAccount ..|> WithdrawableAccount : implements
    SalaryAccount ..|> WithdrawableAccount : implements
    FixedTermDepositAccount ..|> BankAccount : implements
    BillPaymentService ..> WithdrawableAccount : uses
    classDef mech  fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good  fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
```

One large `Account` became two interfaces, and every child can now replace its parent. The FD replaces `BankAccount` because it supports all of `BankAccount`. The savings and salary accounts replace `WithdrawableAccount`, and through it `BankAccount` as well: they deposit and report a balance as `BankAccount` requires, and withdraw on top of that. A child that fulfils its parent fulfils all its ancestors too, because everything an ancestor promises reaches the parent first.

The recurring deposit account from the `instanceof` section goes where the FD went: it implements `BankAccount` only.

Why two interfaces, and not a smaller abstract class? Every account class now repeats the same `balance` field and the same `deposit` body. That repetition could be removed with an abstract class holding the balance and `deposit`, which the account classes extend while still implementing the interfaces, and nothing in LSP forbids it: the principle is about what the parent promises, and the promises live in the interfaces. The examples here leave the repetition in so that each class can be read on its own.

| The split hierarchy guarantees | It does not guarantee |
|---|---|
| No account class has to implement an operation it cannot perform | That each implementation keeps the promises it did sign up for: a `WithdrawableAccount` can still misbehave inside `withdraw`, which is what the next note is about |
| A client that needs withdrawal can only be given an account that withdraws, and the compiler enforces it | That the split was drawn in the right place: a new kind of account that fits neither interface means the hierarchy has to change again |

## Going further: the formal definition

The principle is named after the computer scientist Barbara Liskov. Her 1994 paper with Jeannette Wing, A Behavioral Notion of Subtyping, states it in terms of properties: anything that can be proved about objects of a type T should also be true of objects of any subtype S of T. In this note's terms, anything a client can rely on about an `Account` should also hold for every class that extends it. The key requirement is preserving correctness, not producing identical output: a savings account and a salary account may implement `withdraw` quite differently and both be fine, as long as each keeps what the shared type promises.

A parent-type variable holding a child object, as in `Animal animal = new Dog()`, is also called **subtype polymorphism**. It is the run-time polymorphism of the first note seen from the variable's side: one variable, and which overridden method runs depends on the object it holds.
