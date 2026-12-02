The previous note replaced the Simple Factory's chain of conditions with Factory Method: an abstract `Dialog` whose subclasses each decide which button to create, so a new platform arrives as new classes and nothing existing is edited. Every design so far has created one kind of product, a button. The third pattern under the Factory umbrella, **Abstract Factory**, takes the idea one step further, to creating several kinds of product that belong together.

## Product families

A real UI has more than buttons: checkboxes, radio buttons, text fields, dropdowns. Add one more product type, a checkbox, and render it the same way as a button, on every operating system.

Now a new word. A **product family** is a set of products that belong to one particular group. On the Windows operating system there is a Windows button, a Windows checkbox, a Windows radio button; on Mac, a Mac button, a Mac checkbox, and the rest. All the Windows pieces belong together because they are all part of Windows, and all the Mac pieces belong together because they are all part of Mac.

| Product type | Windows family | Mac family |
|---|---|---|
| button | `WindowsButton` | `MacButton` |
| checkbox | `WindowsCheckbox` | `MacCheckbox` |

A Windows UI should use Windows buttons and Windows checkboxes together, never a mix. Product families turn out to be exactly what Abstract Factory is for.

The checkbox is a product like the button: a `Checkbox` interface with one method, `render`, and one implementation per operating system. The full set of product classes appears at the end of this note.

## Why two Simple Factories are not enough

The first idea is to reuse what already works. The Simple Factory had `ButtonFactory.createButton(os)`; write a second one beside it, `CheckboxFactory.createCheckbox(os)`, with the same chain of conditions for checkboxes, and a third for radio buttons, and so on.

```java
// src/ui/twofactories/ButtonFactory.java
package ui.twofactories;

import ui.abstractfactory.product.Button;
import ui.abstractfactory.product.MacButton;
import ui.abstractfactory.product.WindowsButton;

public class ButtonFactory {

    public static Button createButton(String os) {
        if (os.equalsIgnoreCase("Windows")) {
            return new WindowsButton();
        } else if (os.equalsIgnoreCase("Mac")) {
            return new MacButton();
        }
        throw new IllegalArgumentException("Unsupported OS: " + os);
    }
}
```

```java
// src/ui/twofactories/CheckboxFactory.java
package ui.twofactories;

import ui.abstractfactory.product.Checkbox;
import ui.abstractfactory.product.MacCheckbox;
import ui.abstractfactory.product.WindowsCheckbox;

public class CheckboxFactory {

    public static Checkbox createCheckbox(String os) {
        if (os.equalsIgnoreCase("Windows")) {
            return new WindowsCheckbox();
        } else if (os.equalsIgnoreCase("Mac")) {
            return new MacCheckbox();
        }
        throw new IllegalArgumentException("Unsupported OS: " + os);
    }
}
```

Does this solve the problem? It does, in the sense that every product can be created. But it brings difficulties, and the worst shows up in the code that uses them. Suppose the application is running on a Mac. The client asks the button factory for a Mac button, then asks the checkbox factory for a checkbox, and by mistake passes `Windows`:

```java
// src/ui/twofactories/Main.java
package ui.twofactories;

import ui.abstractfactory.product.Button;
import ui.abstractfactory.product.Checkbox;

public class Main {

    public static void main(String[] args) {

        // The app is running on a Mac
        Button button = ButtonFactory.createButton("Mac");
        Checkbox checkbox = CheckboxFactory.createCheckbox("Windows"); // a slip

        button.render();
        checkbox.render();
    }
}
```

```text
Rendering Mac Button
Rendering Windows Checkbox
```

Both calls are valid on their own, the code compiles and runs, and the result is a Mac button next to a Windows checkbox. Here the two classes only print, so nothing visibly fails. In a real UI, a Mac application would be drawing a Windows-style checkbox among Mac components, one that looks and behaves differently from everything around it, and code written against the Mac family's behaviour would be handed something else: exactly the kind of inconsistency that turns into bugs. Nothing in the design keeps the chosen platform consistent across related products. On top of that, the old problems remain: Open-Closed breaks every time an operating system is added, the factories are tightly coupled to concrete classes, every factory keeps growing, and now there are two factories to manage, soon more.

