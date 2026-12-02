The bank accounts showed the Liskov Substitution Principle on one example, broken first by an exception and then by the quieter contract violations of the previous note. The same mistake turns up in three classic examples, each a child that seems obviously a kind of its parent. In each the fix is the one the fixed deposit needed: give the parent only what every child can really do.

## Every square is a rectangle

Mathematically, a square is a special kind of rectangle: a rectangle whose length and breadth are equal. So when a program that already has a `Rectangle` needs a `Square`, inheritance looks right. Every square is a rectangle, so `Square extends Rectangle`.

The rectangle has a length and a breadth, both `double` because a side can be a fraction. It has setters for each, so that a user of the class can set them, and a method that returns the area, length times breadth:

```java
// src/lsp/shapes/badDesign/Rectangle.java
package lsp.shapes.badDesign;

public class Rectangle {

    private double length;
    private double breadth;

    public void setLength(double length) {
        this.length = length;
    }

    public void setBreadth(double breadth) {
        this.breadth = breadth;
    }

    public double area() {
        return length * breadth;
    }
}
```

A square has only one measurement, its side. It inherits both setters from `Rectangle`, so it has to do something with them, and it overrides them so that the square stays a square: whichever setter is called sets the side. Its area is side times side:

```java
// src/lsp/shapes/badDesign/Square.java
package lsp.shapes.badDesign;

public class Square extends Rectangle {

    private double side;

    @Override
    public void setLength(double length) {
        this.side = length;
    }

    @Override
    public void setBreadth(double breadth) {
        this.side = breadth;
    }

    @Override
    public double area() {
        return side * side;
    }
}
```

Each method on its own looks correct, and `Square` keeps every square property. The setters were overridden in this special way only so that the inheritance could stay. The trouble appears in a client that was written against `Rectangle`:

```java
// src/lsp/shapes/badDesign/Client.java
package lsp.shapes.badDesign;

public class Client {

    private final Rectangle rectangle;

    public Client(Rectangle rectangle) {
        this.rectangle = rectangle;
    }

    public void printArea() {
        rectangle.setLength(5);
        rectangle.setBreadth(10);
        System.out.println("Expected 50.0, got " + rectangle.area());
    }
}
```

The client holds a `Rectangle`, sets a length of 5 and a breadth of 10, and expects an area of 5 times 10, which is 50. A `Square` can be passed in where a `Rectangle` is expected, because a parent-type variable can hold a child object:

```java
// src/lsp/shapes/badDesign/Main.java
package lsp.shapes.badDesign;

public class Main {
    public static void main(String[] args) {
        new Client(new Rectangle()).printArea();
        new Client(new Square()).printArea();   // a Square is accepted where a Rectangle is expected
    }
}
```

```text
Expected 50.0, got 50.0
Expected 50.0, got 100.0
```

With a square, `setLength(5)` set the side to 5, then `setBreadth(10)` set the same side to 10, and the area came out as 10 times 10, which is 100. The client asked for a 5 by 10 shape and got a 10 by 10 one, with no exception to warn it.

```mermaid
---
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    autonumber
    box rgba(75,85,99,0.45) Client
        participant C as Client
    end
    box rgba(176,48,48,0.45) Handed in as a Rectangle
        participant S as Square
    end
    C->>S: setLength(5)
    Note over S: side = 5
    C->>S: setBreadth(10)
    Note over S: side = 10, length lost
    C->>S: area()
    S-->>C: 100.0, not 50.0
```

In the terms of the previous note, the square weakened a postcondition. The client relies on a promise of `Rectangle` that is never written down but always true of it: setting the breadth leaves the length unchanged, and setting the length leaves the breadth unchanged. `Square` cannot keep that promise and stay a square, so a mathematically correct is-a turns out to be a behaviourally wrong one.

> [!danger] The program gives a wrong answer instead of failing.
> The fixed deposit at least threw an exception. Here every call succeeds and the area is simply wrong, so the mistake can travel a long way through the program before anyone notices it.

## The fix: a Shape interface

The fix is the same as for the bank accounts. Square and rectangle do not share setters that behave alike, but they do share something: every shape has an area. That becomes a common interface with one method:

```java
// src/lsp/shapes/goodDesign/Shape.java
package lsp.shapes.goodDesign;

public interface Shape {
    double area();
}
```

Rectangle and square become two separate classes, both implementing `Shape` and neither extending the other. Each keeps its own measurements, set once through its constructor, and defines the area its own way: length times breadth for one, side times side for the other.

```java
// src/lsp/shapes/goodDesign/Rectangle.java
package lsp.shapes.goodDesign;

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
// src/lsp/shapes/goodDesign/Square.java
package lsp.shapes.goodDesign;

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

The client now expects a `Shape`, and either a square or a rectangle can be passed to it. It knows that a shape has exactly one method, `area`, so that is the only call it makes:

```java
// src/lsp/shapes/goodDesign/Client.java
package lsp.shapes.goodDesign;

public class Client {

    private final Shape shape;

    public Client(Shape shape) {
        this.shape = shape;
    }

