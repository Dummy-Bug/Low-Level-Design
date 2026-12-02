The fixed deposit account broke the Liskov Substitution Principle loudly, with an exception on every withdrawal, and splitting `Account` into `BankAccount` and `WithdrawableAccount` repaired it. Most violations are quieter. A class can implement `withdraw`, compile, run without an exception, and still let down every client that relies on it. This note is about catching those.

## What a parent type promises

The set of promises a type makes to the code that calls it is its **contract**. Some of it is in the method signatures, and the compiler checks that part. The rest is about behaviour, and lives in comments, documentation, or nowhere but the assumptions of the people who wrote the clients. The previous note wrote the behaviour of `WithdrawableAccount` down as a comment:

```java
// src/lsp/goodDesign/WithdrawableAccount.java, the withdraw method
// Promise to every caller:
//  - an amount above 0 and up to the balance is always withdrawn
//  - afterwards the balance is exactly the old balance minus the amount
//  - the balance is never below 0
//  - a refused withdrawal throws IllegalArgumentException and nothing else,
//    and only an amount that is not above 0 or is more than the balance
//    may be refused
void withdraw(BigDecimal amount);
```

Each of those four promises is a different kind, and each comes with a rule that a child class must follow. A child that follows all four can be substituted for its parent; a child that breaks any one cannot.

| Promise | When it applies | What it says for `withdraw` | The rule for a child class |
|---|---|---|---|
| **Precondition** | before the method starts | the amount is above 0 and at most the balance | must never strengthen it |
| **Postcondition** | after the method completes | the balance is the old balance minus the amount | must never weaken it |
| **Invariant** | between calls: before every method starts and after it ends | the balance is never below 0 | must preserve it |
| **Expected failure behaviour** | when the method refuses | a refusal is an `IllegalArgumentException`, and only for an invalid amount | must not fail in ways the parent never mentions, such as an unexpected exception |

```mermaid
flowchart LR
    subgraph ALWAYS["Invariant: true before and after every call (balance never below 0)"]
        PRE["Precondition<br/>checked before the method starts<br/>0 < amount <= balance"] --> RUN["withdraw(amount)<br/>runs"]
        RUN --> POST["Postcondition<br/>true when it completes<br/>balance = old balance - amount"]
        RUN -.->|"refuses"| FAIL["Expected failure<br/>an invalid amount refused<br/>with IllegalArgumentException"]
    end
    class PRE,POST step
    class RUN mech
    class FAIL broken
    classDef mech   fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef broken fill:#7a1f1f,stroke:#b03030,stroke-width:1.5px,color:#fff
    classDef step   fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
```

## Preconditions: a child must never strengthen them

A **precondition** is a condition that must be true before a method starts. It describes what the caller has to provide for the call to succeed. For `withdraw` the precondition is that the amount is above zero and no more than the balance. That is the condition the savings account tested on every withdrawal. If the caller meets the precondition, the method must succeed. If the caller does not, the method may refuse, and the savings account does: it checks the amount itself and refuses a bad one. How a refusal must look is a separate question, the fourth rule below.

So with a balance of 10,000 rupees, a withdrawal of 8,000 or 9,000 must be allowed. Any client holding a `WithdrawableAccount` is entitled to assume so.

Now suppose a special account is introduced under `WithdrawableAccount`, a premium savings account, which must always keep a minimum balance of 3,000. With 10,000 in it, at most 7,000 can come out, because taking more would leave less than 3,000. Its `withdraw` is the same as the savings account's, plus one extra rule:

```java
// src/lsp/contracts/PremiumSavingsAccount.java
package lsp.contracts;

import lsp.goodDesign.WithdrawableAccount;

import java.math.BigDecimal;

public class PremiumSavingsAccount implements WithdrawableAccount {

    private static final BigDecimal MINIMUM_BALANCE = new BigDecimal("3000");
    private BigDecimal balance;

    public PremiumSavingsAccount(BigDecimal balance) {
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
    }

    @Override
    public void withdraw(BigDecimal amount) {
        if (amount.signum() <= 0 || amount.compareTo(balance) > 0) {
            throw new IllegalArgumentException("Invalid withdrawal amount");
        }
        if (balance.subtract(amount).compareTo(MINIMUM_BALANCE) < 0) {   // the extra rule
            throw new IllegalArgumentException("A minimum balance of 3000 must remain");
        }
        balance = balance.subtract(amount);
    }
}
```

The parent said: if the amount is no more than the balance, the withdrawal goes through. This child says: the amount must be no more than the balance, and the balance left afterwards must be at least 3,000. It has added a condition, which is what **strengthening the precondition** means. A client that was given this account where it expected a `WithdrawableAccount`, and tried to take out 9,000 of 10,000, gets an exception for a request the parent promised to accept.

> A child class must never strengthen the precondition of its parent.

