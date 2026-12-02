The previous note drew one class as a box with three compartments: name, attributes, operations. An application is never one class. A student enrols in courses; a car is a kind of vehicle. Those links between classes have to be drawn too, and the question is which line, with which arrowhead, means what.

## Six kinds of relationship

You might expect two kinds of link between classes: inheritance (one class is a kind of another) and holding (one class keeps an object of another in a field; this is often loosely called composition, a word this note will give a stricter meaning). UML distinguishes six:

1. **Association**
2. **Aggregation**
3. **Composition**
4. **Generalization**
5. **Realization**
6. **Dependency**

The names sound complicated; the ideas are not. And the six are more theoretical than they look, because once you write the code, most of them collapse back into the two shapes you expected. By what their code looks like, they fall into three families:

- **Association, aggregation and composition**: the **has-a** family. In code, all three are one class keeping an object of another class in a field: the holding shape.
- **Generalization and realization**: the **is-a** family. In code, both are one class inheriting from another type, with `extends` or `implements`: the inheritance shape.
- **Dependency**: a family of one, called **uses**. In code it leaves even less trace than the others: one class receives an object of another as a method argument, uses it, and keeps nothing.

```mermaid
flowchart TB
    SIX["Six UML relationships"]
    subgraph HAS["Has-a — code: a field holding another object"]
        AS["Association"]
        AG["Aggregation"]
        CO["Composition"]
    end
    subgraph INH["Is-a — code: extends or implements"]
        GE["Generalization"]
        RE["Realization"]
    end
    subgraph USE["Uses — code: a method argument, nothing kept"]
        DE["Dependency"]
    end
    SIX --> HAS
    SIX --> INH
    SIX --> USE
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    class AS,AG,CO mech
    class GE,RE good
    class DE step
    class SIX actor
```

This note covers the first family, the **has-a** relationships, because they are the ones that are easiest to confuse. Generalization and realization have the next note; dependency has the one after.

## Association: the weakest link

Take a `Student` and a `Course`. This `Student` is a fresh, minimal one, separate from the fuller class the previous note drew: it has only a name and its courses, which is all this note needs. A student enrols in multiple courses. For a student to enrol in a course, somewhere inside the student object there must be a course object — or, since a student takes several, a list of them. Say a student has 5 courses: `courses.get(0)` returns the first course and `courses.get(1)` the second, and each of those is a `Course`.

```java
// src/hasa/Course.java
package hasa;

public class Course {
    private String title;

    public Course(String title) {
        this.title = title;
    }

    public String getTitle() {
        return title;
    }
}
```

```java
// src/hasa/Student.java
package hasa;

import java.util.ArrayList;
import java.util.List;

public class Student {
    private String name;
    private List<Course> courses = new ArrayList<>();

    public Student(String name) {
        this.name = name;
    }

    public void enroll(Course course) {
        courses.add(course);
    }

    public List<Course> getCourses() {
        return courses;
    }
}
```

The relationship between them is an **association**: a structural link between two classes, in which neither depends on the other to exist. It is **the weakest form of relationship**. If a student had no courses, courses would still exist; a course nobody has taken is still a course. If no course had a student, students would still exist; a student who has not enrolled in anything yet is still a student. The link is there, and it is useful, but take it away and both sides carry on.

A second example: a person lives in a house. The person and the house are linked (the person lives in it), but neither one's existence depends on the other, and nothing stronger than that link exists between them. That is an association too.

UML draws an association as a **solid line** between the two classes. An **open arrowhead** on one end says the link can be followed in that direction (from a `Student` you can reach its courses), and a label on the line can say what the link means. Had a student held exactly one course, the field would be a single `Course course` instead of a list; the line is the same.

```mermaid
classDiagram
    direction LR
    class Student:::mech {
        -name: String
        -courses: List~Course~
        +getCourses() List~Course~
    }
    class Course:::actor {
        -title: String
    }
    Student --> Course : enrolled in
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
```

## Aggregation: a weak whole made of parts

Picture a room. In it there is a bed, a chair and a TV. If you had to express this room in a program, the objects that come to mind are the ones you can see: `Room`, `Bed`, `Chair`, `Tv`.

What is the relationship between the room and the other three? The bed, the chair and the TV are each **part of** the room. Think of the room as a container, a large object, and the other three as items placed inside it. The room is made by aggregating them: put a bed, a chair and a TV together into a room and you have the big container object.

That is **aggregation**: a **whole-part relationship**, in which one object is the whole and the others are its parts. It is a step stronger than plain association, because the student was not a container of courses but the room genuinely is a container of its furniture.