```mermaid
flowchart LR
    C["client on a Mac"] -->|"createButton(Mac)"| BF["ButtonFactory"]
    C -->|"createCheckbox(Windows)<br/>a slip"| CF["CheckboxFactory"]
    BF --> MB["MacButton"]
    CF --> WC["WindowsCheckbox"]
    classDef actor  fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    classDef step   fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef good   fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef broken fill:#7a1f1f,stroke:#b03030,stroke-width:1.5px,color:#fff
    class C actor
    class BF,CF step
    class MB good
    class WC broken
```

What is wanted instead: the client should not have to tell each factory which operating system each product is for, product by product, where it could get one wrong. It should choose the family **once**, by creating one factory for that family, and then ask that one factory for every product. A Windows factory gives the Windows family, a Windows button and a Windows checkbox; a Mac factory gives a Mac button and a Mac checkbox. Once a Windows factory exists, every product that comes out of it is a Windows product.

## The abstract factory

The products form two hierarchies: `Button` with its implementations, and `Checkbox` with its implementations. On top of them goes one factory for the graphical user interface (GUI), `GUIFactory`, with one creation method per product type. It is an interface: both methods are only declared.

```java
// src/ui/abstractfactory/factory/GUIFactory.java
package ui.abstractfactory.factory;

import ui.abstractfactory.product.Button;
import ui.abstractfactory.product.Checkbox;

public interface GUIFactory {

    Button createButton();

    Checkbox createCheckbox();
}
```

Each family then gets its own implementation of that interface. `WindowsFactory` implements `GUIFactory`, its `createButton` creates a Windows button and its `createCheckbox` a Windows checkbox. `MacFactory` does the same for Mac.

```java
// src/ui/abstractfactory/factory/WindowsFactory.java
package ui.abstractfactory.factory;

import ui.abstractfactory.product.Button;
import ui.abstractfactory.product.Checkbox;
import ui.abstractfactory.product.WindowsButton;
import ui.abstractfactory.product.WindowsCheckbox;

public class WindowsFactory implements GUIFactory {

    @Override
    public Button createButton() {
        return new WindowsButton();
    }

    @Override
    public Checkbox createCheckbox() {
        return new WindowsCheckbox();
    }
}
```

```java
// src/ui/abstractfactory/factory/MacFactory.java
package ui.abstractfactory.factory;

import ui.abstractfactory.product.Button;
import ui.abstractfactory.product.Checkbox;
import ui.abstractfactory.product.MacButton;
import ui.abstractfactory.product.MacCheckbox;

public class MacFactory implements GUIFactory {

    @Override
    public Button createButton() {
        return new MacButton();
    }

    @Override
    public Checkbox createCheckbox() {
        return new MacCheckbox();
    }
}
```

One factory now creates two products, and the factories themselves are divided by family: Windows products come only from the Windows factory, Mac products only from the Mac factory.

```mermaid
classDiagram
    direction TB
    class GUIFactory:::mech {
        <<interface>>
        +createButton() Button
        +createCheckbox() Checkbox
    }
    class WindowsFactory:::step {
        +createButton() Button
        +createCheckbox() Checkbox
    }
    class MacFactory:::step {
        +createButton() Button
        +createCheckbox() Checkbox
    }
    class WindowsButton:::good
    class WindowsCheckbox:::good
    class MacButton:::good
    class MacCheckbox:::good
    GUIFactory <|.. WindowsFactory : implements
    GUIFactory <|.. MacFactory : implements
    WindowsFactory ..> WindowsButton : creates
    WindowsFactory ..> WindowsCheckbox : creates
    MacFactory ..> MacButton : creates
    MacFactory ..> MacCheckbox : creates
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
```

Notice what moved to the top. The Simple Factory put the product on top, a button factory, with the operating systems underneath as its cases: a Windows button or a Mac button. Abstract Factory puts the operating system on top, a Windows factory, with the products underneath: the button it makes and the checkbox it makes.

## The client

