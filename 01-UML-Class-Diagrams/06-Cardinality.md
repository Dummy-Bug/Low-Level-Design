The earlier notes in this folder drew every kind of line between two classes: has-a lines for association, aggregation and composition, is-a lines for generalization and realization, and the uses arrow for dependency. One question none of those lines answers is how many. A student has courses: one, or five? A room has a bed: one, or several? There is one more piece of class diagram notation for that, and it is called **cardinality**.

## How many copies of B does A have?

Take two classes, `A` and `B`, with any relationship between them — say a simple association, A has B, the simplest line there is. In code, somewhere inside `A` there is a `B` object. **Cardinality says how many copies of `B` the `A` holds.**

If `A` needs exactly one copy of `B`, it has one field: `B b`. Then the relationship, seen from `A`'s side, is one.

If `A` needs five copies, you could store them as `B b1, b2, b3, b4, b5`. Far more usefully, you would store them as a list, `List<B> bList`. Now `A` has many.

The examples from earlier notes already carried a cardinality without saying so:

- **A student has courses.** The field was `List<Course> courses`, with no number attached, but such a list has some bound: if a student takes 5 courses, the student has 5 courses, not one.
- **A room has a bed, a chair and a TV**, three separate fields. So one room has one bed, one room has one chair, and one room has one TV.
- **An order has order items**, and there is no upper bound at all, because a customer can add as many items as they like. All you can say is many.

Each relationship below keeps the line it was given in the has-a note (association for student and course, aggregation for room and bed, composition for order and items), with a number added at each end. How to read a number at each end is the next section.

```mermaid
classDiagram
    direction LR
    class Student
    class Course
    class Room
    class Bed
    class Order
    class OrderItem
    Student "*" --> "5" Course : takes
    Room "0..1" o-- "1" Bed : has
    Order "1" *-- "*" OrderItem : contains
```

## Read it from both sides

A relationship has two ends, and cardinality can be read from either one. It is also not only one side that may hold the other: `B` may hold `A` as well, so that `A` keeps a list of `B`s while each `B` keeps its single `A`.

The has-a note built an `Order` that creates and keeps its `OrderItem`s. Here is the same pair with one addition: each item now also keeps a reference back to the order it belongs to, passed in when the order creates it.

```java
// src/cardinality/Order.java
package cardinality;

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
        items.add(new OrderItem(product, quantity, this));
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
// src/cardinality/OrderItem.java
package cardinality;

public class OrderItem {
    private String product;
    private int quantity;
    private Order order;

    OrderItem(String product, int quantity, Order order) {
        this.product = product;
        this.quantity = quantity;
        this.order = order;
    }

    public Order getOrder() {
        return order;
    }

    public String getProduct() {
        return product;
    }
}
```

Read from `Order`'s side, this is a **one-to-many** relationship: one order can have many order items. Read from the other side, many order items can belong to one order. Both sentences describe the same relationship, and the diagram carries both at once: the number written next to a class says how many of **that** class one object at the other end relates to. So a `1` goes next to `Order`, because each item belongs to one order, and a `*` (many) goes next to `OrderItem`, because each order has many items.

```mermaid
classDiagram
    direction LR
    class Order:::mech {
        -id: int
        -items: List~OrderItem~
    }
    class OrderItem:::step {
        -product: String
        -order: Order
    }
    Order "1" *-- "*" OrderItem : has
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
```

## The three kinds of cardinality

Cardinalities fall into a few kinds.

**One-to-one.** One object on each side. It is written as `1` at both ends. One room has one bed, one room has one chair, one room has one TV. Strictly, the room end is `0..1` rather than `1`: the has-a note showed that a bed exists without any room, so a bed is in at most one room and possibly none. That is still called one-to-one; the `0` only says that end is optional.

**One-to-many.** One object on one side, many on the other, as with `Order` and `OrderItem`. It is written `1` at one end and `*` at the other. **Many-to-one** is the same relationship read from the other direction: from `Order` it is one-to-many, from `OrderItem` it is many-to-one, so the two are treated as one kind.

**Many-to-many.** Many on both sides, written `*` at both ends. In code it means a list on both sides. A student takes many courses and a course has many students, so each class keeps a list of the other. This is the has-a note's `Student` and `Course` with one addition: `Course` now keeps a list of its students too, and `enroll` fills in both lists.

```java
// src/cardinality/Student.java
package cardinality;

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
        course.addStudent(this);
    }

    public List<Course> getCourses() {
        return courses;
    }

    public String getName() {
        return name;
    }
}
```

```java
// src/cardinality/Course.java
package cardinality;

import java.util.ArrayList;
import java.util.List;

public class Course {
    private String title;
    private List<Student> students = new ArrayList<>();

    public Course(String title) {
        this.title = title;
    }

    void addStudent(Student student) {
        students.add(student);
    }

    public List<Student> getStudents() {
        return students;
    }

    public String getTitle() {
        return title;
    }
}
```

