The previous note built a singleton two ways. Eager initialisation creates the one `ConfigurationManager` when the class is initialised. Lazy initialisation starts with `instance` as `null` and creates the object on the first `getInstance` call. Both were run on a single thread. A real application runs many threads at once, and lazy initialisation has a problem there that a single thread never shows.

## Two threads, one null check

A **thread** is one path of execution through a program; a Java program can run several at once, and two threads can be inside the same method at the same moment. On one CPU core, the CPU gives each thread a slice of time and then switches to another, a **context switch**, which can happen between any two steps of a method. On a machine with several cores, two threads can also run at exactly the same moment, with no switch at all. Either way, the steps of two threads interleave in an order nobody controls, and when the result depends on that order, it is a **race condition**. The walk-throughs below use context switches because they are the easiest to picture.

Look at lazy `getInstance` with two threads, T1 and T2, calling it together for the first time:

```java
// src/config/lazy/ConfigurationManager.java
package config.lazy;

public final class ConfigurationManager {

    private static ConfigurationManager instance = null;

    private final String databaseUrl = "localhost:3306";
    private volatile int timeout = 5000;

    private ConfigurationManager() {
        System.out.println("Object created by: "
                + Thread.currentThread().getName());
    }

    public static ConfigurationManager getInstance() {
        if (instance == null) {
            instance = new ConfigurationManager();
        }
        return instance;
    }

    public String getDatabaseUrl() {
        return databaseUrl;
    }

    public int getTimeout() {
        return timeout;
    }

    public void setTimeout(int timeout) {
        this.timeout = timeout;
    }
}
```

1. T1 checks `instance == null`. It is: this is the first call. T1 enters the `if`.
2. Right there, before T1 has created anything, there is a context switch, and T2 runs.
3. T2 checks `instance == null`. It is still `null`, because T1 has not created the object yet. T2 enters the `if` too.
4. T2 creates a new object.
5. A context switch back, and T1, already past the check, creates another new object.

Both threads created an object, and the singleton is broken.

```mermaid
---
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    autonumber
    box rgba(75,85,99,0.45) Two threads
        participant T1
        participant T2
    end
    box rgba(47,110,166,0.45) The class
        participant C as getInstance
    end
    T1->>C: instance == null? yes, enter the if
    Note over T1,T2: context switch before T1 creates anything
    T2->>C: instance == null? still yes, enter the if
    T2->>C: new ConfigurationManager()
    Note over T1,T2: context switch back to T1
    T1->>C: new ConfigurationManager()
    Note over T1,C: two objects: the singleton is broken
```

To see it happen, here is the same lazy class with a constructor made deliberately slow, sleeping for one second to stand in for expensive work such as connecting to a database, which is exactly the case lazy initialisation exists for:

```java
// src/config/lazyrace/ConfigurationManager.java
package config.lazyrace;

public final class ConfigurationManager {

    private static ConfigurationManager instance = null;

    private ConfigurationManager() {
        System.out.println("Object created by: "
                + Thread.currentThread().getName());

        try {
            Thread.sleep(1000);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new IllegalStateException("Initialization interrupted", e);
        }
    }

    public static ConfigurationManager getInstance() {
        if (instance == null) {
            instance = new ConfigurationManager();
        }
        return instance;
    }
}
```

A small test starts two threads that each call `getInstance`, waits for both to finish with `join`, and compares what they got. (`() -> ...` is a lambda, a short way to write the code each thread runs.)

```java
// src/config/lazyrace/RaceCheck.java
package config.lazyrace;

public class RaceCheck {

    public static void main(String[] args) throws InterruptedException {
        ConfigurationManager[] seen = new ConfigurationManager[2];

        Thread t1 = new Thread(() -> seen[0] = ConfigurationManager.getInstance());
        Thread t2 = new Thread(() -> seen[1] = ConfigurationManager.getInstance());

        t1.start();
        t2.start();
        t1.join();
        t2.join();

        System.out.println("Same object? " + (seen[0] == seen[1]));
    }
}
```

```text
Object created by: Thread-0
Object created by: Thread-1
Same object? false
```

The constructor ran twice, once on each thread, and the two threads hold different objects. Run five times, it produced two objects all five times: the one-second constructor leaves plenty of room for the second thread to pass the check. A race makes the bad outcome likely, not certain: on another run or another machine the timing can fall the other way, and both threads get the same object. A run that prints `true` does not make the code safe; one that prints `false` is enough to show it is not. So the plain lazy singleton is wrong in a multithreaded environment.

