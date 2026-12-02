The Liskov notes kept doing one thing: whenever a parent promised something a child could not do, the parent was cut down to what every child can really do. Where some children shared an extra capability, it moved into a second interface; where they shared nothing more, as with the square and the rectangle, they became separate classes under one small interface. The fourth principle, the **Interface Segregation Principle** or ISP, looks at that same split from the interface's side. It asks how much a single interface should demand of the classes that implement it, and of the code that uses it.

## One interface for every office machine

Picture an application that controls the physical devices in an office: a printer, a scanner and a fax machine. The company owns these three kinds of device, and the application should be able to drive any of them.

The first design that comes to mind is a single interface. As in the earlier notes, an interface is a contract: a list of methods that any class implementing it must provide. Call it `OfficeMachine`, and let it say what the application expects from any machine in the office. It expects three things. A machine prints a document, so there is a `print` method taking the document as a `String`. It scans, so there is `scan`. And it faxes a document, so there is `fax`, also taking the document:

```java
// src/isp/badDesign/OfficeMachine.java
package isp.badDesign;

public interface OfficeMachine {

    void print(String document);

    void scan();

    void fax(String document);
}
```

Every machine the company brings in will implement this interface and override all three methods with its own behaviour. The first machine is a **multi-function printer**, the kind of office device that can print, scan and fax:

```java
// src/isp/badDesign/MultiFunctionPrinter.java
package isp.badDesign;

public class MultiFunctionPrinter implements OfficeMachine {

    @Override
    public void print(String document) {
        System.out.println("Printing: " + document);
    }

    @Override
    public void scan() {
        System.out.println("Scanning document");
    }

    @Override
    public void fax(String document) {
        System.out.println("Faxing: " + document);
    }
}
```

So far the design works. The multi-function printer fulfils the contract of `OfficeMachine` completely: every method it promises, it can actually do.

## A printer that can only print

The trouble starts when the company buys a second machine, a **basic printer**. Its defining feature, or its limitation, is that it can only print. It cannot scan a document and it cannot fax one.

Because `OfficeMachine` already exists, the natural move is to make the basic printer implement it as well. That is the whole point of the interface: with `OfficeMachine` as the parent of both machines, any code that needs a machine can be handed either one, and it can tell that machine to print, scan or fax. Building an interface and a hierarchy under it is done precisely so that one type can stand for every implementation.

But a class that implements an interface must provide every method in it. The basic printer can provide a real `print`. For `scan` and `fax` it has nothing to do, so it does the only thing left and throws `UnsupportedOperationException`, Java's built-in exception for an operation an object does not support:

```java
// src/isp/badDesign/BasicPrinter.java
package isp.badDesign;

public class BasicPrinter implements OfficeMachine {

    @Override
    public void print(String document) {
        System.out.println("Printing: " + document);
    }

    @Override
    public void scan() {
        throw new UnsupportedOperationException("Scanning not supported");
    }

    @Override
    public void fax(String document) {
        throw new UnsupportedOperationException("Fax not supported");
    }
}
```

This should look familiar. It is the move the fixed deposit account made against `Account` in the Liskov notes: a child forced to refuse a method its parent promised. How the two principles relate is the subject of the last note in this folder; for now, stay with the office machines.

The basic printer is not the end of it. Tomorrow the company might add a **basic scanner** that only scans, and it would implement `OfficeMachine` too, with a real `scan` and exceptions for `print` and `fax`. A **basic fax machine** would have a real `fax` and exceptions for the other two.

### The client

The code that uses a machine is its client, in the sense the Liskov note gave the word: any code that uses this code, whether another class, a user or a third party. Here the client is whoever wants to use an office machine, and in code it is usually a class. Here it is a class whose job is to print documents, `DocumentPrintService`. It **has a** machine: it keeps a reference to an `OfficeMachine` in a field, received through its constructor, and when asked to print a document it calls `print` on that machine.

```java
// src/isp/badDesign/DocumentPrintService.java
package isp.badDesign;

public class DocumentPrintService {

    private final OfficeMachine machine;

    public DocumentPrintService(OfficeMachine machine) {
        this.machine = machine;
    }

    public void printDocument(String document) {
        machine.print(document);
    }
}
```

Right now this client only prints. It never scans or faxes, though it could start to later, since an `OfficeMachine` offers both. Whoever creates a `DocumentPrintService` chooses which machine goes in, and that choice can be made at run time, depending on what the client needs to do. The client itself does not care: it holds an `OfficeMachine` and calls methods on it.