> [!question] Is a minimum balance a bad rule, then?
> No. Many real accounts have one. The mistake is placing an account with that rule under a type that promises withdrawals of anything up to the balance. The rule is fine; the is-a relationship is not.

The rule only forbids one direction. A child may **weaken** a precondition, that is, accept more than its parent did, because every caller that respected the parent's stricter condition still succeeds. The contract allows for this: it says which amounts may be refused, not which must be.

## Postconditions: a child must never weaken them

A **postcondition** is the reverse of a precondition: a condition that must be true when the method completes. For `withdraw`, the balance afterwards must equal the balance before minus the amount withdrawn. With 1,000 in the account and 500 withdrawn, 500 must be left, and the savings account and the salary account will both say 500. Anything else is not possible for a correct withdrawal.

Now suppose an account reports a successful withdrawal and leaves the balance as it was. It could be a plain bug, a line that subtracts the amount forgotten. Or it could be deliberate, a credit-style account that records the debit and only deducts it three days later, when it generates the bill:

```java
// src/lsp/contracts/DeferredDebitAccount.java
package lsp.contracts;

import lsp.goodDesign.WithdrawableAccount;

import java.math.BigDecimal;

public class DeferredDebitAccount implements WithdrawableAccount {

    private BigDecimal balance;
    private BigDecimal pendingDebits = BigDecimal.ZERO;   // deducted when the bill is generated

    public DeferredDebitAccount(BigDecimal balance) {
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
    }

    @Override
    public void withdraw(BigDecimal amount) {
        if (amount.signum() <= 0 || amount.compareTo(balance) > 0) {
            throw new IllegalArgumentException("Invalid withdrawal amount");
        }
        pendingDebits = pendingDebits.add(amount);   // the balance is not reduced yet
    }
}
```

With 10,000 in this account and 9,000 withdrawn, 1,000 should be left. It still shows 10,000. The parent's postcondition was strong: the balance goes down by exactly the amount. This child has made it weaker, since the balance may or may not have gone down. **Weakening the postcondition** breaks LSP, because any client that expects a `WithdrawableAccount`, and checks the balance after a withdrawal, now sees a number that is wrong.

> A child class must never weaken the postcondition of its parent.

> [!bug] The forgotten subtraction and the deliberate delay look identical to the client.
> Whether the balance was left alone by a bug or by a business rule, a caller of `withdraw` sees the same broken promise. The deliberate version belongs under a type whose contract says that debits are deferred, not under `WithdrawableAccount`.

A child may strengthen a postcondition, promising more than its parent did, because the parent's promise is still kept.

## Invariants: a child must preserve them

An **invariant** is a condition that must be true throughout the life of the object, in every legal state it can be in. In practice that means before every method starts and after every method ends; strictly, a method may pass through a broken state halfway through its own work, as long as nothing outside can see it. A precondition is about the start of one method and a postcondition about its end; an invariant holds between every call, for the whole life of the object. For these accounts the invariant is that the balance is never below zero. Whatever is done to the account, withdraw, deposit or check the balance, the balance stays at zero or above.

> A child class must preserve the invariants of its parent.

Now suppose an **overdraft account**, one that lets the balance go negative. The customer has 1,000 rupees in it, but may spend up to 2,000: the balance may go as far as 1,000 below zero. When money is credited to the account again, the bank takes back what it lent, after a few days' grace or with extra interest. Accounts like this exist:

```java
// src/lsp/contracts/OverdraftAccount.java
package lsp.contracts;

import lsp.goodDesign.WithdrawableAccount;

import java.math.BigDecimal;

public class OverdraftAccount implements WithdrawableAccount {

    private static final BigDecimal OVERDRAFT_LIMIT = new BigDecimal("1000");
    private BigDecimal balance;

    public OverdraftAccount(BigDecimal balance) {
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
    }

    @Override
    public void withdraw(BigDecimal amount) {
        // may go up to 1000 below zero
        if (amount.signum() <= 0 || amount.compareTo(balance.add(OVERDRAFT_LIMIT)) > 0) {
            throw new IllegalArgumentException("Invalid withdrawal amount");
        }
        balance = balance.subtract(amount);
    }
}
```

If this account implements `WithdrawableAccount`, it breaks the invariant. A client that expects a `WithdrawableAccount` expects that someone with 1,000 rupees can spend 1,000 and no more; they cannot shop for 1,500. With this account they can, and the balance ends at minus 500.

Notice what kind of change this is. Accepting 1,500 from a balance of 1,000 is a weaker precondition than the parent's, and weakening a precondition is allowed (the contract says such an amount may be refused, not that it must be). It is the invariant that this account breaks, not the precondition.

When an invariant cannot be kept, there is a good chance the relationship itself is wrong, and the fix is the same one as for the fixed deposit: break the hierarchy down. An overdraft account needs an abstraction whose contract allows a negative balance, rather than a place under one that forbids it.