It is still called a **weak** whole-part relationship, and here is why. Take the bed, the chair and the TV out of the room, and every one of them still exists. A bed can exist without a room. So can a chair, and so can a TV. They are parts of the room, but they do not depend on it to exist.

```java
// src/hasa/Room.java
package hasa;

public class Room {
    private Bed bed;
    private Chair chair;
    private Tv tv;

    public Room(Bed bed, Chair chair, Tv tv) {
        this.bed = bed;
        this.chair = chair;
        this.tv = tv;
    }

    public Bed getBed() {
        return bed;
    }
}
```

`Bed`, `Chair` and `Tv` are three small classes of the same shape, each holding a label. If the room held several chairs, several TVs and several beds, each field would simply become a list.

UML draws aggregation as a solid line with a **hollow diamond** at the end touching the whole, here the `Room`.

```mermaid
classDiagram
    direction TB
    class Tv:::good
    class Chair:::good
    class Bed:::good
    class Room:::mech {
        -bed: Bed
        -chair: Chair
        -tv: Tv
    }
    Room o-- Bed
    Room o-- Chair
    Room o-- Tv
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
```

## Composition: the parts cannot exist without the whole

Composition is the same whole-part idea, at full strength. There is a container, there are objects inside it, but **the objects inside cannot exist without the container**. It is the **strongest form of whole-part relationship**.

A real-world example first. Take a chair and break it into its parts: the arms, the headrest, the legs. Can those exist without the chair? An independent chair arm, an independent headrest, independent chair legs — no. All of them put together make the object called a chair, and apart from it they are not anything. The chair holds them as parts, but in such a way that none of them exists independently.

Now a programming example, the kind used in actual applications. Build the cart in an e-commerce application. The cart is where orders are stored. You create an order with the ID 101 and add items to it: a laptop is an item, a mouse is an item, a mouse pad is an item. To represent this, the order becomes an `Order` class and each item an `OrderItem` class.

What is the relationship between `Order` and `OrderItem`? Walk up from the weakest:

- **Is it plain association?** That would mean an order has an order item and nothing more. It is more than that. The items are not just linked to order 101; they live inside it. That is a whole-part relationship.
- **Is it aggregation?** That depends on one question: **can an order item exist without its order?** It cannot. Take the clear cart button, which deletes order 101. Every item you added was added to that order and belongs to it, so when the order goes, the laptop line, the mouse line and the mouse pad line all go with it. They cannot exist independently.

So the relationship is **composition**.

```java
// src/hasa/Order.java
package hasa;

import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class Order {
    private int id;
    private List<OrderItem> items = new ArrayList<>();

    public Order(int id) {
        this.id = id;
    }

    public void addItem(String product, int quantity) {
        items.add(new OrderItem(product, quantity));
    }

    public List<OrderItem> getOrderItems() {
        return Collections.unmodifiableList(items);
    }

    public int getId() {
        return id;
    }
}
```

```java
// src/hasa/OrderItem.java
package hasa;

public class OrderItem {
    private String product;
    private int quantity;

    OrderItem(String product, int quantity) {
        this.product = product;
        this.quantity = quantity;
    }

    @Override
    public String toString() {
        return product + " x " + quantity;
    }
}
```

UML draws composition exactly like aggregation, except that **the diamond is filled in**. It still sits at the end touching the whole, the `Order`.

```mermaid
classDiagram
    direction LR
    class Order:::mech {
        -id: int
        -items: List~OrderItem~
        +addItem(product: String, quantity: int) void
        +getOrderItems() List~OrderItem~
    }
    class OrderItem:::step {
        -product: String
        -quantity: int
    }
    Order *-- OrderItem : contains
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
```

**If your application had a rule that an order item can exist without an order, the relationship would be aggregation** — but that would be a wrong rule, because deleting the order is supposed to take its items with it. The relationship comes from the business rule, not from the code.

## The code is the same; the diagram is not

Put the three side by side. `Student` holds a `List<Course>`. `Room` holds a `Bed`, a `Chair` and a `Tv`. `Order` holds a `List<OrderItem>`. In each case one class keeps objects of another class in its fields and hands them out through a getter. Written as code, association, aggregation and composition look the same. **What changes is the theoretical strength of the relationship**, and that is exactly what the diagram records: association is the weakest, aggregation is a bit stronger, and composition is the strongest.