A `Main` hands the client each machine in turn, and then does what any holder of an `OfficeMachine` is allowed to do, and asks the basic printer to scan:

```java
// src/isp/badDesign/Main.java
package isp.badDesign;

public class Main {
    public static void main(String[] args) {
        OfficeMachine machine = new MultiFunctionPrinter();
        new DocumentPrintService(machine).printDocument("INVOICE-101");

        machine = new BasicPrinter();
        new DocumentPrintService(machine).printDocument("INVOICE-101");

        machine.scan();   // OfficeMachine promises scan; this machine cannot scan
    }
}
```

```text
Printing: INVOICE-101
Printing: INVOICE-101
Exception in thread "main" java.lang.UnsupportedOperationException: Scanning not supported
	at isp.badDesign.BasicPrinter.scan(BasicPrinter.java:13)
	at isp.badDesign.Main.main(Main.java:12)
```

Printing works on both machines, because both can print. The call to `scan` compiles, because `OfficeMachine` promises `scan`, and then fails at run time, because this particular machine cannot do it.

```mermaid
---
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    autonumber
    box rgba(75,85,99,0.45) Code holding an OfficeMachine
        participant M as Main
    end
    box rgba(176,48,48,0.45) The machine behind it
        participant B as BasicPrinter
    end
    M->>B: print("INVOICE-101")
    B-->>M: printed
    M->>B: scan()
    B--xM: UnsupportedOperationException
```

```mermaid
classDiagram
    direction BT
    class OfficeMachine:::mech {
        <<interface>>
        +print(document: String) void
        +scan() void
        +fax(document: String) void
    }
    class MultiFunctionPrinter:::good {
        +print(document: String) void
        +scan() void
        +fax(document: String) void
    }
    class BasicPrinter:::broken {
        +print(document: String) void
        +scan() void
        +fax(document: String) void
    }
    class DocumentPrintService:::actor {
        -machine: OfficeMachine
        +printDocument(document: String) void
    }
    MultiFunctionPrinter ..|> OfficeMachine : implements
    BasicPrinter ..|> OfficeMachine : implements, scan and fax throw
    DocumentPrintService --> OfficeMachine : has a
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef broken fill:#7a1f1f,stroke:#b03030,stroke-width:1.5px,color:#fff
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
```

## A fat interface

Step back and look at the classes that would exist after a year: the multi-function printer, the basic printer, the basic scanner, the basic fax machine. Most of the company's machines cannot do all three jobs; three of these four do exactly one. So across these concrete classes (as in the coupling note, classes that can be instantiated with `new`, unlike interfaces), half of all the methods, six of the twelve, do nothing but throw an exception: two out of three in each basic machine.

The root of the problem is not any one machine. It is the interface.

> [!info] Fat interface
> An interface carrying many methods that not every implementing class can perform, so that those classes are forced to provide methods they have no use for.

`OfficeMachine` is a fat interface. Every class that implements it must give a definition for all three methods, whether it wants to or not; Java leaves it no other option. That is the first problem: classes forced to override methods only to refuse them.

There is a cost on the client's side as well. `DocumentPrintService` needs only `print`, yet the type it depends on also contains `scan` and `fax`, so anything handed to it must provide all three. That shows the moment someone wants to check `DocumentPrintService` without a real printer attached. The usual way is a **stand-in**: a small class written only for the check, which records what it was asked to do instead of doing it. This stand-in only needs to remember which documents were sent to print, yet `OfficeMachine` makes it implement `scan` and `fax` too, so it throws from both:

```java
// src/isp/badDesign/RecordingMachine.java
package isp.badDesign;

import java.util.ArrayList;
import java.util.List;

// A stand-in for checking DocumentPrintService without a real printer
public class RecordingMachine implements OfficeMachine {

    private final List<String> printed = new ArrayList<>();

    @Override
    public void print(String document) {
        printed.add(document);
    }

    @Override
    public void scan() {
        throw new UnsupportedOperationException("Not needed for this check");
    }

    @Override
    public void fax(String document) {
        throw new UnsupportedOperationException("Not needed for this check");
    }

    public List<String> getPrinted() {
        return printed;
    }
}
```