One piece is left, the client, here called `Application`, which could equally be any code that builds a UI. It has a has-a relationship with `GUIFactory`: it receives a factory through its constructor, and from that factory it creates its button and its checkbox. Handing an object its dependency through the constructor like this is **constructor injection**. `renderUI` then renders the whole UI at once.

```java
// src/ui/abstractfactory/Application.java
package ui.abstractfactory;

import ui.abstractfactory.factory.GUIFactory;
import ui.abstractfactory.product.Button;
import ui.abstractfactory.product.Checkbox;

public class Application {

    private final Button button;
    private final Checkbox checkbox;

    public Application(GUIFactory factory) {
        this.button = factory.createButton();
        this.checkbox = factory.createCheckbox();
    }

    public void renderUI() {
        button.render();
        checkbox.render();
    }
}
```

`Application` knows only `GUIFactory`, `Button` and `Checkbox`, the three abstractions. It never names a Windows or Mac class. If it was handed a `WindowsFactory`, `factory.createButton()` runs the Windows factory's version and produces a Windows button, and `factory.createCheckbox()` a Windows checkbox; handed a `MacFactory`, it gets the Mac pair. A mismatched pair can no longer happen, because both products come from the same factory.

The driver code chooses a factory from the operating system and gives it to the application:

```java
// src/ui/abstractfactory/Main.java
package ui.abstractfactory;

import ui.abstractfactory.factory.GUIFactory;
import ui.abstractfactory.factory.LinuxFactory;
import ui.abstractfactory.factory.MacFactory;
import ui.abstractfactory.factory.WindowsFactory;

public class Main {

    public static void main(String[] args) {

        String os = "Mac";

        GUIFactory factory;

        if ("Windows".equalsIgnoreCase(os)) {
            factory = new WindowsFactory();
        }
        else if ("Mac".equalsIgnoreCase(os)) {
            factory = new MacFactory();
        }
        else if ("Linux".equalsIgnoreCase(os)) {
            factory = new LinuxFactory();
        }
        else {
            throw new IllegalArgumentException("Unsupported OS: " + os);
        }

        Application application = new Application(factory);
        application.renderUI();
    }
}
```

```text
Rendering Mac Button
Rendering Mac Checkbox
```

With `os` set to `Mac`, the whole UI is the Mac family. With `Windows`, it would print `Rendering Windows Button` and `Rendering Windows Checkbox`. `Application` itself does not change; only the concrete factory handed to it does.

> [!note] The `if`-`else` in `Main` is not a design flaw.
> `Main` is driver code that imitates a real input. In a real application the operating system would come from the user interface or an API call, and the factory would be picked from that once, at startup. Since no API is being called here, the choice is written in `Main`; it can be ignored, and no design principle is being broken by it.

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
        participant A as Application
    end
    box rgba(47,110,166,0.45) The chosen family
        participant F as MacFactory
    end
    M->>F: new MacFactory()
    M->>A: new Application(factory)
    A->>F: createButton()
    F-->>A: a MacButton
    A->>F: createCheckbox()
    F-->>A: a MacCheckbox
    M->>A: renderUI()
    Note over A: renders the button,<br/>then the checkbox
```

## A new family against a new product

Two different kinds of change can come along, and Abstract Factory treats them very differently.

**A new family: Linux.** Add one class per product, a `LinuxButton` and a `LinuxCheckbox`, saying how each looks on Linux, and one new factory, `LinuxFactory`, that implements `GUIFactory`, with `createButton` creating the Linux button and `createCheckbox` the Linux checkbox. Nothing existing is edited: the Open-Closed Principle does not break at all. The startup code only has to be able to pick `LinuxFactory` when it is needed.

```java
// src/ui/abstractfactory/factory/LinuxFactory.java
package ui.abstractfactory.factory;

import ui.abstractfactory.product.Button;
import ui.abstractfactory.product.Checkbox;
import ui.abstractfactory.product.LinuxButton;
import ui.abstractfactory.product.LinuxCheckbox;

public class LinuxFactory implements GUIFactory {

    @Override
    public Button createButton() {
        return new LinuxButton();
    }