    public void printArea() {
        System.out.println(shape.getClass().getSimpleName() + " area: " + shape.area());
    }
}
```

```java
// src/lsp/shapes/goodDesign/Main.java
package lsp.shapes.goodDesign;

public class Main {
    public static void main(String[] args) {
        new Client(new Rectangle(5, 10)).printArea();
        new Client(new Square(10)).printArea();
    }
}
```

```text
Rectangle area: 50.0
Square area: 100.0
```

The square is no longer a rectangle in the code. Both are shapes, and the only promise `Shape` makes, that `area` returns the shape's area, is one both can keep.

The setters are gone as well. Each object's size is now fixed when it is created, so a client that wants a 5 by 20 rectangle creates `new Rectangle(5, 20)` rather than resizing an old one. `Rectangle` could keep its two setters, since no square inherits them any more; they are left out here only to keep the two classes alike. What `Rectangle` can never be again is a parent whose setters a square has to honour.

```mermaid
classDiagram
    direction BT
    class Shape:::mech {
        <<interface>>
        +area() double
    }
    class Rectangle:::good {
        -length: double
        -breadth: double
        +area() double
    }
    class Square:::good {
        -side: double
        +area() double
    }
    class Client:::actor {
        -shape: Shape
        +printArea() void
    }
    Rectangle ..|> Shape : implements
    Square ..|> Shape : implements
    Client --> Shape : has a
    classDef mech  fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good  fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
```

## Vehicles without engines

Every bicycle is a vehicle, so `Bicycle extends Vehicle` sounds right. But suppose `Vehicle` has a method about the engine:

```java
// src/lsp/vehicles/badDesign/Vehicle.java
package lsp.vehicles.badDesign;

public class Vehicle {
    public void startEngine() {
        System.out.println("Engine started");
    }
}
```

A bicycle has no engine, so its override can only refuse:

```java
// src/lsp/vehicles/badDesign/Bicycle.java
package lsp.vehicles.badDesign;

public class Bicycle extends Vehicle {
    @Override
    public void startEngine() {
        throw new UnsupportedOperationException("A bicycle has no engine");
    }
}
```

This is the fixed deposit account again: a child that cannot perform an operation its parent promises. The fix follows the same pattern. `Vehicle` becomes an interface holding only what every vehicle does, with nothing about engines, here a single `start` method. A second interface, `VehicleWithEngine`, extends it and adds the engine-related methods:

```java
// src/lsp/vehicles/goodDesign/Vehicle.java
package lsp.vehicles.goodDesign;

public interface Vehicle {
    void start();
}
```

```java
// src/lsp/vehicles/goodDesign/VehicleWithEngine.java
package lsp.vehicles.goodDesign;

public interface VehicleWithEngine extends Vehicle {
    void startEngine();
}
```

The bicycle implements `Vehicle`, and the vehicles with engines, here a car, implement `VehicleWithEngine`:

```java
// src/lsp/vehicles/goodDesign/Bicycle.java
package lsp.vehicles.goodDesign;

public class Bicycle implements Vehicle {
    @Override
    public void start() {
        System.out.println("Bicycle: pedalling off");
    }
}
```

```java
// src/lsp/vehicles/goodDesign/Car.java
package lsp.vehicles.goodDesign;

public class Car implements VehicleWithEngine {
    @Override
    public void startEngine() {
        System.out.println("Car: engine started");
    }

    @Override
    public void start() {
        startEngine();
        System.out.println("Car: driving off");
    }
}
```

Both names, `Vehicle` and `Bicycle`, exist in the bad and the good packages, so the `Main` below imports the good versions and writes the bad ones out in full, `lsp.vehicles.badDesign.Bicycle`:

```java
// src/lsp/vehicles/Main.java
package lsp.vehicles;

import lsp.vehicles.goodDesign.Bicycle;
import lsp.vehicles.goodDesign.Car;
import lsp.vehicles.goodDesign.Vehicle;

public class Main {
    public static void main(String[] args) {
        Vehicle[] vehicles = { new Car(), new Bicycle() };
        for (Vehicle vehicle : vehicles) {
            vehicle.start();
        }

        lsp.vehicles.badDesign.Vehicle oldBicycle = new lsp.vehicles.badDesign.Bicycle();
        oldBicycle.startEngine();
    }
}
```

```text
Car: engine started
Car: driving off
Bicycle: pedalling off
Exception in thread "main" java.lang.UnsupportedOperationException: A bicycle has no engine
	at lsp.vehicles.badDesign.Bicycle.startEngine(Bicycle.java:7)
	at lsp.vehicles.Main.main(Main.java:16)
```

In the good design, code that holds any `Vehicle` can call `start` on a car and a bicycle alike. In the bad design, code holding a `Vehicle` called `startEngine`, which `Vehicle` promises, and the bicycle crashed.

```mermaid
classDiagram
    direction BT
    class Vehicle:::mech {
        <<interface>>
        +start() void
    }
    class VehicleWithEngine:::mech {
        <<interface>>
        +startEngine() void
    }
    class Bicycle:::good {
        +start() void
    }
    class Car:::good {
        +start() void
        +startEngine() void
    }
    VehicleWithEngine --|> Vehicle : extends
    Bicycle ..|> Vehicle : implements
    Car ..|> VehicleWithEngine : implements
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
```

## Birds that cannot fly

Every penguin is a bird, so `Penguin extends Bird`. And if `Bird` has a `fly` method, the penguin is stuck again, because penguins cannot fly:

```java
// src/lsp/birds/badDesign/Bird.java
package lsp.birds.badDesign;

