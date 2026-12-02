The Factory notes were about which object gets created and who decides. Singleton, the next creational pattern, asks a different question about creation: how many. It is a simple pattern, its class diagram is a single class, but it is one of the most used, alongside Strategy and Factory, and real applications almost always make some class a singleton. As before, the problem comes first.

## One class, many objects

Everything in object-oriented programming starts from the same picture: real life is full of objects, so a program models them as objects, and before any object exists there is a blueprint for it, the **class**. A student is an object, so first comes a `Student` class with the student's characteristics, a name, an age and a roll number, and the student's behaviours, written as methods: marking attendance and displaying the student. (The fields would normally be `private` with public methods to reach them; they are public here only to keep the example short.)

```java
// src/school/Student.java
package school;

public class Student {

    public String name;
    public int age;
    public int rollNumber;

    public void markAttendance() {
        System.out.println(name + " is present");
    }

    public void displayStudent() {
        System.out.println(rollNumber + ": " + name + ", age " + age);
    }
}
```

From one blueprint, any number of objects can be created, and each gets its own values. The values could equally be set through a constructor or through setters.

```java
// src/school/Main.java
package school;

public class Main {

    public static void main(String[] args) {
        Student s1 = new Student();
        s1.name = "Aman";
        s1.age = 29;
        s1.rollNumber = 101;

        Student s2 = new Student();
        s2.name = "Rohit";
        s2.age = 28;
        s2.rollNumber = 102;

        s1.displayStudent();
        s2.displayStudent();
        System.out.println("Same object? " + (s1 == s2));
    }
}
```

```text
101: Aman, age 29
102: Rohit, age 28
Same object? false
```

Behind the scenes, `new Student()` creates a `Student` object in the **heap**, the part of memory where Java keeps objects, and `s1` is a **reference variable**, kept on the **stack**, the memory a running method uses for its own variables, which points at that object. `s2` is a second reference pointing at a second object. They are two different objects from one class, and that is exactly right: Aman and Rohit have different names, ages and roll numbers, so representing two students takes two objects.

```mermaid
flowchart LR
    subgraph STACK["stack"]
        S1["s1"]
        S2["s2"]
    end
    subgraph HEAP["heap"]
        O1["Student<br/>Aman, 29, 101"]
        O2["Student<br/>Rohit, 28, 102"]
    end
    S1 -->|points to| O1
    S2 -->|points to| O2
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    classDef good  fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    class S1,S2 actor
    class O1,O2 good
```

In almost every situation, that is how classes are used: one class, many objects, and everything works.

## An object there should be only one of

Now a different kind of class: a **configuration manager**. As the name suggests, it stores configuration: the database URL, a timeout for the application, logging details, a port number, anything configuration-related. Here it holds two values, a database URL of `localhost:3306` (`localhost` is the machine itself, and 3306 is the port on which MySQL, a widely used database server, listens by default) and a timeout of 5000 milliseconds.

Several parts of the application need it: an order service, a payment service and a user service. They are parts of one application, running together in one program. (That matters: a singleton gives one object per running program, strictly per Java Virtual Machine. If the services were separate programs, say separately deployed services each running its own JVM, each would get its own singleton, and the pattern would not make them share one.) Each wants a configuration manager object so it can read the database URL, the timeout and so on, so each one creates its own:

```java
// src/config/copies/ConfigurationManager.java
package config.copies;

public class ConfigurationManager {

    public String databaseUrl = "localhost:3306";
    public int timeout = 5000;
}
```

```java
// src/config/copies/OrderService.java
package config.copies;

public class OrderService {

    ConfigurationManager cm = new ConfigurationManager();
}
```

`PaymentService` and `UserService` are written exactly the same way, each with its own `new ConfigurationManager()`. Now the timeout has to drop from 5000 to 3000 milliseconds throughout the application:

```java
// src/config/copies/Main.java
package config.copies;

public class Main {

    public static void main(String[] args) {
        OrderService orders = new OrderService();
        PaymentService payments = new PaymentService();
        UserService users = new UserService();

        // the timeout is lowered to 3000 ms, but only through one copy
        orders.cm.timeout = 3000;

        System.out.println("OrderService sees timeout   " + orders.cm.timeout);
        System.out.println("PaymentService sees timeout " + payments.cm.timeout);
        System.out.println("UserService sees timeout    " + users.cm.timeout);
        System.out.println("Same object? " + (orders.cm == payments.cm));
    }
}
```

```text
OrderService sees timeout   3000
PaymentService sees timeout 5000
UserService sees timeout    5000
Same object? false
```

The order service sees 3000, the payment and user services still see 5000. Three services hold three reference variables, `cm`, each pointing to a separate object in the heap, each with its own copy of values that were supposed to be the same. To change one property throughout the application, it has to be changed in every service's copy.

```mermaid
flowchart LR
    OS["OrderService.cm"] --> C1["ConfigurationManager<br/>timeout 3000"]
    PS["PaymentService.cm"] --> C2["ConfigurationManager<br/>timeout 5000"]
    US["UserService.cm"] --> C3["ConfigurationManager<br/>timeout 5000"]
    classDef actor  fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    classDef broken fill:#7a1f1f,stroke:#b03030,stroke-width:1.5px,color:#fff
    class OS,PS,US actor
    class C1,C2,C3 broken
```

This is not like `Student`, where each object really is different. The configuration is meant to be the same for everyone: one database URL, one timeout. Applications are full of objects like this, objects of which multiple copies should never exist. Having one per service costs three things:

| Cost | What happens |
|---|---|
| **wasted memory** | every copy takes space in the heap for values that are identical anyway |
| **inconsistent state** | change the timeout in one copy and the others keep the old value, as the run above shows |
| **coordination** | every change has to be repeated in every copy, and missing one is a bug |

## Two fixes that do not quite work

**Pass one object around.** The Abstract Factory note handed `Application` its factory through the constructor instead of letting it create one, which is constructor injection: a class should not create what it depends on, it should be given it. The three services depend on the configuration manager, so instead of each creating its own, `main` creates one object and passes it into each service's constructor:

```java
// src/config/injected/Main.java
package config.injected;

import config.copies.ConfigurationManager;

public class Main {

    static class OrderService {
        final ConfigurationManager cm;
        OrderService(ConfigurationManager cm) { this.cm = cm; }
    }

    static class PaymentService {
        final ConfigurationManager cm;
        PaymentService(ConfigurationManager cm) { this.cm = cm; }
    }

    public static void main(String[] args) {
        ConfigurationManager configManager = new ConfigurationManager();
        OrderService orders = new OrderService(configManager);
        PaymentService payments = new PaymentService(configManager);

        orders.cm.timeout = 3000;
        System.out.println("PaymentService sees timeout " + payments.cm.timeout);

        // nothing stops anyone from doing this somewhere else
        ConfigurationManager another = new ConfigurationManager();
        System.out.println("A second object's timeout   " + another.timeout);
    }
}
```

```text
PaymentService sees timeout 3000
A second object's timeout   5000
```

The services now share one object, and the payment service sees the new timeout. But nothing stopped the last two lines. As long as `new ConfigurationManager()` can be written, any developer can create a second object by mistake, as many times as they like, pass it to some other part of the application, and the copies and their inconsistent state are back.

**Make the fields static.** Declare the database URL and the timeout `static`, so they belong to the class instead of to each object, and `ConfigurationManager.databaseUrl` is the same value for everyone; change it once and it changes for all. That fixes the inconsistent values, but it still does not stop anyone creating objects of the class, which take up heap memory for nothing, and if someone forgets to make a field static, the inconsistent state returns for that field.

What is wanted is stronger than either: a class that **allows only one object to be created**, and refuses a second one even when someone tries.

## The Singleton pattern

> [!info] Singleton
> A class that allows exactly one object of itself to exist. There can be as many references to that object as needed, but every one of them points to the same object.