```java
// src/isp/badDesign/PrintServiceCheck.java
package isp.badDesign;

public class PrintServiceCheck {
    public static void main(String[] args) {
        RecordingMachine machine = new RecordingMachine();
        new DocumentPrintService(machine).printDocument("INVOICE-101");

        boolean passed = machine.getPrinted().size() == 1
                && machine.getPrinted().get(0).equals("INVOICE-101");
        System.out.println(passed ? "PASS: INVOICE-101 sent to the machine once" : "FAIL");
    }
}
```

```text
PASS: INVOICE-101 sent to the machine once
```

The check passes, but two of the stand-in's three methods exist only because the interface demanded them. The next section shows that cost growing when the contract changes.

## Adding one method breaks every class

The second problem is the more serious one. Suppose the company decides every machine should be able to staple a document, and adds one method to the contract:

```java
// src/isp/staple/OfficeMachine.java
package isp.staple;

public interface OfficeMachine {

    void print(String document);

    void scan();

    void fax(String document);

    void stapleDocument();   // the new method
}
```

The moment `stapleDocument` is in the interface, every class that implements `OfficeMachine` must override it, whether or not it can staple. Compiling the existing classes, unchanged, against the new interface:

```text
isp/staple/BasicPrinter.java:4: error: BasicPrinter is not abstract and does not override abstract method stapleDocument() in OfficeMachine
public class BasicPrinter implements OfficeMachine {
       ^
isp/staple/MultiFunctionPrinter.java:4: error: MultiFunctionPrinter is not abstract and does not override abstract method stapleDocument() in OfficeMachine
public class MultiFunctionPrinter implements OfficeMachine {
       ^
isp/staple/RecordingMachine.java:8: error: RecordingMachine is not abstract and does not override abstract method stapleDocument() in OfficeMachine
public class RecordingMachine implements OfficeMachine {
       ^
3 errors
```

Neither machine can staple, the multi-function printer included, so each would need a new override that throws. The stand-in breaks too, although it was written only to check `DocumentPrintService`, and `DocumentPrintService` never staples anything: the client's narrow needs did not protect it from a change to a method it never calls. With three classes that is an annoyance. With fifty classes implementing `OfficeMachine`, one new method means fifty edits, and until every one is made the application does not compile at all.

```mermaid
flowchart TB
    NEW["one new method:<br/>stapleDocument()"] --> OM["OfficeMachine"]
    OM -->|"must now override it"| MFP["MultiFunctionPrinter<br/>does not compile"]
    OM -->|"must now override it"| BP["BasicPrinter<br/>does not compile"]
    OM -->|"must now override it"| RM["RecordingMachine, the stand-in<br/>does not compile"]
    OM -->|"must now override it"| MORE["every other machine,<br/>fifty classes: fifty edits"]
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef broken fill:#7a1f1f,stroke:#b03030,stroke-width:1.5px,color:#fff
    class NEW step
    class OM mech
    class MFP,BP,RM,MORE broken
```

### Why Java has default methods

This problem is serious enough that Java itself ran into it. Java's own library is full of interfaces that millions of programs implement, and when the language's designers wanted to add new methods to some of those interfaces, every implementing class in the world would have stopped compiling. Their answer, added in Java SE 8, was the **default method**: a method in an interface that comes with a body, written with the `default` keyword, which implementing classes inherit unless they override it. Oracle's documentation states the purpose directly:

> Default methods enable you to add new functionality to the interfaces of your libraries and ensure binary compatibility with code written for older versions of those interfaces.

That sentence is about **binary compatibility**: classes that were compiled before the method existed, and are not recompiled, keep working. The failure above is a different kind, **source compatibility**: whether existing source code still compiles. Both were tried with a printer class compiled before `stapleDocument` existed. Its source no longer compiled against the version with an abstract `stapleDocument`. Its already-compiled class still loaded, but calling `stapleDocument` on it failed with `java.lang.AbstractMethodError`. Against the version with a default method, the same old compiled class ran the default body. A default method keeps both kinds of compatibility; an abstract one breaks source code at once and leaves old compiled classes to fail at the first call.

Java's own interfaces show it. Listing the methods of two core interfaces with `javap`, the JDK's class-file inspector, shows methods marked `default`, among them `forEach` on `Iterable` (the type of anything a for-each loop can walk through) and `stream` on `Collection`:

```bash
javap java.lang.Iterable | grep default
javap java.util.Collection | grep default
```

