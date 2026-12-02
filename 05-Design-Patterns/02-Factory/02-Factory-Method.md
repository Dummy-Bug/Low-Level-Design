The previous note moved button creation out of the screens into a Simple Factory, `ButtonFactory`, which solved the repeated code and the screens' double responsibility but left the factory itself as a growing chain of `if`-`else` that must be edited for every new button. This note looks at what that costs, and at the first of the two real patterns under the Factory umbrella, **Factory Method**.

## Where the Simple Factory runs out

Is the Simple Factory not enough? For many applications it is. But picture `ButtonFactory` as the application grows.

| Problem | What happens to `ButtonFactory` |
|---|---|
| **Open-Closed keeps breaking** | it is unrealistic, but suppose 20 or 30 operating systems arrive: each one is another `else if` written into the same method, so the class is edited again and again |
| **it knows every creation detail** | if creating each button is complicated, the factory must know how to build a Windows button, a Mac button, a Linux button, and which arguments each needs; that is extra knowledge piled into one class, which goes against Dependency Inversion (high-level code should depend on abstractions, not on low-level details), and the factory grows harder to test and more likely to hide bugs |
| **outsiders cannot extend it** | a third party using the code as a library cannot add a platform at all, as shown below |

The third problem is the sharpest. Suppose the button code is shipped as a library, as Java code usually is when it is shared: a third party gets the compiled classes, which are read-only to them. Their client calls `ButtonFactory.createButton` with an operating system the factory does not support yet, Android, because they want to add Android themselves. They can write the button: a class `AndroidButton` that implements `Button` and supplies its own `render` is entirely their own code. What they cannot do is open `ButtonFactory` and add a branch for it.

```java
// src/thirdparty/AndroidButton.java
package thirdparty;

import ui.simplefactory.product.Button;

public class AndroidButton implements Button {

    @Override
    public void render() {
        System.out.println("Rendering Android Button");
    }
}
```

```java
// src/thirdparty/Main.java
package thirdparty;

import ui.simplefactory.ButtonFactory;
import ui.simplefactory.product.Button;

public class Main {

    public static void main(String[] args) {

        // The third party's own class works on its own
        Button own = new AndroidButton();
        own.render();

        // but the library's factory has never heard of it
        try {
            Button fromFactory = ButtonFactory.createButton("Android");
            fromFactory.render();
        } catch (IllegalArgumentException e) {
            System.out.println("ButtonFactory refused: " + e.getMessage());
        }
    }
}
```

```text
Rendering Android Button
ButtonFactory refused: Unsupported OS: Android
```

The third party's button works on its own, but the factory every screen goes through has never heard of it, and nothing outside the library can teach it.

```mermaid
flowchart LR
    subgraph LIB["the library: compiled, read-only"]
        BF["ButtonFactory<br/>Windows, Mac, Linux"]
        BI["Button interface"]
    end
    subgraph TP["the third party's own code"]
        AB["AndroidButton<br/>implements Button"]
        C["their client"]
    end
    AB -->|implements| BI
    C -->|"createButton(Android)"| BF
    BF -->|"IllegalArgumentException"| C
    classDef mech   fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good   fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef broken fill:#7a1f1f,stroke:#b03030,stroke-width:1.5px,color:#fff
    classDef actor  fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    class BF broken
    class BI mech
    class AB good
    class C actor
```

## A dialog box

The application, a UI framework, has more than buttons. Introduce one more element: a **dialog box**, the small window that pops up over a screen. A dialog is an object, so it gets a class, `Dialog`, with a method that renders it. Rendering a dialog follows the same steps every time: some starting code that initialises the dialog, then the button it contains is created and rendered, then the dialog is displayed to the user.

```java
// src/ui/hardcoded/Dialog.java
package ui.hardcoded;

import ui.factorymethod.product.Button;
import ui.factorymethod.product.WindowsButton;

public class Dialog {

    public void render() {

        System.out.println("Initializing Dialog");

        Button button = new WindowsButton();
        button.render();

        System.out.println("Displaying Dialog");
    }
}
```

```java
// src/ui/hardcoded/Main.java
package ui.hardcoded;

public class Main {

    public static void main(String[] args) {
        new Dialog().render();
    }
}
```

```text
Initializing Dialog
Rendering Windows Button
Displaying Dialog
```

This works perfectly on Windows. To support Mac, someone has to come in here and change `WindowsButton` to `MacButton`, because the choice is hard-coded. The first fix that comes to mind is the one from the previous note: give `render` a `String os` and replace `new WindowsButton()` with `ButtonFactory.createButton(os)`. That does solve the dialog's problem, but it hands everything back to `ButtonFactory`, with all three problems above: the factory has to know how every operating system's button is created.

## Separate what changes

Apply the rule Strategy started with: take out what changes and keep in place only what does not. Look at what varies in `render`:

| Part of `render` | Does it change? |
|---|---|
| the dialog's initialising code | no |
| displaying the dialog | no |
| which button is created | yes: a Windows button, a Mac button, an Android button, a Linux button |

```mermaid
flowchart LR
    I["initialise the dialog<br/>same everywhere"] --> C["create the button<br/>differs by platform"]
    C --> R["render the button"]
    R --> D["display the dialog<br/>same everywhere"]
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    class I,R,D mech
    class C step
```

Only the creation of the button changes. So step one is to lift it out of `render` into a method of its own in the same class, `createButton`, which returns a `Button`, and have `render` call it.

That alone solves nothing. The problem has only been moved from one method to another: `createButton` would still say `return new WindowsButton()`, hard-coded to Windows, or else take an operating system and call the factory inside, and the factory would be back.

The interesting step is the next one: make `createButton` **abstract**. Declare it in `Dialog` without a body, and let each operating system supply the body in a subclass. A class with an abstract method must itself be abstract, so `Dialog` becomes an abstract class:

```java
// src/ui/factorymethod/dialog/Dialog.java
package ui.factorymethod.dialog;

import ui.factorymethod.product.Button;

public abstract class Dialog {

    public void render() {

        System.out.println("Initializing Dialog");

        Button button = createButton();
        button.render();

        System.out.println("Displaying Dialog");
    }

    public abstract Button createButton();
}
```

`render` is fully defined here and stays the same for every platform. `createButton` is only declared. Each operating system gets a subclass of `Dialog` that `extends` it, inherits `render` as it is, and overrides `createButton` to return its own button:

```java
// src/ui/factorymethod/dialog/WindowsDialog.java
package ui.factorymethod.dialog;

import ui.factorymethod.product.Button;
import ui.factorymethod.product.WindowsButton;

public class WindowsDialog extends Dialog {

    @Override
    public Button createButton() {
        return new WindowsButton();
    }
}
```

```java
// src/ui/factorymethod/dialog/MacDialog.java
package ui.factorymethod.dialog;

import ui.factorymethod.product.Button;
import ui.factorymethod.product.MacButton;

public class MacDialog extends Dialog {

    @Override
    public Button createButton() {
        return new MacButton();
    }
}
```

Whoever needs a dialog box on some operating system extends `Dialog` for that operating system: `WindowsDialog` for Windows, `MacDialog` for Mac, a `LinuxDialog` for Linux, and overrides `createButton` with however a button is created there. That is the whole idea, and the name says it: **Factory Method**, a method that becomes a factory. In `Dialog` it is only declared; each subclass defines it its own way.

The button side, the products, is unchanged: the same `Button` interface and its implementations, now with Android among them.

```java
// src/ui/factorymethod/product/Button.java
package ui.factorymethod.product;

public interface Button {

    void render();
}
```

```java
// src/ui/factorymethod/product/WindowsButton.java
package ui.factorymethod.product;

public class WindowsButton implements Button {

    @Override
    public void render() {
        System.out.println("Rendering Windows Button");
    }
}
```

```java
// src/ui/factorymethod/product/MacButton.java
package ui.factorymethod.product;

public class MacButton implements Button {

    @Override
    public void render() {
        System.out.println("Rendering Mac Button");
    }
}
```

```mermaid
classDiagram
    direction LR
    class Dialog:::mech {
        <<abstract>>
        +render() void
        +createButton()* Button
    }
    class WindowsDialog:::step {
        +createButton() Button
    }
    class MacDialog:::step {
        +createButton() Button
    }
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
    Dialog <|-- WindowsDialog : extends
    Dialog <|-- MacDialog : extends
    Button <|.. WindowsButton : implements
    Button <|.. MacButton : implements
    WindowsDialog ..> WindowsButton : creates
    MacDialog ..> MacButton : creates
    Dialog ..> Button : uses
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
```

There are two hierarchies side by side: the **creators** on the left, the dialogs, and the **products** on the right, the buttons. Each concrete creator creates its matching product. (`createButton()` in `Dialog` is drawn in italics, the class-diagram mark for an abstract method.)

| Role | In the example |
|---|---|
| **product** | `Button` |
| **concrete products** | `WindowsButton`, `MacButton`, `AndroidButton` |
| **creator**: declares the factory method, holds the shared workflow | `Dialog` |
| **concrete creators**: implement the factory method | `WindowsDialog`, `MacDialog`, `AndroidDialog` |

## Adding Android without touching anything

Now the test that broke the Simple Factory: add Android. Before, it meant going into `ButtonFactory` and writing `else if (os.equalsIgnoreCase("Android"))`, an Open-Closed break. Here, it means two new classes: an `AndroidButton` that implements `Button`, and an `AndroidDialog` that extends `Dialog` and overrides `createButton`.

```java
// src/ui/factorymethod/product/AndroidButton.java
package ui.factorymethod.product;

public class AndroidButton implements Button {

    @Override
    public void render() {
        System.out.println("Rendering Android Button");
    }
}
```

