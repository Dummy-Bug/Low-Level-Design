The Strategy notes dealt with how an object behaves: a player handed its attack from outside. Strategy is a behavioural pattern, one of the three families of design patterns set out at the start of this folder. This note moves to the creational family, the patterns about **how an object should be created**. The first of them is the **Factory pattern**, one of the most used patterns in low level design and in real applications alike. Factory, Builder, Prototype and Singleton are all creational; Factory comes first.

## A button on every operating system

Imagine building an application that has to run on several operating systems: Windows, Mac, Linux, Android and so on. The backend, the server side, can be the same everywhere. The trouble is the user interface (UI): the screens are drawn by each operating system its own way, and the application should support all of them, so it has to be **cross-platform**.

Take one element of that UI, a button. A button should load properly on every platform. Its colour and shape may change a little from one operating system to the next, and the code that draws it will differ, but its operation stays the same: a button that submits a form submits it on Windows, on Android, on Linux and on Mac alike. Only its appearance, its implementation, changes. For now, ignore everything else in the UI and focus on rendering one button, where **rendering** means drawing it on the screen.

What the object-oriented fundamentals suggest first is familiar: when one thing has several implementations, put an abstraction on top and give each implementation a class of its own. So `Button` gets one method, `render`, which it only declares, and each operating system gets a class that implements it:

```java
// src/ui/direct/Button.java
package ui.direct;

public interface Button {

    void render();
}
```

```java
// src/ui/direct/WindowsButton.java
package ui.direct;

public class WindowsButton implements Button {

    @Override
    public void render() {
        System.out.println("Rendering Windows Button");
    }
}
```

```java
// src/ui/direct/MacButton.java
package ui.direct;

public class MacButton implements Button {

    @Override
    public void render() {
        System.out.println("Rendering Mac Button");
    }
}
```

Each `render` only prints a line here. A real one would hold the code that actually draws a button on that operating system; that implementation is ignored for now.

```mermaid
classDiagram
    direction TB
    class Button:::mech {
        <<interface>>
        +render() void
    }
    class WindowsButton:::good {
        +render() void
    }
    class MacButton:::good {
        +render() void
    }
    Button <|.. WindowsButton : implements
    Button <|.. MacButton : implements
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
```

This is **abstraction**, describing what something does (a button can `render`) apart from how each version does it, combined with polymorphism, one call running different code depending on the object behind the reference, as the player's `attack` did in the Strategy notes: any code that needs a button holds a reference of type `Button`, and whether a `WindowsButton` or a `MacButton` is passed in decides which `render` runs. Nothing about these classes is wrong. The question is who decides which one to create.

## Creating the button inside every screen

A button is rendered on some screen. Start with a login screen. It shows on Windows, on Mac, on Android, and the elements on it differ by operating system: on Windows it must render the Windows button, on Mac the Mac button. Its `render` method draws the whole login screen, with the button last.

How does `render` know which operating system it is on? Since no better tool has been introduced yet, the obvious first attempt is to pass the operating system in as a string and let the screen choose:

```java
// src/ui/direct/LoginScreen.java
package ui.direct;

public class LoginScreen {

    public void render(String os) {

        // login screen render code....

        Button button;
        if (os.equalsIgnoreCase("Windows")) {
            button = new WindowsButton();
        } else if (os.equalsIgnoreCase("Mac")) {
            button = new MacButton();
        } else {
            throw new IllegalArgumentException("Unsupported OS: " + os);
        }

        button.render();
    }
}
```

Strings are compared with `equalsIgnoreCase`, so `Windows`, `windows` and `WINDOWS` all match. Any operating system with no button class throws an `IllegalArgumentException`, a validation step: there is no button to give it. An application has many screens, not just the login screen: a settings screen, a sign-up screen, a contact screen. Every one of them that shows a button carries the same choice:

```java
// src/ui/direct/SettingsScreen.java
package ui.direct;

public class SettingsScreen {

    public void render(String os) {

        // settings screen render code....

        Button button;
        if (os.equalsIgnoreCase("Windows")) {
            button = new WindowsButton();
        } else if (os.equalsIgnoreCase("Mac")) {
            button = new MacButton();
        } else {
            throw new IllegalArgumentException("Unsupported OS: " + os);
        }

        button.render();
    }
}
```

```java
// src/ui/direct/Main.java
package ui.direct;

public class Main {

    public static void main(String[] args) {

        String os = "Windows";

        new LoginScreen().render(os);
        new SettingsScreen().render(os);
    }
}
```

```text
Rendering Windows Button
Rendering Windows Button
```

It runs. But the design is poor, and four problems can be read straight off it, using only the principles already known:

| Problem | What it means here |
|---|---|
| **tight coupling with concrete classes** | **coupling** is how strongly one class depends on another; `LoginScreen.render` writes `new WindowsButton()` and `new MacButton()` itself, so the screen depends directly on both concrete classes and changes whenever they do. A loose design, where the screen depends only on `Button`, is what is wanted |
| **Single Responsibility Principle broken** | a class should have one reason to change; the login screen's job is to render the login screen, but it also decides which button to create and creates it. Here creation is one line, but if a Windows button needed values initialised and passed to its constructor first, all of that would sit inside `render` too |
| **Open-Closed Principle broken** | a class should be extended by adding code, not by editing it; supporting Linux means opening `LoginScreen`, adding `else if (os.equalsIgnoreCase("Linux"))` and a `new LinuxButton()` |
| **Don't Repeat Yourself broken** | the same object-creation logic is copied into every screen; with 50 screens, a change to how a button is created is made in 50 places |

```mermaid
flowchart LR
    L["LoginScreen.render(os)"] -->|new| W["WindowsButton"]
    L -->|new| M["MacButton"]
    S["SettingsScreen.render(os)"] -->|new| W
    S -->|new| M
    U["SignUpScreen, ContactScreen...<br/>the same if-else again"] -->|new| W
    U -->|new| M
    classDef broken fill:#7a1f1f,stroke:#b03030,stroke-width:1.5px,color:#fff
    classDef good   fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    class L,S,U broken
    class W,M good
```

Put as questions, the problem is clear. Should the login screen know how to create a button? No. Should it know how a Windows button or a Mac button is implemented? No. Should it know how many kinds of button exist, one per operating system? No. All it needs is to render a button for the operating system it was opened on. It should not carry the responsibility of creating buttons, counting them and knowing their implementations.

The `new` keyword itself is not the villain. Every application has to create objects somewhere, and a factory uses `new` inside it too. The question is where the decision of which class to create belongs.

## Factory is three patterns

Before going into the Factory pattern, one thing to clear up: Factory is not a single design pattern. It is an umbrella term over three smaller, related patterns.

| Pattern | In one line |
|---|---|
| **Simple Factory** | one class holds the creation logic and returns the right object for what the client asks |
| **Factory Method** | a parent class leaves one creation method abstract, and each subclass decides what to create |
| **Abstract Factory** | one factory creates a whole family of related objects that belong together |

```mermaid
flowchart TB
    F["the Factory pattern<br/>an umbrella term"] --> SF["Simple Factory<br/>this note"]
    F --> FM["Factory Method"]
    F --> AF["Abstract Factory"]
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    class F mech
    class SF good
    class FM,AF step
```

Interestingly, Simple Factory is **not considered a design pattern** at all: it is not one of the 23 in the standard catalogue. It counts as a design principle, an idiom, a good coding practice. Factory Method and Abstract Factory are the actual design patterns. All three are worth learning, though, because most of the time, around 80% of it, a Simple Factory is all a problem needs, and there is no need to go as far as Factory Method or Abstract Factory.

> [!important] Some principle will break, as a trade-off.
> Strategy broke Liskov on purpose with `FlyNoWay`. The Factory patterns will break a principle here and there as well. A pattern that tried to follow every principle at every point would be very hard to keep clean, so each break is a trade-off: something to recognise, name, and improve on where possible.