public class Bird {
    public void fly() {
        System.out.println("Flying");
    }
}
```

```java
// src/lsp/birds/badDesign/Penguin.java
package lsp.birds.badDesign;

public class Penguin extends Bird {
    @Override
    public void fly() {
        throw new UnsupportedOperationException("A penguin cannot fly");
    }
}
```

The problem is not that a penguin is not a bird. It is that `Bird` assumed flying is something every bird does. So `Bird` becomes an interface with only what every bird does, say `eat`, since every bird eats, and flying moves to a second interface, `Flyable`, that extends it:

```java
// src/lsp/birds/goodDesign/Bird.java
package lsp.birds.goodDesign;

public interface Bird {
    void eat();
}
```

```java
// src/lsp/birds/goodDesign/Flyable.java
package lsp.birds.goodDesign;

public interface Flyable extends Bird {
    void fly();
}
```

The penguin implements only `Bird`, because it cannot fly. A sparrow implements `Flyable`:

```java
// src/lsp/birds/goodDesign/Penguin.java
package lsp.birds.goodDesign;

public class Penguin implements Bird {
    @Override
    public void eat() {
        System.out.println("Penguin is eating");
    }
}
```

```java
// src/lsp/birds/goodDesign/Sparrow.java
package lsp.birds.goodDesign;

public class Sparrow implements Flyable {
    @Override
    public void eat() {
        System.out.println("Sparrow is eating");
    }

    @Override
    public void fly() {
        System.out.println("Sparrow is flying");
    }
}
```

```java
// src/lsp/birds/Main.java
package lsp.birds;

import lsp.birds.goodDesign.Bird;
import lsp.birds.goodDesign.Flyable;
import lsp.birds.goodDesign.Penguin;
import lsp.birds.goodDesign.Sparrow;

public class Main {
    public static void main(String[] args) {
        Bird[] birds = { new Sparrow(), new Penguin() };
        for (Bird bird : birds) {
            bird.eat();
        }

        Flyable flyer = new Sparrow();
        flyer.fly();

        lsp.birds.badDesign.Bird oldPenguin = new lsp.birds.badDesign.Penguin();
        oldPenguin.fly();
    }
}
```

```text
Sparrow is eating
Penguin is eating
Sparrow is flying
Exception in thread "main" java.lang.UnsupportedOperationException: A penguin cannot fly
	at lsp.birds.badDesign.Penguin.fly(Penguin.java:7)
	at lsp.birds.Main.main(Main.java:20)
```

Both are birds and both eat, and only the sparrow claims to fly. As with the bill payment service, asking a penguin to fly is now a compile error rather than a crash. `Flyable flyer = new Penguin();` is rejected with:

```text
error: incompatible types: Penguin cannot be converted to Flyable
```

```mermaid
classDiagram
    direction BT
    class Bird:::mech {
        <<interface>>
        +eat() void
    }
    class Flyable:::mech {
        <<interface>>
        +fly() void
    }
    class Penguin:::good {
        +eat() void
    }
    class Sparrow:::good {
        +eat() void
        +fly() void
    }
    Flyable --|> Bird : extends
    Penguin ..|> Bird : implements
    Sparrow ..|> Flyable : implements
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
```

## One pattern, four times

| Parent | What it promised | The child that could not keep it | Split into |
|---|---|---|---|
| `Account` | deposit and withdraw | fixed deposit, no withdrawal before maturity | `BankAccount`, `WithdrawableAccount` |
| `Rectangle` | length and breadth set independently | square, one side for both | `Shape`, with separate `Rectangle` and `Square` |
| `Vehicle` | an engine that starts | bicycle, no engine | `Vehicle`, `VehicleWithEngine` |
| `Bird` | flight | penguin, cannot fly | `Bird`, `Flyable` |

Each time the is-a sentence was true in plain language, and each time the parent promised something one child could not deliver. The fix followed one rule each time: the parent keeps only what every child can do. Where some of the children share an extra capability (withdrawing, an engine, flight), it moves into a second interface that extends the first, implemented only by the children that have it. Where the children share nothing beyond the common part, as with the square and the rectangle, there is no second interface: they become two separate classes side by side under `Shape`.

> [!tip] Test an inheritance by its methods, not by its sentence.
> Every square is a rectangle, every penguin is a bird. Before writing `extends`, go through the parent's methods one by one and ask whether the child can do each of them the way a client of the parent expects. One no is enough to drop the inheritance.

| The split-interface fix guarantees | It does not guarantee |
|---|---|
| Every class implements only operations it can actually perform | That each implementation keeps the contract of the methods it does have: the four rules still apply inside them |
| A client asking for a capability can only be given an object that has it, checked by the compiler | That the first split is the last: a flying bird that cannot eat, or a vehicle that cannot start, would force another change to the hierarchy |