    @Override
    public Checkbox createCheckbox() {
        return new LinuxCheckbox();
    }
}
```

**A new product: a radio button.** Adding the radio button's own hierarchy is fine: a `RadioButton` interface, with a Windows radio button and a Mac radio button under it. So far nothing breaks. But every factory must now be able to create one, so `GUIFactory` itself has to be opened and given a third method, and the moment it is, every existing factory stops compiling until it implements that method too:

```java
// src/ui/abstractfactory/factory/GUIFactory.java
package ui.abstractfactory.factory;

import ui.abstractfactory.product.Button;
import ui.abstractfactory.product.Checkbox;
import ui.abstractfactory.product.RadioButton;

public interface GUIFactory {

    Button createButton();

    Checkbox createCheckbox();

    RadioButton createRadioButton();
}
```

```text
src/ui/abstractfactory/factory/LinuxFactory.java:9: error: LinuxFactory is not abstract and does not override abstract method createRadioButton() in GUIFactory
public class LinuxFactory implements GUIFactory {
       ^
src/ui/abstractfactory/factory/MacFactory.java:9: error: MacFactory is not abstract and does not override abstract method createRadioButton() in GUIFactory
public class MacFactory implements GUIFactory {
       ^
src/ui/abstractfactory/factory/WindowsFactory.java:9: error: WindowsFactory is not abstract and does not override abstract method createRadioButton() in GUIFactory
public class WindowsFactory implements GUIFactory {
       ^
3 errors
```

`WindowsFactory`, `MacFactory` and `LinuxFactory` all have to be opened and given a `createRadioButton`, the Windows one creating a Windows radio button, the Mac one a Mac radio button. Adding a product edits the interface and every factory: the Open-Closed Principle breaks.

| Change | What has to be written | Existing code edited? |
|---|---|---|
| new family (Linux) | `LinuxButton`, `LinuxCheckbox`, `LinuxFactory` | no: Open-Closed holds |
| new product type (radio button) | `RadioButton` and its implementations, a `createRadioButton` in `GUIFactory` and in every factory | yes: Open-Closed breaks |

```mermaid
flowchart TB
    subgraph FAM["new family: Linux"]
        LF["LinuxFactory"] --> LB["LinuxButton"]
        LF --> LC["LinuxCheckbox"]
    end
    subgraph PROD["new product: radio button"]
        G["GUIFactory<br/>+ createRadioButton()"] --> WF["WindowsFactory edited"]
        G --> MF["MacFactory edited"]
        G --> XF["LinuxFactory edited"]
    end
    classDef good   fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef broken fill:#7a1f1f,stroke:#b03030,stroke-width:1.5px,color:#fff
    class LF,LB,LC good
    class G,WF,MF,XF broken
```

So Abstract Factory is very good when the change is a new family, and when the change is a new product, remember that it breaks Open-Closed. That is the trade-off this pattern asks you to accept.

## Does a factory with two jobs break single responsibility?

A good question to ask of this design, and one that comes up in interviews: `WindowsFactory` is responsible for creating buttons and also for creating checkboxes. Does it break the Single Responsibility Principle?

Yes, it does. That is the second trade-off of the Factory patterns: if the Single Responsibility Principle were never broken, there would be no way to keep a family of products together, and Abstract Factory could not exist at all. So the principle is broken here, deliberately, for a reason that can be stated.

> [!important] Design principles are not laws.
> They are good coding practices, and they will not always be followed perfectly. Sometimes one has to be given up as a trade-off, and when that happens the reason should be given, the way it was here.

How the design stands against the SOLID principles, then:

| Principle | Abstract Factory |
|---|---|
| Single Responsibility | `Application` uses UI components and the factories create them, so those two jobs are separate; but one factory creates several product types, which is the accepted break |
| Open-Closed | holds for a new family through a new factory; breaks for a new product type, which changes the factory interface |
| Liskov Substitution | any correctly written `GUIFactory` can stand in for another without the client noticing |
| Dependency Inversion | `Application` depends on the `GUIFactory`, `Button` and `Checkbox` abstractions; the concrete factory is supplied from outside at startup |

## The definition

> Abstract Factory is a creational design pattern that provides an interface for creating families of related or dependent objects without requiring the client to specify their concrete classes.

In the example, the client depends on `GUIFactory`, the factory provides several product types, `Button` and `Checkbox`, and each concrete factory creates matching products from one platform family. Two relationships hold it together: the concrete factories implement the same factory interface, and the concrete products implement their own product interfaces.

> [!tip] Abstract Factory guarantees and does not guarantee
> It guarantees that every product a client gets comes from one family, so a Mac button is never paired with a Windows checkbox, and that a new family is added without editing existing code. It does not guarantee the same for a new product type, which changes the factory interface and every factory, and it gives each factory more than one responsibility.

## Three factories compared

| | Simple Factory | Factory Method | Abstract Factory |
|---|---|---|---|
| main goal | centralise object creation | let subclasses decide which product to create | create consistent families of related products |
| mechanism | one class with a selection method | inheritance and an overridable creation method | a factory interface with several creation methods |
| example | `ButtonFactory.createButton(os)` | `WindowsDialog.createButton()` | `WindowsFactory.createButton()` and `createCheckbox()` |
| adding a product variant | usually edits the central factory | adds a concrete creator and a product | adds a concrete factory and its product family |
| main limitation | the central factory keeps growing | extra creator subclasses, and reliance on inheritance | a new product type changes every factory |

Simple Factory solves most of these problems, 80 to 90% of them. Abstract Factory is the special one: it earns its place when there are several families of products, and one factory has to make several things, a button and a checkbox, instead of only buttons. Factory Method sits between them: one product, but a parent workflow that subclasses extend. In short:

- **Simple Factory** when the same selection is repeated across clients and one central place to create objects is enough
- **Factory Method** when a reusable parent workflow needs a creation step that subclasses specialise, especially in a framework others extend
- **Abstract Factory** when a client must create several related objects that have to come from the same platform or configuration

None of them is automatically better, and a plain constructor call is often the simplest, most maintainable choice when there is no real creation problem to solve. Factories will be used constantly from here on, whenever objects have to be created, and the whole Factory pattern comes down to one line:

> Keep the logic that creates objects and the business logic apart.

## The complete code

The product interfaces, one per product type:

```java
// src/ui/abstractfactory/product/Button.java
package ui.abstractfactory.product;

public interface Button {