The name says it: a single object. In memory, there is one `ConfigurationManager` object in the heap, and any number of references on the stack, `cm1`, `cm2`, `cm3`, all pointing to that one object. Asking for it a second or third time gives back the same object, never a new one.

```mermaid
flowchart LR
    R1["cm1"] -->|points to| O["the one<br/>ConfigurationManager"]
    R2["cm2"] -->|points to| O
    R3["cm3"] -->|points to| O
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    classDef good  fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    class R1,R2,R3 actor
    class O good
```

In a class diagram, a singleton is just its one class, marked with the stereotype `<<singleton>>` above the name, so a reader knows only one object of it can exist:

```mermaid
classDiagram
    class ConfigurationManager:::mech {
        <<singleton>>
        -ConfigurationManager instance$
        -String databaseUrl
        -int timeout
        -ConfigurationManager()
        +getInstance()$ ConfigurationManager
    }
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
```

As in every class diagram in this folder, `-` marks a private member and `+` a public one, and underlined members are static; the steps below explain why each is that way. That is why the pattern is needed. The rest of this note, and the next, is how to make a class a singleton. Once that is understood, the pattern is ready to use.

## Step 1: close the constructor

Start from a plain class. The first obstacle is obvious: anyone can write `ConfigurationManager cm1 = new ConfigurationManager()`, copy the line, change the name to `cm2`, and there are two objects in the heap. What creates them is `new ConfigurationManager()`: it calls the class's **constructor**. Even a class that declares no constructor has one, the default constructor Java supplies, so as long as the constructor can be called, a new object can be created.

So stop it being called. This is where an interesting piece of object-oriented programming comes in: a constructor can be `private`, like a field. A private member cannot be reached from outside the class, so a private constructor cannot be called from outside, and outside code can no longer create an object; the compile error is shown in Step 2, once the class exists.

A private constructor is written like any constructor, the class's name with no return type, just with `private` in front. It is left empty here; there is nothing to initialise.

## Step 2: a method that hands out the object

The constructor worked too well: now not even one object can be created from outside, and one was needed. But code inside the class can still call a private constructor. So the class gets a public method, `getInstance`, whose job is to create the object and hand it out (an **instance** is another word for an object of a class):

```java
// src/config/neweachtime/ConfigurationManager.java
package config.neweachtime;

public class ConfigurationManager {

    private ConfigurationManager() {
    }

    public static ConfigurationManager getInstance() {
        return new ConfigurationManager();
    }
}
```

Code in any other class that still tries `new` is now refused by the compiler:

```java
// src/config/outsider/Outsider.java
package config.outsider;

import config.neweachtime.ConfigurationManager;

public class Outsider {

    public static void main(String[] args) {
        ConfigurationManager cm = new ConfigurationManager();
    }
}
```

```text
src/config/outsider/Outsider.java:9: error: ConfigurationManager() has private access in ConfigurationManager
        ConfigurationManager cm = new ConfigurationManager();
                                  ^
1 error
```

`getInstance` is `static`, and it has to be. An ordinary method is called on an object, `cm.getInstance()`, and the whole point is that there is no object yet. A static method belongs to the class, so it is called on the class name: `ConfigurationManager.getInstance()`. But this version still fails:

```java
// src/config/neweachtime/Main.java
package config.neweachtime;

public class Main {

    public static void main(String[] args) {
        ConfigurationManager cm1 = ConfigurationManager.getInstance();
        ConfigurationManager cm2 = ConfigurationManager.getInstance();
        System.out.println("Same object? " + (cm1 == cm2));
    }
}
```

```text
Same object? false
```

`==` on two references asks whether they point to the same object, and they do not. `getInstance` calls `new` on every call, so moving the `new` inside the class changed nothing: every call still produces a new object.

## Step 3: create it once and keep it

So do not hand out a new object each time. Create one object of the class, store it in a field, and return that same object on every call. The field is called `instance`.

It must be `static`, for two reasons. A static method cannot read an ordinary (instance) field, since there is no object to read it from. Here is the Step 2 file edited to keep the object in an ordinary field; this edit does not compile:

```java
// src/config/neweachtime/ConfigurationManager.java
package config.neweachtime;

public class ConfigurationManager {

    private ConfigurationManager instance = new ConfigurationManager();

    private ConfigurationManager() {
    }

    public static ConfigurationManager getInstance() {
        return instance;
    }
}
```

```text
src/config/neweachtime/ConfigurationManager.java:12: error: non-static variable instance cannot be referenced from a static context
        return instance;
               ^
1 error
```

and it is the logical choice anyway: there is only one instance, so it belongs to the whole class, not to any object. It must also be `private`. If it were public, any code could reach it directly, even set it to `null`, so the only way in should be `getInstance`.

## Eager initialisation

Put the three steps together and the result is the first working singleton:

```java
// src/config/eager/ConfigurationManager.java
package config.eager;

public final class ConfigurationManager {

    private static final ConfigurationManager INSTANCE =
            new ConfigurationManager();

    private final String databaseUrl = "localhost:3306";
    private volatile int timeout = 5000;

    private ConfigurationManager() {
        System.out.println("Object created by: "
                + Thread.currentThread().getName());
    }

    public static ConfigurationManager getInstance() {
        return INSTANCE;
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

The object is created by the field's own initialiser, `new ConfigurationManager()`, and `getInstance` only ever returns it. The constructor prints which thread created the object, which shows when creation happens. The getters and setter are ordinary.

```java
// src/config/eager/Main.java
package config.eager;

public class Main {

    public static void main(String[] args) {
        System.out.println("main started");

        ConfigurationManager cm1 = ConfigurationManager.getInstance();
        ConfigurationManager cm2 = ConfigurationManager.getInstance();

        System.out.println("Same object? " + (cm1 == cm2));
        System.out.println(cm1.getDatabaseUrl() + ", timeout " + cm1.getTimeout());

        cm1.setTimeout(3000);
        System.out.println("Timeout seen through cm2: " + cm2.getTimeout());
    }
}
```

```text
main started
Object created by: main
Same object? true
localhost:3306, timeout 5000
Timeout seen through cm2: 3000
```

The constructor ran exactly once, and `cm1 == cm2` is `true`: both references point to the same object, and a timeout changed through `cm1` is the timeout seen through `cm2`. Ordinary code has no way left to create a second object: the constructor is private, and the only way in is `getInstance`, which returns the object that already exists. (Ordinary code; the limits of that promise are at the end of this note.)

This is called **eager initialisation**: the instance is created as early as possible, the moment the class itself is set up, before anyone has asked for it. When exactly is that? Java **initialises** a class, running its static field initialisers, the first time the class is actually used: an object of it is created, one of its static methods is called, or one of its static fields is used, and also when code loads the class by name. Here the first use was the first `getInstance` call, which is why `main started` printed before `Object created by: main`. Declaring a variable of the type is not a use, so a program that never touches the class never creates the object.

So in this small program eager and lazy look alike. They differ as soon as the class is initialised for any reason other than `getInstance`. Loading a class by name, which frameworks routinely do when they start, is one such reason:

```java
// src/config/timing/LoadByName.java
package config.timing;

public class LoadByName {

    public static void main(String[] args) throws Exception {
        System.out.println("loading the eager class by name");
        Class.forName("config.eager.ConfigurationManager");

        System.out.println("loading the lazy class by name");
        Class.forName("config.lazy.ConfigurationManager");

        System.out.println("done, getInstance never called");
    }
}
```

```text
loading the eager class by name
Object created by: main
loading the lazy class by name
done, getInstance never called
```

The eager class built its object the moment it was loaded, though nobody asked for it; the lazy class, loaded the same way, built nothing.

Three details of this version are worth a word. The field is `static final INSTANCE`: `final` means it can never be pointed at another object once set, and a name in capitals is the usual convention for such a constant. The timeout is declared `private volatile int timeout`; what `volatile` does is explained in the next note.

The class itself is marked `final`, which means no class can extend it. That is not strictly needed, since a class whose only constructor is private already cannot be extended from outside. Here a class tries to extend the Step 2 `ConfigurationManager`, which is not marked `final` but has only a private constructor:

```java
// src/config/special/Special.java
package config.special;