```java
// src/ui/factorymethod/dialog/AndroidDialog.java
package ui.factorymethod.dialog;

import ui.factorymethod.product.AndroidButton;
import ui.factorymethod.product.Button;

public class AndroidDialog extends Dialog {

    @Override
    public Button createButton() {
        return new AndroidButton();
    }
}
```

A new class in each hierarchy, and not one existing class changed: adding an Android button means adding an Android dialog. The Open-Closed Principle is not broken. A third party with the compiled library can do exactly this, since extending a class and implementing an interface need no access to their source.

The driver code picks a dialog, and that choice decides the button. No operating system string is passed anywhere: if the dialog is a `WindowsDialog`, calling `render` runs `WindowsDialog`'s `createButton`, and a Windows button is what gets created.

```java
// src/ui/factorymethod/Main.java
package ui.factorymethod;

import ui.factorymethod.dialog.AndroidDialog;
import ui.factorymethod.dialog.Dialog;
import ui.factorymethod.dialog.MacDialog;
import ui.factorymethod.dialog.WindowsDialog;

public class Main {

    public static void main(String[] args) {

        Dialog dialog = new WindowsDialog();
        dialog.render();

        System.out.println("------------------");

        dialog = new MacDialog();
        dialog.render();

        System.out.println("------------------");

        // New platform added without modifying the
        // existing creators.
        dialog = new AndroidDialog();
        dialog.render();
    }
}
```

```text
Initializing Dialog
Rendering Windows Button
Displaying Dialog
------------------
Initializing Dialog
Rendering Mac Button
Displaying Dialog
------------------
Initializing Dialog
Rendering Android Button
Displaying Dialog
```

```mermaid
---
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    autonumber
    participant M as Main
    box rgba(47,110,166,0.45) The creator
        participant D as AndroidDialog
    end
    box rgba(176,138,46,0.45) The product
        participant B as AndroidButton
    end
    M->>D: render()
    D->>D: print Initializing Dialog
    D->>D: createButton(), the subclass's version
    D->>B: new AndroidButton()
    D->>B: render()
    B-->>D: prints Rendering Android Button
    D->>D: print Displaying Dialog
```

The Simple Factory class has gone altogether. Inheritance did the work: the dialog has a subclass per operating system, and each subclass creates its own button. There is no `if`-`else` statement inside any dialog.

## Who picks the dialog, and what about the screens

Something still has to decide which dialog to create. That decision moves to one place: when the application starts, it reads which operating system it is on, once, and creates the matching dialog, a `WindowsDialog` on Windows, a `MacDialog` on Mac. Here `Main` plays that part by creating each dialog directly. From then on, everything else works through the `Dialog` type and never asks about the operating system again.

And the screens from the previous note, `LoginScreen`, `SettingsScreen` and the rest? Factory Method could handle them the same way: an abstract `LoginScreen` with an abstract `createButton`, then a `WindowsLoginScreen`, a `MacLoginScreen` and so on. But count the classes. Every screen that needs a button would get one subclass per operating system: three screens on four operating systems is twelve creator classes, which is the same kind of class explosion the Strategy notes warned against. That is the cost the box below names. Factory Method fits best where there are a few reusable workflows, such as the dialog, with one creation step in each; when many objects all have to come from the same platform, the third Factory pattern, in the next note, groups them differently.

## The tight coupling that stays

Is the coupling gone? No. `WindowsDialog` still writes `new WindowsButton()`, so it is tied to that concrete class. That is unavoidable: at the end of the day some object has to be created, so the `new` keyword has to be used somewhere, and wherever it is used there is tight coupling to one concrete class. That part can be ignored. What matters is that this design is a clear improvement on the Simple Factory, because the chain of conditions has been eradicated altogether.

> [!tip] Factory Method guarantees and does not guarantee
> It guarantees that the shared workflow in `Dialog` depends only on the `Button` abstraction, that common behaviour stays in one parent class, and that a new platform is added as new classes without modifying the creator's existing code. It does not guarantee freedom from extra classes: every new product variant usually needs a new creator subclass too. The design rests on inheritance, which is not always the best fit, and the application still has to pick the right concrete creator somewhere, usually when it starts up.

Factory Method uses subclassing deliberately. If creating the button should not depend on which `Dialog` subclass is in use, a different arrangement is to inject a separate factory object through composition, the way Strategy handed a player its attack. That is a reasonable alternative, but it is not the subclass-based Factory Method shown here.

## The definition

> Factory Method is a creational design pattern that defines a method for creating an object while allowing subclasses to decide which concrete class to instantiate.

In the dialog: `Dialog` defines `createButton`, the method for creating a button, and `WindowsDialog`, `MacDialog` and `AndroidDialog` each decide which concrete button class gets instantiated. Reach for it when a reusable parent workflow needs one creation step that subclasses can specialise, especially in a framework that other people extend.