```mermaid
classDiagram
    direction LR
    class Room
    class Bed
    class Order
    class OrderItem
    class Student
    class Course
    Room "0..1" o-- "1" Bed : one-to-one
    Order "1" *-- "*" OrderItem : one-to-many
    Student "*" --> "*" Course : many-to-many
```

```java
// src/cardinality/Main.java
package cardinality;

public class Main {
    public static void main(String[] args) {
        // One order, many items; each item belongs to exactly one order
        Order order = new Order(101);
        order.addItem("Laptop", 1);
        order.addItem("Mouse", 2);
        OrderItem mouse = order.getOrderItems().get(1);
        System.out.println(mouse.getProduct() + " belongs to order " + mouse.getOrder().getId());
        System.out.println("Order 101 has " + order.getOrderItems().size() + " items");

        // Many students, many courses
        Student asha = new Student("Asha");
        Student ravi = new Student("Ravi");
        Course databases = new Course("Databases");
        Course networks = new Course("Networks");
        asha.enroll(databases);
        asha.enroll(networks);
        ravi.enroll(databases);
        System.out.println("Asha takes " + asha.getCourses().size() + " courses");
        System.out.println("Databases has " + databases.getStudents().size() + " students");
    }
}
```

```text
Mouse belongs to order 101
Order 101 has 2 items
Asha takes 2 courses
Databases has 2 students
```

## The symbols

Cardinality is used constantly to state the upper bound: how many `B`s per `A`, and how many `A`s per `B`. The symbols are few and small.

A word about naming. UML's own word for the number written at one end of a line is **multiplicity**. Cardinality is the word used for database tables, as with the ER diagram in the first note of this folder, and in everyday talk about class diagrams. For the numbers on a class diagram the two words mean the same thing, and these notes use both.

| Symbol | Means | Example |
|---|---|---|
| `1` | exactly one | every order item belongs to one order |
| `0..1` | zero or one | a bed may be in one room, or in none |
| `*` | zero or more | an order may have many items |
| `0..*` | zero or more, the same as `*` | |
| `1..*` | one or more | an order must have at least one item |
| `2..5` | between two and five | a student must take two to five courses, if the college sets that rule |

The UML specification spells out the two shorthands: `1` is the same as `1..1`, and a single `*` is the same as `0..*`.

> [!warning] `1..*` is not the symbol for one-to-many.
> It is tempting to write a one-to-many relationship as `1..*`. But `1..*` is a multiplicity at one end, meaning one or more, and it says nothing about the other end. A one-to-many relationship is a `1` at one end and a `*` at the other. Put `1..*` next to `OrderItem` only if an order must always have at least one item — that is a different rule from an order that may be empty, which takes a plain `*`.

> [!note] A missing number means nothing is known.
> The UML specification says that if no multiplicity is shown on a diagram, no conclusion may be drawn about the multiplicity. A line without numbers does not mean one-to-one; it means the diagram does not say.

| Cardinality guarantees | Cardinality does not guarantee |
|---|---|
| The reader knows how many objects may sit at each end | That the code enforces the bound: a `List` will happily hold six courses when the diagram says five |
| Optional and mandatory ends are distinguished, `0..1` versus `1` | Which direction the link can be followed in (that is navigability, below) |

## Going further: navigability

Multiplicity answers how many. **Navigability** answers a different question: from which object can you follow the link to reach the other one?

The has-a note already met the marker for this: an open arrowhead on the end of an association line says the link can be followed in that direction, as from a `Student` to its courses. In the `Order` example above, the link runs both ways: `Order` keeps its items, and each `OrderItem` keeps its `Order`. That is a **bidirectional** link, and in a plain association both ends would get an arrowhead. If only `OrderItem` kept a reference to `Order`, it would be **unidirectional**, with an arrowhead on the `Order` end alone.

A two-way link has a cost: consistency. If an item is added to an order's list, that item's own `order` field must point at the same order, or the two views of the relationship disagree. That is why `Student.enroll` above updates both sides in one place, adding the course to the student and the student to the course. Two-way links are worth it when both directions are genuinely needed, but **they should not be the default** — add a direction only where the code actually follows it.

```mermaid
flowchart LR
    subgraph UNI["Unidirectional"]
        I1["OrderItem<br/>keeps its Order"] -->|"can reach"| O1["Order<br/>keeps nothing"]
    end
    subgraph BI["Bidirectional"]
        O2["Order<br/>keeps its items"] <-->|"both must agree"| I2["OrderItem<br/>keeps its Order"]
    end
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    class I1,O1 good
    class O2,I2 step
```