## Expected failure behaviour: no new exceptions

The fourth rule is about how a method fails. The parent's contract says when the method may fail and what the failure looks like: `withdraw` may refuse only an invalid amount, and a refusal is an `IllegalArgumentException`. A child must not fail in a way the parent never mentions, above all by throwing an exception the parent does not expect.

The fixed deposit account from the previous note broke exactly this rule. The old `Account` wrote nothing down, but its clients assumed withdrawals work, since every account they had met allowed them. The FD's answer was: try withdrawing and see. A withdrawal of 500 from a balance of 1,000 threw `UnsupportedOperationException`, an exception no client of `Account` had any reason to expect or catch.

> A child class should not introduce exceptions that its parent does not expect.

The precondition rule and this one both concern refusals, but they ask different questions. The precondition rule asks which requests a child refuses: never one the parent accepts. The failure rule asks how it fails: only in the ways the parent's contract lists.

| Account | Refuses a valid amount? (precondition rule) | Fails in a way the contract does not list? (failure rule) |
|---|---|---|
| premium savings, 9,000 of 10,000 | yes: broken | no, it throws the permitted `IllegalArgumentException` |
| fixed deposit, any withdrawal | yes: broken | yes: `UnsupportedOperationException` |

> [!info] An exception on its own is not a violation.
> `WithdrawableAccount` itself lists one failure: an `IllegalArgumentException` for an amount that is not above zero or is more than the balance. A savings account that throws it for a withdrawal of 1,500 from 1,000 is doing what the contract says.

## Checking all four at once

The promises are concrete enough to test. The class below withdraws once from any `WithdrawableAccount`, compares the result with the contract, and says which rule, if any, was broken. Only the parent's contract goes into it; it never looks at which class it was given, except to print the name. To test the fourth rule it needs an account that fails in an unexpected way, so the last account below is the fixed deposit forced back under `WithdrawableAccount`, throwing `UnsupportedOperationException` from `withdraw` as the bad design did:

```java
// src/lsp/contracts/MaturityLockedAccount.java
package lsp.contracts;

import lsp.goodDesign.WithdrawableAccount;

import java.math.BigDecimal;

public class MaturityLockedAccount implements WithdrawableAccount {

    private BigDecimal balance;

    public MaturityLockedAccount(BigDecimal balance) {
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
    }

    @Override
    public void withdraw(BigDecimal amount) {
        throw new UnsupportedOperationException(
                "Withdrawal is not allowed before maturity");
    }
}
```

The checker itself:

```java
// src/lsp/contracts/ContractCheck.java
package lsp.contracts;

import lsp.goodDesign.WithdrawableAccount;

import java.math.BigDecimal;

public class ContractCheck {

    // Withdraws once and compares what happened with what WithdrawableAccount promises.
    public static void check(WithdrawableAccount account, String amountText) {
        BigDecimal amount = new BigDecimal(amountText);
        BigDecimal before = account.getBalance();
        boolean validAmount = amount.signum() > 0 && amount.compareTo(before) <= 0;
        String name = account.getClass().getSimpleName();
        String line = name + ", balance " + before + ", withdraw " + amount + ": ";
        String refusedValid = validAmount ? "  <- precondition strengthened" : "";

        try {
            account.withdraw(amount);
        } catch (IllegalArgumentException e) {
            System.out.println(line + "refused (" + e.getMessage() + ")" + refusedValid);
            return;
        } catch (RuntimeException e) {
            System.out.println(line + "threw " + e.getClass().getSimpleName()
                    + "  <- unexpected exception" + refusedValid);
            return;
        }

        BigDecimal after = account.getBalance();
        String verdict = "";
        if (after.compareTo(before.subtract(amount)) != 0) {
            verdict += "  <- postcondition weakened";
        }
        if (after.signum() < 0) {
            verdict += "  <- invariant broken";
        }
        System.out.println(line + "balance now " + after + verdict);
    }
}
```

`getClass().getSimpleName()` returns the name of the object's actual class, such as `OverdraftAccount`. Refusing a valid amount is a strengthened precondition, whatever the exception. An `IllegalArgumentException` for an invalid amount is the expected failure. Any other exception is an unexpected one, so the second `catch` takes every other `RuntimeException`; without it, the `UnsupportedOperationException` would crash the checker instead of being reported.