    void render();
}
```

```java
// src/ui/abstractfactory/product/Checkbox.java
package ui.abstractfactory.product;

public interface Checkbox {

    void render();
}
```

The Windows family:

```java
// src/ui/abstractfactory/product/WindowsButton.java
package ui.abstractfactory.product;

public class WindowsButton implements Button {

    @Override
    public void render() {
        System.out.println("Rendering Windows Button");
    }
}
```

```java
// src/ui/abstractfactory/product/WindowsCheckbox.java
package ui.abstractfactory.product;

public class WindowsCheckbox implements Checkbox {

    @Override
    public void render() {
        System.out.println("Rendering Windows Checkbox");
    }
}
```

The Mac family:

```java
// src/ui/abstractfactory/product/MacButton.java
package ui.abstractfactory.product;

public class MacButton implements Button {

    @Override
    public void render() {
        System.out.println("Rendering Mac Button");
    }
}
```

```java
// src/ui/abstractfactory/product/MacCheckbox.java
package ui.abstractfactory.product;

public class MacCheckbox implements Checkbox {

    @Override
    public void render() {
        System.out.println("Rendering Mac Checkbox");
    }
}
```

The Linux family, added without touching the other two:

```java
// src/ui/abstractfactory/product/LinuxButton.java
package ui.abstractfactory.product;

public class LinuxButton implements Button {

    @Override
    public void render() {
        System.out.println("Rendering Linux Button");
    }
}
```

```java
// src/ui/abstractfactory/product/LinuxCheckbox.java
package ui.abstractfactory.product;

public class LinuxCheckbox implements Checkbox {

    @Override
    public void render() {
        System.out.println("Rendering Linux Checkbox");
    }
}
```

The factory interface, its three implementations, the client and the driver code are shown in full in the sections above: `GUIFactory`, `WindowsFactory`, `MacFactory`, `LinuxFactory`, `Application` and `Main`.