Eager initialisation never has this problem. Its object is created while the class is being initialised, and the Java Virtual Machine (JVM) synchronises class initialisation itself: each class has its own initialisation lock, and a thread that finds another thread already initialising the class waits until that finishes. Every thread therefore sees the one object the initialiser created. Only lazy initialisation has the race.

## Fix 1: a synchronized method

Java's `synchronized` keyword is built for this. Every Java object has a lock, called its **monitor**, and a thread must hold it to run synchronized code; any other thread that tries waits until it is released. Mark the whole `getInstance` method `synchronized`, and only one thread at a time can be inside it. For a `static` method, the lock used is the one belonging to the class itself (its `Class` object, `ConfigurationManager.class`).

```java
// src/config/synchronizedmethod/ConfigurationManager.java
package config.synchronizedmethod;

public final class ConfigurationManager {

    private static ConfigurationManager instance = null;

    private ConfigurationManager() {
        System.out.println("Object created by: "
                + Thread.currentThread().getName());

        try {
            Thread.sleep(1000);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new IllegalStateException("Initialization interrupted", e);
        }
    }

    public static synchronized ConfigurationManager getInstance() {
        if (instance == null) {
            instance = new ConfigurationManager();
        }
        return instance;
    }
}
```

Now one thread enters, checks the condition, creates the object and returns; returning releases the lock. Only then can the second thread enter, and by then the first has made the condition false, so it has no choice but to return the existing instance.

```java
// src/config/synchronizedmethod/RaceCheck.java
package config.synchronizedmethod;

public class RaceCheck {

    public static void main(String[] args) throws InterruptedException {
        ConfigurationManager[] seen = new ConfigurationManager[2];

        Thread t1 = new Thread(() -> seen[0] = ConfigurationManager.getInstance());
        Thread t2 = new Thread(() -> seen[1] = ConfigurationManager.getInstance());

        t1.start();
        t2.start();
        t1.join();
        t2.join();

        System.out.println("Same object? " + (seen[0] == seen[1]));
    }
}
```

```text
Object created by: Thread-0
Same object? true
```

One object, both threads holding it, five runs out of five. This is a correct lazy singleton.

But consider how it is used. Suppose `getInstance` is called a million times over the life of the application. How many objects can it ever create? One. The object is created on the first call, and every call after that only returns it. Yet every one of those million calls still has to acquire the lock and release it, and while one thread holds it, every other thread calling `getInstance` waits in line, even though there is nothing left to create. Taking a lock is an expensive operation to pay a million times for nothing. The only dangerous moment was the `instance == null` check while the object did not yet exist; once it exists, threads only read it, and many threads reading at once is harmless. Writing, creating the object, is the problem, not reading it.

## Fix 2: a synchronized block, and the race returns

So lock less. Leave the method unsynchronized and put a **synchronized block** only around the creation, inside the `if`. A synchronized block names the object whose lock it takes, in parentheses; here that is the class's own `Class` object, `ConfigurationManager.class`, the same lock the synchronized static method used.

```java
// src/config/singlelocking/ConfigurationManager.java
package config.singlelocking;

public final class ConfigurationManager {

    private static ConfigurationManager instance;

    private final String databaseUrl = "localhost:3306";
    private volatile int timeout = 5000;

    private ConfigurationManager() {
        System.out.println("Object created by: "
                + Thread.currentThread().getName());
    }

    public static ConfigurationManager getInstance() {
        if (instance == null) {

            synchronized (ConfigurationManager.class) {

                instance = new ConfigurationManager();
            }
        }
        return instance;
    }

    public String getDatabaseUrl() {
        return databaseUrl;
    }

    public int getTimeout() {
        return timeout;
    }

    public void setTimeout(int timeout) {
        this.timeout = timeout;
    }
}
```

The gain is real. Once the object exists, `instance` is not `null`, the `if` is skipped, and the instance is returned without touching the lock. A hundred threads arriving together all read the instance at once and return. Threads wait only while the instance is still `null`.

But the race condition is back. Replay it with T1 and T2:

1. T1 checks `instance == null`, true, and enters the `if` block.
2. Before T1 reaches `synchronized`, a context switch.
3. T2 checks `instance == null`, still true, and enters the `if` block too.
4. Now both are past the check. T2 takes the lock, creates an object, leaves and releases the lock.
5. T1 comes back, takes the lock in turn, and creates another object.