## The Simple Factory

The fix starts from a plain question: why does the screen have to know how a button is created? If creating a Windows button were complicated, with values to prepare and pass in first, the screen would carry all of that too, and so would every other screen.

So introduce a factory. A **factory** is a special class whose job is creating objects. A real-life factory is where things are made; in clean code, a factory is where objects are made, and calling such a class a factory is a convention. The screen stops creating the button and asks the factory for one: factory, create a button and give it to me. The screen's code no longer has to look at how a button class is created.

```java
// src/ui/simplefactory/ButtonFactory.java
package ui.simplefactory;

import ui.simplefactory.product.Button;
import ui.simplefactory.product.LinuxButton;
import ui.simplefactory.product.MacButton;
import ui.simplefactory.product.WindowsButton;

public class ButtonFactory {

    public static Button createButton(String os) {

        if ("Windows".equalsIgnoreCase(os)) {
            return new WindowsButton();
        }
        else if ("Mac".equalsIgnoreCase(os)) {
            return new MacButton();
        }
        else if ("Linux".equalsIgnoreCase(os)) {
            return new LinuxButton();
        }

        throw new IllegalArgumentException("Unsupported OS: " + os);
    }
}
```

`ButtonFactory` holds exactly the creation code the screens used to hold, and a Linux branch beside the other two. It takes the operating system as an argument, decides which concrete class to create, and returns the result as a `Button`, not as a `WindowsButton` or `MacButton`. The `if`-`else` chain has moved out of the screens into this one class: the factory now does the job the login screen used to do.

`createButton` is `static`, which is the one change from a plain method. A static method belongs to the class itself, so it is called on the class name, `ButtonFactory.createButton(os)`, and no client has to create a `ButtonFactory` object or keep one in a field. A Simple Factory can equally use an ordinary method on an object; `static` is a convenience. An operating system with no button gets an `IllegalArgumentException`, unsupported operating system.

The button classes stay as they were, with one more beside them, in a `product` package:

```java
// src/ui/simplefactory/product/Button.java
package ui.simplefactory.product;

public interface Button {

    void render();
}
```

```java
// src/ui/simplefactory/product/WindowsButton.java
package ui.simplefactory.product;

public class WindowsButton implements Button {

    @Override
    public void render() {
        System.out.println("Rendering Windows Button");
    }
}
```

```java
// src/ui/simplefactory/product/MacButton.java
package ui.simplefactory.product;

public class MacButton implements Button {

    @Override
    public void render() {
        System.out.println("Rendering Mac Button");
    }
}
```

```java
// src/ui/simplefactory/product/LinuxButton.java
package ui.simplefactory.product;

public class LinuxButton implements Button {

    @Override
    public void render() {
        System.out.println("Rendering Linux Button");
    }
}
```

The screens, in a `client` package, now ask the factory. `render` still takes the operating system, as a string; it just passes it on.

```java
// src/ui/simplefactory/client/LoginScreen.java
package ui.simplefactory.client;

import ui.simplefactory.ButtonFactory;
import ui.simplefactory.product.Button;

public class LoginScreen {

    public void render(String os) {

        // login screen render code....

        Button button = ButtonFactory.createButton(os);
        button.render();
    }
}
```

```java
// src/ui/simplefactory/client/SettingsScreen.java
package ui.simplefactory.client;

import ui.simplefactory.ButtonFactory;
import ui.simplefactory.product.Button;

public class SettingsScreen {

    public void render(String os) {

        Button button = ButtonFactory.createButton(os);
        button.render();
    }
}
```

```java
// src/ui/simplefactory/Main.java
package ui.simplefactory;

import ui.simplefactory.client.LoginScreen;
import ui.simplefactory.client.SettingsScreen;

public class Main {

    public static void main(String[] args) {

        String os = "Mac";

        LoginScreen loginScreen = new LoginScreen();
        loginScreen.render(os);

        SettingsScreen settingsScreen = new SettingsScreen();
        settingsScreen.render(os);
    }
}
```