```text
  public default void forEach(java.util.function.Consumer<? super T>);
  public default java.util.Spliterator<T> spliterator();
  public default <T> T[] toArray(java.util.function.IntFunction<T[]>);
  public default boolean removeIf(java.util.function.Predicate<? super E>);
  public default java.util.Spliterator<E> spliterator();
  public default java.util.stream.Stream<E> stream();
  public default java.util.stream.Stream<E> parallelStream();
```

Applied to the office machines, a default `stapleDocument` makes the code compile again without touching a single machine:

```java
// src/isp/stapleDefault/OfficeMachine.java
package isp.stapleDefault;

public interface OfficeMachine {

    void print(String document);

    void scan();

    void fax(String document);

    default void stapleDocument() {
        throw new UnsupportedOperationException("Stapling not supported");
    }
}
```

```java
// src/isp/stapleDefault/Main.java
package isp.stapleDefault;

public class Main {
    public static void main(String[] args) {
        OfficeMachine machine = new MultiFunctionPrinter();
        machine.print("INVOICE-101");
        machine.stapleDocument();   // compiles, because OfficeMachine now promises stapling
    }
}
```

```text
Printing: INVOICE-101
Exception in thread "main" java.lang.UnsupportedOperationException: Stapling not supported
	at isp.stapleDefault.OfficeMachine.stapleDocument(OfficeMachine.java:13)
	at isp.stapleDefault.Main.main(Main.java:8)
```

> [!question] Did the default method fix the design?
> No. It removed the fifty edits, but every machine now claims to staple and none can, so the exception has moved from fifty overrides into one default body. A default method eases the cost of changing an interface; it does not make a fat interface well designed.

## The principle

The cure for both problems is to stop asking one interface to describe every machine.

> Many client-specific interfaces are better than one large, fat interface.

A **client-specific interface** is one shaped around what a particular kind of client actually uses. Instead of one big interface, build several small ones, and let each concrete class implement only the interfaces whose methods it can really perform. Each client, in turn, depends only on the interface it actually needs, rather than on one interface that covers everything.

The same principle is often stated from the client's side:

> Clients should not be forced to depend on methods they do not use.

> [!tip] Small does not mean one method each.
> Segregating interfaces does not mean every interface ends up with exactly one method. It means each interface groups the operations that belong together for the clients and classes that use it. The shapes example at the end of this note ends with an interface that carries two methods, and that is correct.

## Splitting OfficeMachine

There are three separate tasks here: printing, scanning and faxing. So there should be three interfaces, each handling exactly one of them:

| Task | Interface | Its one method |
|---|---|---|
| printing | `Printable` | `print(String document)` |
| scanning | `Scannable` | `scan()` |
| faxing | `Faxable` | `fax(String document)` |

```java
// src/isp/goodDesign/Printable.java
package isp.goodDesign;

public interface Printable {

    void print(String document);
}
```

```java
// src/isp/goodDesign/Scannable.java
package isp.goodDesign;

public interface Scannable {
    void scan();
}
```

```java
// src/isp/goodDesign/Faxable.java
package isp.goodDesign;

public interface Faxable {
    void fax(String document);
}
```

Now each concrete class picks the interfaces that match what it can do. The basic printer can only print, so it implements only `Printable`, and it has one method:

```java
// src/isp/goodDesign/BasicPrinter.java
package isp.goodDesign;

public class BasicPrinter implements Printable {

    @Override
    public void print(String document) {

        System.out.println("Printing: " + document);
    }
}
```

A machine that only scans implements only `Scannable`. Here it is called `DocumentScanner`, the basic scanner from before:

```java
// src/isp/goodDesign/DocumentScanner.java
package isp.goodDesign;

public class DocumentScanner implements Scannable {

    @Override
    public void scan() {
        System.out.println("Scanning document");
    }
}
```

A basic fax machine would likewise implement only `Faxable`, with only `fax`.

And the multi-function printer, which can do all three? A Java class can implement several interfaces at once, listed after `implements` and separated by commas, so it implements all three:

```java
// src/isp/goodDesign/MultiFunctionPrinter.java
package isp.goodDesign;

public class MultiFunctionPrinter
        implements Printable, Scannable, Faxable {

    @Override
    public void print(String document) {
        System.out.println("Printing: " + document);
    }

    @Override
    public void scan() {
        System.out.println("Scanning document");
    }

    @Override
    public void fax(String document) {
        System.out.println("Faxing: " + document);
    }
}
```