The lock only makes the two threads take turns at creating an object. It does not stop both from creating one, because both already decided to before either took the lock. Here is the same class with the slow constructor and a line printed after the first check:

```java
// src/config/singlelockingrace/ConfigurationManager.java
package config.singlelockingrace;

public final class ConfigurationManager {

    private static ConfigurationManager instance;

    private final String databaseUrl = "localhost:3306";
    private volatile int timeout = 5000;

    private ConfigurationManager() {
        System.out.println("Object created by: "
                + Thread.currentThread().getName());

        try {
            Thread.sleep(1000);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new IllegalStateException("Initialization interrupted", e);
        }
    }

    public static ConfigurationManager getInstance() {
        if (instance == null) {

            System.out.println(Thread.currentThread().getName()
                    + " passed the first null check");

            synchronized (ConfigurationManager.class) {

                instance = new ConfigurationManager();
            }
        }
        return instance;
    }

    public String getDatabaseUrl() {
        return databaseUrl;
    }

    public int getTimeout() {
        return timeout;
    }

    public void setTimeout(int timeout) {
        this.timeout = timeout;
    }
}
```

```java
// src/config/singlelockingrace/RaceCheck.java
package config.singlelockingrace;

public class RaceCheck {

    public static void main(String[] args) throws InterruptedException {
        ConfigurationManager[] seen = new ConfigurationManager[2];

        Thread t1 = new Thread(() -> seen[0] = ConfigurationManager.getInstance());
        Thread t2 = new Thread(() -> seen[1] = ConfigurationManager.getInstance());

        t1.start();
        t2.start();
        t1.join();
        t2.join();

        System.out.println("Same object? " + (seen[0] == seen[1]));
    }
}
```

```text
Thread-1 passed the first null check
Thread-0 passed the first null check
Object created by: Thread-1
Object created by: Thread-0
Same object? false
```

Both threads passed the null check, both created an object, and they hold different objects: false on all five runs. This version is incorrect too.

## Fix 3: double-checked locking

The trouble with the block was that several threads can get past the first `instance == null` check while the object does not yet exist. Past the `synchronized`, though, they go one at a time. So check the same condition again, inside the block:

```java
// src/config/doublelocking/ConfigurationManager.java
package config.doublelocking;

public final class ConfigurationManager {

    private static volatile ConfigurationManager instance;

    private final String databaseUrl = "localhost:3306";
    private volatile int timeout = 5000;

    private ConfigurationManager() {
        System.out.println("Object created by: "
                + Thread.currentThread().getName());

        // Simulate expensive initialization (e.g. loading a configuration file).
        try {
            Thread.sleep(1000);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new IllegalStateException("Initialization interrupted", e);
        }
    }

    public static ConfigurationManager getInstance() {

        if (instance == null) {
            synchronized (ConfigurationManager.class) {

                if (instance == null) {
                    instance = new ConfigurationManager();
                }
            }
        }
        return instance;
    }

    public String getDatabaseUrl() {
        return databaseUrl;
    }

    public int getTimeout() {
        return timeout;
    }

    public void setTimeout(int timeout) {
        this.timeout = timeout;
    }
}
```

Replay it once more. T1 and T2 both pass the first check, as before. Only one can enter the synchronized block; say T1. Inside, T1 asks again: is `instance` still `null`? Yes, so T1 creates the instance, leaves the block and releases the lock. Now T2 enters the block and asks the same question, and this time the answer is no: T1 already created it. T2 skips the inner `if`, creates nothing, and returns the instance T1 created.

| Check | Why it is there |
|---|---|
| the first `instance == null`, outside the lock | so that once the object exists, every thread returns it at once without touching the lock |
| the second `instance == null`, inside the lock | so that of the threads that got past the first check while the object did not exist, only the first one through the lock creates it |

```mermaid
flowchart TB
    G["getInstance()"] --> A{"first check:<br/>instance == null?"}
    A -->|"no: almost every call"| R["return instance<br/>no lock taken"]
    A -->|yes| L["synchronized<br/>(ConfigurationManager.class)<br/>one thread at a time"]
    L --> B{"second check:<br/>instance == null?"}
    B -->|"yes: the first thread through"| N["instance = new ConfigurationManager()"]
    B -->|"no: someone already created it"| R
    N --> R
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    class G mech
    class A,B,L step
    class N,R good
```