```text
Rendering Mac Button
Rendering Mac Button
```

Both screens rendered the button for the operating system they were given, `Mac`, and with `String os = "Windows"` both would print `Rendering Windows Button`. There is no `if`-`else` left in either screen.

```mermaid
---
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    autonumber
    participant M as Main
    box rgba(75,85,99,0.45) The client
        participant L as LoginScreen
    end
    box rgba(47,110,166,0.45) The factory
        participant F as ButtonFactory
    end
    box rgba(176,138,46,0.45) The product
        participant B as MacButton
    end
    M->>L: render("Mac")
    L->>F: createButton("Mac")
    F->>B: new MacButton()
    F-->>L: a Button
    L->>B: render()
    B-->>L: prints Rendering Mac Button
```

## What it fixed and what it did not

Go back to the four problems.

| Problem | After Simple Factory |
|---|---|
| Single Responsibility | **solved**: the screen's job is to render the screen; the factory's job is to create buttons |
| Don't Repeat Yourself | **solved**: the creation logic lives in one place; a change to how buttons are created is made once, not in 50 screens |
| Open-Closed | **still broken**: a new button type means opening `ButtonFactory` and adding another `else if` |
| tight coupling | **still there**: the factory itself names every concrete class, and every client names the concrete `ButtonFactory` |

Two of the four are solved, and the design is simpler. Open-Closed is broken in every Simple Factory by its nature, but now the editing happens in one class instead of every screen.

> [!tip] Simple Factory guarantees and does not guarantee
> It guarantees that clients never create products themselves and never repeat the creation logic, so a change to creation is made in one place. It does not guarantee that a new product can be added without editing code: the factory's chain of conditions grows with every product.

## The definition and the standard diagram

> A Simple Factory is a creational design idiom that encapsulates object creation logic inside a dedicated class and returns an appropriate concrete implementation based on the client's requirement.

It says idiom, not pattern, on purpose. It keeps the creation logic inside a class of its own, and it returns a concrete object chosen by what the client asks for: a client that wants the Windows object passes `Windows` and receives a Windows button.

The vocabulary for the parts:

| Role | What it is | Here |
|---|---|---|
| **product** | the abstraction for what gets created, usually an interface (an abstract class also works) | `Button` |
| **concrete product** | one implementation of the product | `WindowsButton`, `MacButton`, `LinuxButton` |
| **factory** | creates a concrete product, chosen by the argument it is given | `ButtonFactory` |
| **client** | uses the factory to get a product, then uses the product | `LoginScreen`, `SettingsScreen` |

The client uses a factory to create a product. With a static creation method, the client does not even hold a reference to the factory; it calls the method on the class name.

```mermaid
classDiagram
    direction LR
    class Client:::actor {
        +render(os: String) void
    }
    class Factory:::mech {
        +createProduct(type: String)$ Product
    }
    class Product:::step {
        <<interface>>
        +operation() void
    }
    class ConcreteProductA:::good {
        +operation() void
    }
    class ConcreteProductB:::good {
        +operation() void
    }
    Client ..> Factory : asks for a product
    Factory ..> ConcreteProductA : creates
    Factory ..> ConcreteProductB : creates
    Product <|.. ConcreteProductA
    Product <|.. ConcreteProductB
    Client ..> Product : uses
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    classDef mech  fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef step  fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef good  fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
```

The underlined `createProduct` is how a class diagram marks a static method. The dashed arrows are dependencies: the client calls the factory and uses whatever product comes back, and the factory creates each concrete product. A factory is worth having when there are several concrete implementations, when the choice comes from runtime input or configuration, when creating an object needs extra setup or validation, when the same creation logic would otherwise be repeated across clients, or when clients should not know the concrete classes at all.