```java
// src/lsp/contracts/Main.java
package lsp.contracts;

import lsp.goodDesign.SavingsAccount;

import java.math.BigDecimal;

public class Main {
    public static void main(String[] args) {
        ContractCheck.check(new SavingsAccount(new BigDecimal("10000")), "9000");
        ContractCheck.check(new SavingsAccount(new BigDecimal("1000")), "1500");
        ContractCheck.check(new PremiumSavingsAccount(new BigDecimal("10000")), "7000");
        ContractCheck.check(new PremiumSavingsAccount(new BigDecimal("10000")), "9000");
        ContractCheck.check(new DeferredDebitAccount(new BigDecimal("10000")), "9000");
        ContractCheck.check(new OverdraftAccount(new BigDecimal("1000")), "1500");
        ContractCheck.check(new MaturityLockedAccount(new BigDecimal("10000")), "9000");
    }
}
```

```text
Withdrawal successful: 9000
SavingsAccount, balance 10000, withdraw 9000: balance now 1000
SavingsAccount, balance 1000, withdraw 1500: refused (Invalid withdrawal amount)
PremiumSavingsAccount, balance 10000, withdraw 7000: balance now 3000
PremiumSavingsAccount, balance 10000, withdraw 9000: refused (A minimum balance of 3000 must remain)  <- precondition strengthened
DeferredDebitAccount, balance 10000, withdraw 9000: balance now 10000  <- postcondition weakened
OverdraftAccount, balance 1000, withdraw 1500: balance now -500  <- invariant broken
MaturityLockedAccount, balance 10000, withdraw 9000: threw UnsupportedOperationException  <- unexpected exception  <- precondition strengthened
```

The first line is printed by the savings account itself, which announces each withdrawal; the classes in this note do not. Line by line:

| Account and request | What happened | Verdict |
|---|---|---|
| savings, 9,000 of 10,000 | 1,000 left | keeps the contract |
| savings, 1,500 of 1,000 | refused with `IllegalArgumentException` | an invalid amount refused: the expected failure |
| premium savings, 7,000 of 10,000 | 3,000 left | keeps the contract, for this amount |
| premium savings, 9,000 of 10,000 | refused | a valid amount refused: precondition strengthened |
| deferred debit, 9,000 of 10,000 | still 10,000 | balance not reduced: postcondition weakened |
| overdraft, 1,500 of 1,000 | minus 500 | balance below zero: invariant broken |
| maturity-locked, 9,000 of 10,000 | `UnsupportedOperationException` | an exception the contract never lists, for a valid amount: two rules broken |

One of those accounts passes some requests and wrongly refuses others: the premium savings account looks fine at 7,000 and breaks at 9,000. That is why one successful call proves little.

## Spotting a violation

LSP is easy to break, and rarely on purpose. A parent and a child are related conceptually, a fixed deposit is a bank account, so the child extends the parent; whether the child can behave like the parent everywhere is a separate question, and it often goes unasked. In a large system the chances of getting one relationship wrong are high. Two checks catch most of it:

1. **The four rules.** Look at what a child does against what its parent promises. Does it reject something the parent accepts (a precondition strengthened), leave undone something the parent guarantees (a postcondition weakened), allow a state the parent forbids (an invariant broken), or throw an exception the parent never mentions (an unexpected failure)? Any yes means LSP is being violated.
2. **`instanceof` in client code.** A client that checks which child it was given, like the patched bill payment service in the previous note, is a sign that LSP is broken and that someone worked around it in the wrong place.

> [!warning] The compiler checks none of the four rules.
> Every class in this note compiles, implements `WithdrawableAccount`, and is accepted wherever one is expected. The broken promises only show up at run time, in the wrong balance or the refused request, which is why the contract is worth writing down where callers and implementers both read it.

| Following the four rules guarantees | It does not guarantee |
|---|---|
| A client written against the parent's contract keeps working whichever child it is given | That the parent's contract is the right one: a contract too narrow for real accounts, like one forbidding overdrafts in a bank that offers them, has to be redesigned, not obeyed |
| A violation can be named precisely, by the rule it breaks | That violations are found automatically: someone has to write the contract down and check implementations against it, as `ContractCheck` did |

## Going further: warning signs and a checklist

These patterns are worth a second look in a code review. Each one is an indicator, not proof: an exception or a type check can be legitimate if it is consistent with the intended contract.

| Warning sign | Why it deserves attention |
|---|---|
| A child throws `UnsupportedOperationException` for an inherited method | it may not support a capability the parent promises |
| An overriding method ignores its parameters or silently skips required work | it may weaken the parent's postconditions |
| A child adds restrictions of its own | it may strengthen the parent's preconditions |
| A child allows states the parent forbids | it may break an invariant |
| Client code repeatedly uses `instanceof` | clients cannot rely on the common abstraction |
| Swapping one implementation for another breaks a valid use | behavioural substitutability may have been lost |

When designing a parent class or interface, check that:

1. Every child genuinely supports the operations the parent promises.
2. An input that is valid for the parent stays valid for every child.
3. A successful operation keeps the guarantees the parent describes.
4. Children preserve the parent's invariants.
5. Clients need no special knowledge of which child they received to use the promised behaviour correctly.