```java
// src/config/doublelocking/RaceCheck.java
package config.doublelocking;

public class RaceCheck {

    public static void main(String[] args) throws InterruptedException {
        ConfigurationManager[] seen = new ConfigurationManager[2];

        Thread t1 = new Thread(() -> seen[0] = ConfigurationManager.getInstance());
        Thread t2 = new Thread(() -> seen[1] = ConfigurationManager.getInstance());

        t1.start();
        t2.start();
        t1.join();
        t2.join();

        System.out.println("Same object? " + (seen[0] == seen[1]));
    }
}
```

```text
Object created by: Thread-0
Same object? true
```

One object, both threads holding it, five runs out of five. This is **double-checked locking**, often called double locking, though that name is a little wrong: the lock is taken once, and the check is made twice.

## The volatile field

One word in that code has not been explained: the field is declared `private static volatile ConfigurationManager instance`. Without `volatile`, double-checked locking is still not safe.

The reason is that `instance = new ConfigurationManager()` is not a single, indivisible (**atomic**) step. It is made of three operations: memory for the object is allocated, the constructor runs and initialises the object, and the reference is written into `instance`. Inside the synchronized block that causes no trouble for threads that also take the lock. But the first check happens outside the lock, and to a thread reading there, those writes can appear in a different order from the one in which they were made: it can see `instance` already non-null while the values the constructor wrote are not yet visible to it. Such a thread skips the `if`, returns the instance, and uses an object it sees as only partly initialised.

`volatile` closes that gap. Under the Java memory model, a write to a `volatile` field happens-before every later read of that field: everything the writing thread did before writing `instance`, including running the constructor, is visible to any thread that then reads `instance` and sees the new value. So a thread that finds `instance` non-null also sees a fully constructed object. An informal way this is often put is that a `volatile` field is always read from main memory, never from a copy a thread kept for itself.

> [!warning] Leave out `volatile` and the singleton can hand out a half-built object.
> This failure cannot be demonstrated reliably by running it: it depends on timing, processor and JVM, and may not show up in thousands of runs. The rule comes from the Java Language Specification (the happens-before rules, section 17.4.5) and is the documented fix for double-checked locking; it holds from Java 5 onwards, when the memory model was revised, and double-checked locking was broken in earlier versions whatever was done.

The same reasoning is why the class's `timeout` field is `volatile` too. The singleton is shared by every thread, so when one thread calls `setTimeout`, other threads reading `getTimeout` afterwards should see the new value.

## The five versions

| Version | Thread-safe? | Cost |
|---|---|---|
| eager | yes: the JVM synchronises class initialisation | creates the object whenever the class is initialised, even if `getInstance` is never called |
| lazy | **no**: two threads can both pass the null check | none, but incorrect with threads |
| lazy, `synchronized` method | yes | every call takes the lock, even after the object exists |
| lazy, synchronized block inside one check | **no**: the race returns | none, but incorrect |
| lazy, double-checked locking with `volatile` | yes | the lock is taken only while the object does not yet exist |

```mermaid
flowchart LR
    E["eager"] --> OK1["correct"]
    L["lazy"] --> X1["race: two objects"]
    SM["synchronized method"] --> OK2["correct, but locks every call"]
    SB["synchronized block,<br/>one check"] --> X2["race: two objects"]
    DC["double-checked<br/>+ volatile"] --> OK3["correct, locks only at creation"]
    classDef mech   fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good   fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef broken fill:#7a1f1f,stroke:#b03030,stroke-width:1.5px,color:#fff
    class E,L,SM,SB,DC mech
    class OK1,OK2,OK3 good
    class X1,X2 broken
```

The pattern itself is simple. What matters is knowing how to make the lazy version correct: of the lazy versions, double-checked locking with a `volatile` field is the one to use, and eager initialisation is correct as it stands.

## Where singletons are used

The configuration manager is the standard case: one set of configuration that every part of the application reads. Others follow the same reasoning:

- **logging**: when the application writes logs, every service should go through one logging object. With a logger per service, each copy would carry its own settings, such as which messages to record and in what format, so changing the log level would mean changing every copy, and copies left behind would log differently from the rest: the same inconsistent state and coordination costs the configuration manager had
- **manager classes**: take orders. An `Order` is a **model class**, a class that only holds data, such as an order ID, a name and a quantity. The class that manages all the orders, an `OrderManager` (or an order service), is usually a singleton, because there should be one manager overseeing every order, not several instances each holding part of the picture

Whenever a class represents something there should be exactly one of in the running application, that class is a candidate for Singleton.