> [!note] Many interfaces, but only one parent class.
> Implementing several interfaces is allowed; extending several classes is not. A class that tries `extends BasicPrinter, DocumentScanner` does not compile:
> ```text
> isp/goodDesign/Copier.java:4: error: '{' expected
> public class Copier extends BasicPrinter, DocumentScanner {
>                                         ^
> 1 error
> ```

### Clients depend on only what they use

The printing client now asks for exactly what it uses. It only prints, so it takes a `Printable`:

```java
// src/isp/goodDesign/DocumentPrintService.java
package isp.goodDesign;

public class DocumentPrintService {

    private final Printable printer;

    public DocumentPrintService(Printable printer) {
        this.printer = printer;
    }

    public void printDocument(String document) {
        printer.print(document);
    }
}
```

The stand-in for checking it shrinks to the one method the service actually uses:

```java
// src/isp/goodDesign/RecordingPrinter.java
package isp.goodDesign;

import java.util.ArrayList;
import java.util.List;

// A stand-in for checking DocumentPrintService without a real printer
public class RecordingPrinter implements Printable {

    private final List<String> printed = new ArrayList<>();

    @Override
    public void print(String document) {
        printed.add(document);
    }

    public List<String> getPrinted() {
        return printed;
    }
}
```

The same check as before, with a `RecordingPrinter` in place of the `RecordingMachine`, passes:

```text
PASS: INVOICE-101 sent to the printer once
```

A client that only scans would take a `Scannable`. A client that needs two capabilities depends on two interfaces; nothing says a client must have exactly one has-a relationship. Here is one that scans a document and then faxes it, so it has a `Scannable` and a `Faxable`:

```java
// src/isp/goodDesign/ScanAndFaxService.java
package isp.goodDesign;

public class ScanAndFaxService {

    private final Scannable scanner;
    private final Faxable faxMachine;

    public ScanAndFaxService(Scannable scanner, Faxable faxMachine) {
        this.scanner = scanner;
        this.faxMachine = faxMachine;
    }

    public void scanAndFax(String document) {
        scanner.scan();
        faxMachine.fax(document);
    }
}
```

The multi-function printer is all three types at once, so one object can be passed to both services, and even twice to the same one:

```java
// src/isp/goodDesign/Main.java
package isp.goodDesign;

public class Main {
    public static void main(String[] args) {
        Printable printer = new BasicPrinter();
        DocumentPrintService service = new DocumentPrintService(printer);
        service.printDocument("INVOICE-101");

        MultiFunctionPrinter office = new MultiFunctionPrinter();
        new DocumentPrintService(office).printDocument("INVOICE-102");
        new ScanAndFaxService(office, office).scanAndFax("INVOICE-102");   // one object, passed as two types
    }
}
```

```text
Printing: INVOICE-101
Printing: INVOICE-102
Scanning document
Faxing: INVOICE-102
```

The basic printer prints exactly as before; from the outside the result is the same. What changed is what can no longer happen. The crash in the bad design came from calling `scan` on a machine that could not scan. In the new design, handing a scanner to a service that needs a printer is caught by the compiler before the program ever runs:

```text
isp/goodDesign/WrongMachine.java:6: error: incompatible types: DocumentScanner cannot be converted to Printable
        DocumentPrintService service = new DocumentPrintService(new DocumentScanner());
                                                                ^
Note: Some messages have been simplified; recompile with -Xdiags:verbose to get full output
1 error
```

```mermaid
classDiagram
    direction BT
    class Printable:::mech {
        <<interface>>
        +print(document: String) void
    }
    class Scannable:::mech {
        <<interface>>
        +scan() void
    }
    class Faxable:::mech {
        <<interface>>
        +fax(document: String) void
    }
    class BasicPrinter:::good {
        +print(document: String) void
    }
    class DocumentScanner:::good {
        +scan() void
    }
    class MultiFunctionPrinter:::good {
        +print(document: String) void
        +scan() void
        +fax(document: String) void
    }
    class DocumentPrintService:::actor {
        -printer: Printable
        +printDocument(document: String) void
    }
    class ScanAndFaxService:::actor {
        -scanner: Scannable
        -faxMachine: Faxable
        +scanAndFax(document: String) void
    }
    BasicPrinter ..|> Printable : implements
    DocumentScanner ..|> Scannable : implements
    MultiFunctionPrinter ..|> Printable : implements
    MultiFunctionPrinter ..|> Scannable : implements
    MultiFunctionPrinter ..|> Faxable : implements
    DocumentPrintService --> Printable : has a
    ScanAndFaxService --> Scannable : has a
    ScanAndFaxService --> Faxable : has a
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
```

