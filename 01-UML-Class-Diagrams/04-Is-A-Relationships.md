The previous note covered the has-a relationships (association, aggregation and composition), where one class holds objects of another. The second family is simpler, and it is not new at all: it is inheritance, given two UML names.

Say you have a `Vehicle` class and a `Car` class, and a car is a vehicle. In Java you write `Car extends Vehicle`. Now say you also have a `Drivable` interface, and `Car` and `Bike` both implement it: `Car implements Drivable`, `Bike implements Drivable`. Both of these are inheritance, a class taking on the members or the contract of another type. Both are also described by the same English phrase, **is-a**: a car is a vehicle; a bike is a drivable thing. On a diagram, though, they need different lines, because Java has two different keywords for them.0

## Generalization: a class inherits from a class

**Generalization** is simply the UML name for class-to-class inheritance, the **is-a relationship**. When a child class inherits from a parent class, the relationship between them is generalization. It does not matter whether the parent is abstract or concrete.

```java
// src/isa/Vehicle.java
package isa;

public class Vehicle {
    public void start() {
        System.out.println("Vehicle starting");
    }
}
```

```java
// src/isa/Car.java — first version, extends only
package isa;

public class Car extends Vehicle {
    @Override
    public void start() {
        System.out.println("Car starting with a key");
    }
}
```

`@Override` marks a method that replaces one inherited from the parent; the compiler checks that the parent really has a method with that signature. The relationship reads child is a parent: a `Car` is a `Vehicle`, which is why a `Car` can be stored in a `Vehicle` variable. In general the code is always `class Child extends Parent`.

UML draws generalization as a **solid line ending in a hollow triangle**, and the triangle points at the parent. The line can carry the label `extends` to make it obvious.

```mermaid
classDiagram
    direction BT
    class Vehicle:::mech {
        +start() void
    }
    class Car:::good {
        +start() void
    }
    Vehicle <|-- Car : extends
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
```

> [!warning] The triangle is hollow, never filled.
> Saying filled arrow for generalization is a common slip, and it is wrong: the UML specification describes generalization as a line with a hollow triangle as an arrowhead, pointing at the general class. Filled shapes belong to composition's diamond, and mixing the two up changes what the diagram claims.

## Realization: a class implements an interface

**Realization** is exactly like generalization, except that the parent is an **interface** rather than a class. An interface declares methods without implementing them; a class that implements the interface promises to provide every one of them — it realises the contract.

Take `Drivable`, an interface for any vehicle that can be driven, with `Car` and `Bike` as two concrete classes that implement it, each overriding its method.

```java
// src/isa/Drivable.java
package isa;

public interface Drivable {
    void drive();
}
```

`Car` now does both: it keeps extending `Vehicle` and also implements `Drivable`, so it gains a `drive` method. This is the final version of the file:

```java
// src/isa/Car.java
package isa;

public class Car extends Vehicle implements Drivable {
    @Override
    public void start() {
        System.out.println("Car starting with a key");
    }

    @Override
    public void drive() {
        System.out.println("Car is being driven");
    }
}
```

```java
// src/isa/Bike.java
package isa;

public class Bike implements Drivable {
    @Override
    public void drive() {
        System.out.println("Bike is being ridden");
    }
}
```

UML draws realization as a **dashed line ending in a hollow triangle**, pointing at the interface, which carries its `<<interface>>` label. The lines can carry the label `implements`.

```mermaid
classDiagram
    direction BT
    class Drivable:::mech {
        <<interface>>
        +drive() void
    }
    class Car:::good {
        +drive() void
    }
    class Bike:::good {
        +drive() void
    }
    Drivable <|.. Car : implements
    Drivable <|.. Bike : implements
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
```

## Why two names for one idea

Both are inheritance and both are is-a. They get separate names, and separate lines, because the difference between class-to-class inheritance and interface-to-class inheritance matters, and Java marks it with two keywords:

| | Generalization | Realization |
|---|---|---|
| Parent is | a class, abstract or concrete | an interface |
| Java keyword | `extends` | `implements` |
| UML line | solid, hollow triangle at the parent | dashed, hollow triangle at the interface |
| Reads as | child is a parent | class fulfils the interface's contract |

The final `Car` does both at once: it extends `Vehicle` and implements `Drivable`, so it has a solid line to `Vehicle` and a dashed line to `Drivable`.

```java
// src/isa/Main.java
package isa;

public class Main {
    public static void main(String[] args) {
        Vehicle vehicle = new Car();
        vehicle.start();
        System.out.println("A Car is a Vehicle: " + (vehicle instanceof Vehicle));

        Drivable[] garage = { new Car(), new Bike() };
        for (Drivable d : garage) {
            d.drive();
        }
    }
}
```

```text
Car starting with a key
A Car is a Vehicle: true
Car is being driven
Bike is being ridden
```

```mermaid
classDiagram
    direction BT
    class Vehicle:::mech
    class Drivable:::mech {
        <<interface>>
    }
    class Car:::good
    class Bike:::good
    Vehicle <|-- Car : extends
    Drivable <|.. Car : implements
    Drivable <|.. Bike : implements
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
```

| Generalization and realization guarantee | They do not guarantee |
|---|---|
| The child can be used wherever the parent type is expected, as `Vehicle vehicle = new Car()` shows | That the child behaves sensibly in the parent's place: compiling is not the same as being correct |
| A concrete class that implements an interface has a body for every method the interface declares (its own, or a default method: a ready-made body the interface itself may supply with the `default` keyword), or it fails with `Bike is not abstract and does not override abstract method drive() in Drivable` | That inheritance was the right choice over holding an object — that is a design decision the diagram only records |