public class Special extends config.neweachtime.ConfigurationManager {
}
```

```text
src/config/special/Special.java:4: error: ConfigurationManager() has private access in ConfigurationManager
public class Special extends config.neweachtime.ConfigurationManager {
       ^
1 error
```

Writing `final` anyway states outright that this is a one-of-a-kind class.

## Lazy initialisation

Eager initialisation has one weakness. Here the constructor is trivial, but what if creating the object were expensive: slow, because it first has to create helper objects, or establish a connection to a database? Eager initialisation pays that cost the moment the class is initialised, for whatever reason, and if that happens when nobody ever calls `getInstance`, the time is wasted.

So the second way is **lazy initialisation**: don't create the object until it is actually needed. Frameworks use the same idea; Spring Boot, a widely used Java framework that creates and wires an application's objects for it, can create its objects lazily. The instance starts as `null`, and `getInstance` creates the object only on the first call:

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

On the first call, `instance` is `null`, so the `if` is entered and the object is created; a private constructor can be called from inside the class. On every later call, `instance` already points to that object, the `if` is skipped, and the same object is returned. Writing `= null` is optional, since a static reference field starts as `null` anyway.

```java
// src/config/lazy/Main.java
package config.lazy;

public class Main {

    public static void main(String[] args) {
        System.out.println("main started");

        ConfigurationManager cm1 = ConfigurationManager.getInstance();
        System.out.println("first getInstance returned");
        ConfigurationManager cm2 = ConfigurationManager.getInstance();

        System.out.println("Same object? " + (cm1 == cm2));
    }
}
```

```text
main started
Object created by: main
first getInstance returned
Same object? true
```

Nothing was created until the first `getInstance`, and the second call returned the same object.

```mermaid
flowchart TB
    G["getInstance()"] --> Q{"instance == null?"}
    Q -->|"yes: first call"| N["instance = new ConfigurationManager()"]
    Q -->|"no: every later call"| R["return instance"]
    N --> R
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    class G mech
    class Q step
    class N,R good
```

| | Eager | Lazy |
|---|---|---|
| when the object is created | when the class is initialised | on the first `getInstance` call |
| creation triggered by | anything that initialises the class: `getInstance`, another static member, loading by name | only `getInstance` |
| `getInstance` | returns the field | checks for `null`, creates once, returns |

## What a private constructor does not guarantee

The promise so far is that ordinary code cannot create a second object. Java has ways around ordinary code. **Reflection** is Java's facility for inspecting and calling a class's members at runtime, including private ones that normal code cannot reach:

```java
// src/config/breaking/ReflectionCheck.java
package config.breaking;

import config.eager.ConfigurationManager;
import java.lang.reflect.Constructor;

public class ReflectionCheck {

    public static void main(String[] args) throws Exception {
        ConfigurationManager official = ConfigurationManager.getInstance();

        Constructor<ConfigurationManager> constructor =
                ConfigurationManager.class.getDeclaredConstructor();
        constructor.setAccessible(true);
        ConfigurationManager second = constructor.newInstance();

        System.out.println("Same object? " + (official == second));
    }
}
```

```text
Object created by: main
Object created by: main
Same object? false
```

The constructor ran twice: once for the official instance, once through reflection, and the two are different objects. Two more routes lead to the same result. If the class can be **serialised** (written out as bytes and read back in, which needs it to implement `Serializable`), reading it back creates a new object unless the class takes extra steps to return the existing one. And each **class loader**, the part of the JVM that loads class files, gets its own copy of the class, with its own static `INSTANCE`, so an application that loads the class through two class loaders has two singletons.

> [!tip] Singleton guarantees and does not guarantee
> It guarantees that code going through the class normally, by calling `getInstance`, always gets the same object, and that `new` from outside the class does not compile. It does not guarantee a single object against reflection, against deserialisation of a `Serializable` class, or across separate class loaders or separate JVMs.

All of this assumes a single thread is running the code.