And stapling, if it ever arrives, becomes a fourth small interface, say `Stapleable`, implemented only by machines with a stapler. No existing class has to change, the stand-in included.

| | One `OfficeMachine` | `Printable`, `Scannable`, `Faxable` |
|---|---|---|
| Basic printer implements | three methods, two of them throwing | one method, `print` |
| Printing client depends on | print, scan and fax | only print |
| A stand-in for checking the printing client | must implement print, scan and fax | implements only print |
| Asking a printer to scan | compiles, then crashes at run time | rejected by the compiler |
| Adding stapling | every implementing class must change | one new interface; nothing existing changes |

## Shapes that have no volume

The same mistake shows up with shapes. The rectangle and square of the previous note ended up side by side under a `Shape` interface with one method, `area`, because a square should not inherit from a rectangle. Both are two-dimensional shapes.

Now a three-dimensional shape arrives: a cube. A cube has an area too, here its surface area, the six square faces added together, but it also has something a flat shape does not, a volume. And it will not be the last solid: a sphere or a cuboid would have a volume as well. So it is tempting to put `volume` into `Shape` itself, on the reasoning that every shape should report its area and its volume:

```java
// src/isp/shapes/badDesign/Shape.java
package isp.shapes.badDesign;

public interface Shape {
    double area();
    double volume();
}
```

For the cube that is easy:

```java
// src/isp/shapes/badDesign/Cube.java
package isp.shapes.badDesign;

public class Cube implements Shape {

    private final double side;

    public Cube(double side) {
        this.side = side;
    }

    @Override
    public double area() {
        return 6 * side * side;   // the surface area: six square faces
    }

    @Override
    public double volume() {
        return side * side * side;
    }
}
```

But the square and the rectangle implement `Shape` too, so they must now provide `volume`, and a flat shape has no volume. They do the familiar thing:

```java
// src/isp/shapes/badDesign/Square.java
package isp.shapes.badDesign;

public class Square implements Shape {

    private final double side;

    public Square(double side) {
        this.side = side;
    }

    @Override
    public double area() {
        return side * side;
    }

    @Override
    public double volume() {
        throw new UnsupportedOperationException("A square has no volume");
    }
}
```

```java
// src/isp/shapes/badDesign/Rectangle.java
package isp.shapes.badDesign;

public class Rectangle implements Shape {

    private final double length;
    private final double breadth;

    public Rectangle(double length, double breadth) {
        this.length = length;
        this.breadth = breadth;
    }

    @Override
    public double area() {
        return length * breadth;
    }

    @Override
    public double volume() {
        throw new UnsupportedOperationException("A rectangle has no volume");
    }
}
```

```java
// src/isp/shapes/badDesign/Main.java
package isp.shapes.badDesign;

public class Main {
    public static void main(String[] args) {
        Shape[] shapes = { new Cube(3), new Square(3), new Rectangle(5, 10) };
        for (Shape shape : shapes) {
            System.out.println(shape.getClass().getSimpleName() + " area: " + shape.area());
            System.out.println(shape.getClass().getSimpleName() + " volume: " + shape.volume());
        }
    }
}
```

```text
Cube area: 54.0
Cube volume: 27.0
Square area: 9.0
Exception in thread "main" java.lang.UnsupportedOperationException: A square has no volume
	at isp.shapes.badDesign.Square.volume(Square.java:19)
	at isp.shapes.badDesign.Main.main(Main.java:9)
```

`Shape` has become a fat interface. It says every shape has an area and a volume, and not every shape has a volume. Interface segregation says to break it into smaller interfaces, and the natural split is by dimension: what every shape has, an area, and what only solids have, a volume. The pattern from the Liskov notes fits exactly. The common part stays in `Shape`, and the extra capability moves to a second interface that extends it.

The obvious names for the two kinds, `2DShape` and `3DShape`, are not legal Java, because a Java name cannot begin with a digit. `public interface 2DShape {` is rejected with:

```text
isp/shapes/goodDesign/Probe.java:4: error: <identifier> expected
public interface 2DShape {
                ^
1 error
```

So the flat shapes keep the plain `Shape`, back to its single method, and the solids get `ThreeDimensionalShape`, which extends it and adds `volume`:

```java
// src/isp/shapes/goodDesign/Shape.java
package isp.shapes.goodDesign;

public interface Shape {
    double area();
}
```

```java
// src/isp/shapes/goodDesign/ThreeDimensionalShape.java
package isp.shapes.goodDesign;

public interface ThreeDimensionalShape extends Shape {
    double volume();
}
```

The square and the rectangle implement `Shape` alone and say nothing about volume. The cube implements `ThreeDimensionalShape`, so it must provide both `area`, inherited from `Shape`, and `volume`:

```java
// src/isp/shapes/goodDesign/Square.java
package isp.shapes.goodDesign;

public class Square implements Shape {

    private final double side;

    public Square(double side) {
        this.side = side;
    }

    @Override
    public double area() {
        return side * side;
    }
}
```

```java
// src/isp/shapes/goodDesign/Rectangle.java
package isp.shapes.goodDesign;

public class Rectangle implements Shape {

    private final double length;
    private final double breadth;

    public Rectangle(double length, double breadth) {
        this.length = length;
        this.breadth = breadth;
    }

    @Override
    public double area() {
        return length * breadth;
    }
}
```

```java
// src/isp/shapes/goodDesign/Cube.java
package isp.shapes.goodDesign;

public class Cube implements ThreeDimensionalShape {

    private final double side;

    public Cube(double side) {
        this.side = side;
    }

    @Override
    public double area() {
        return 6 * side * side;   // the surface area: six square faces
    }

    @Override
    public double volume() {
        return side * side * side;
    }
}
```

```java
// src/isp/shapes/goodDesign/Main.java
package isp.shapes.goodDesign;

public class Main {
    public static void main(String[] args) {
        Shape[] shapes = { new Square(3), new Rectangle(5, 10), new Cube(3) };
        for (Shape shape : shapes) {
            System.out.println(shape.getClass().getSimpleName() + " area: " + shape.area());
        }

        ThreeDimensionalShape cube = new Cube(3);
        System.out.println("Cube volume: " + cube.volume());
    }
}
```

```text
Square area: 9.0
Rectangle area: 50.0
Cube area: 54.0
Cube volume: 27.0
```

Neither the square nor the rectangle overrides `volume` any more, and neither throws anything. Rather than implementing a method only to throw a pointless exception from it, a class should not implement the interface that demands it in the first place. And because a cube is still a `Shape`, one array holds all three shapes and asks each for its area; only code that needs a volume asks for a `ThreeDimensionalShape`.

Another way to split it is two separate interfaces side by side, one for flat shapes with `area` and one for solids with `area` and `volume`, neither extending the other. That satisfies interface segregation as well, since no class implements a method it cannot perform. But a cube and a square would then share no common type, so code that wants the area of any shape could no longer accept both. Extending keeps the common type.

```mermaid
classDiagram
    direction BT
    class Shape:::mech {
        <<interface>>
        +area() double
    }
    class ThreeDimensionalShape:::mech {
        <<interface>>
        +volume() double
    }
    class Square:::good {
        -side: double
        +area() double
    }
    class Rectangle:::good {
        -length: double
        -breadth: double
        +area() double
    }
    class Cube:::good {
        -side: double
        +area() double
        +volume() double
    }
    ThreeDimensionalShape --|> Shape : extends
    Square ..|> Shape : implements
    Rectangle ..|> Shape : implements
    Cube ..|> ThreeDimensionalShape : implements
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
```

A solid's interface carries two methods, `area` inherited and `volume` its own, and that is the tip above in action: area and volume belong together for every solid, so they travel together.

| Interface segregation guarantees | It does not guarantee |
|---|---|
| A class implements only methods it can perform, so no method exists just to throw | That the split is right: grouping methods that do not belong together, or splitting ones that do, makes a different mess |
| A client depends only on the methods it uses, and a change to an unrelated capability, such as stapling, does not reach it | That each implementation behaves correctly: a `print` that silently prints nothing still breaks its contract |
| Passing a machine that lacks a capability is a compile error rather than a run-time crash | That nothing ever changes: adding a new capability still means a new interface, and editing the classes that gain it |