```mermaid
flowchart LR
    AS["Association<br/>Student and Course<br/>linked, both exist alone"] --> AG["Aggregation<br/>Room and Bed<br/>whole and part, part exists alone"] --> CO["Composition<br/>Order and OrderItem<br/>whole and part, part dies with the whole"]
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    class AS actor
    class AG step
    class CO mech
```

All three answer to the same English phrase: has-a. A student has courses. A room has a bed, has a chair, has a TV. An order has order items. So in practice the three are often generalised and simply called **composition**, or a **has-a relationship**, and drawn with the plain association arrow for all of them. In general that is enough to get a design across.

> [!question] So why learn all three?
> Because sometimes an interviewer points at the arrow and asks what kind of relationship it is (association, aggregation or composition), and the answer is a specific line and diamond. And because the distinction answers a real design question that the code alone does not: when an order is deleted, should its items be deleted too? The relationship you drew is what tells you.

## What composition looks like in Java

The examples above make the composition rule something the code enforces rather than just states. This goes a step beyond the relationship itself, so treat it as one way to write it, not the only one.

Java has no delete statement: an object disappears when nothing refers to it any more and the garbage collector reclaims it. So composition in Java means making sure **only the whole ever holds references to its parts**:

- `Order` creates its own items inside `addItem`, so no caller ever has an `OrderItem` that the order did not make.
- The `OrderItem` constructor has no access modifier, so it is package-private: code outside the package cannot create an item on its own. Compiling `new OrderItem("Keyboard", 1)` from another package fails with `OrderItem(String,int) is not public in OrderItem; cannot be accessed from outside package`.
- `getOrderItems` returns a read-only view. Calling `clear()` on it throws `UnsupportedOperationException`.

Aggregation is the opposite shape. `Room` receives its parts from outside through the constructor, so whoever created them still holds them, and they survive the room.

```java
// src/hasa/Main.java
package hasa;

import java.util.HashMap;
import java.util.Map;

public class Main {
    public static void main(String[] args) {
        // Association: the course exists before, and without, any student
        Course databases = new Course("Databases");
        Student asha = new Student("Asha");
        asha.enroll(databases);
        System.out.println("Asha's first course: " + asha.getCourses().get(0).getTitle());

        // Aggregation: the parts are made outside the room and outlive it
        Bed bed = new Bed("single bed");
        Room guestRoom = new Room(bed, new Chair("desk chair"), new Tv("32 inch"));
        guestRoom = null;
        Room newRoom = new Room(bed, new Chair("armchair"), new Tv("43 inch"));
        System.out.println("Bed moved to the new room: " + newRoom.getBed().getLabel());

        // Composition: only the order creates its items
        Map<Integer, Order> cart = new HashMap<>();
        Order order = new Order(101);
        order.addItem("Laptop", 1);
        order.addItem("Mouse", 2);
        order.addItem("Mouse pad", 1);
        cart.put(order.getId(), order);
        System.out.println("Order 101 holds: " + cart.get(101).getOrderItems());

        cart.remove(101);
        order = null;
        System.out.println("Orders left in the cart: " + cart.size());
    }
}
```

```text
Asha's first course: Databases
Bed moved to the new room: single bed
Order 101 holds: [Laptop x 1, Mouse x 2, Mouse pad x 1]
Orders left in the cart: 0
```

The guest room was discarded and its bed went on to furnish the new room. Order 101 was removed from the cart, and since nothing outside the order ever held its items, nothing can reach them any more.

| Composition guarantees | Composition does not guarantee |
|---|---|
| A part belongs to at most one whole at a time | That Java frees the parts' memory the moment the whole is dropped: the garbage collector decides when |
| When the whole is deleted, the parts are deleted with it | That a part is never removed early: the UML specification allows a part to be taken out of the whole before the whole is deleted, in which case it is not deleted with it |
| The whole is responsible for creating and storing its parts | Anything at all, if the code hands its parts out freely — the diagram states the rule, the code has to keep it |

> [!failure] Drawing a filled diamond for a part that is shared.
> A filled diamond promises that the part belongs to one whole and dies with it. Draw one between `Room` and `Bed`, and the design now says that demolishing a room destroys its bed. So the code that moves a bed into a new room contradicts the diagram. When a part can outlive its whole or move between wholes, it is aggregation or plain association.

## Going further: aggregation is loosely defined

The UML specification gives composition precise rules: a part belongs to at most one composite at a time, and is deleted with it. About shared aggregation (the hollow diamond), it says only that the precise semantics vary by application area and modeler. In practice many designs draw a plain association instead of a hollow diamond, and use the diamond only when the whole-part meaning genuinely tells the reader something. A field holding another object does not by itself demand a diamond.
