The previous note established that a class diagram shows the static structure of an application: its classes, their data and behaviour, and how they connect. Before any connection can be drawn, a single class has to be drawn, and UML has precise rules for that. Start from a plain Java class.

```java
// src/drawing/Student.java
package drawing;

public class Student {
    private static int totalStudents = 0;

    private String name;
    private int age;
    private int rollNo;

    public Student(String name, int age, int rollNo) {
        this.name = name;
        this.age = age;
        this.rollNo = rollNo;
        totalStudents++;
    }

    public void markAttendance() {
        System.out.println(name + " is present");
    }

    public void enrollCourse(String courseName) {
        System.out.println(name + " enrolled in " + courseName);
    }

    public static int getTotalStudents() {
        return totalStudents;
    }
}
```

```java
// src/drawing/Main.java
package drawing;

public class Main {
    public static void main(String[] args) {
        Student asha = new Student("Asha", 20, 101);
        Student ravi = new Student("Ravi", 21, 102);
        asha.markAttendance();
        ravi.enrollCourse("Databases");
        System.out.println("Total students: " + Student.getTotalStudents());
    }
}
```

```text
Asha is present
Ravi enrolled in Databases
Total students: 2
```

A class holds two kinds of thing: its **characteristics**, the data each object carries (here `name`, `age` and `rollNo`), and its **behaviours**, the methods it offers (here `markAttendance` and `enrollCourse`). The constructor (the special block that runs when an object is created with `new`) counts as a behaviour too, since it is a kind of method. To draw this class, every characteristic and every behaviour needs a place on paper.

## The box has three compartments

UML draws a class as a rectangle divided into three compartments, top to bottom:

1. **The class name**: exactly the name used in code, here `Student`. Class names are normally singular and follow the language's naming conventions.
2. **The attributes**: the characteristics, one per line.
3. **The operations**: the behaviours, one per line, including the constructor.

```mermaid
classDiagram
    class Student {
        -name: String
        -age: int
        -rollNo: int
        +Student(name: String, age: int, rollNo: int)
        +markAttendance() void
        +enrollCourse(courseName: String) void
    }
```

## Attributes: name, colon, type

You might expect to write an attribute the way Java declares it: `String name`. UML reverses it. **The name comes first, then a colon, then the type**:

```text
- name: String
- age: int
- rollNo: int
```

Every attribute follows that pattern whatever its type: a `boolean` or `long` attribute is written the same way, name then colon then type. Strictly, the part after the colon is the attribute's type, though it is often called its return type in conversation.

## The visibility symbol in front

The text so far says what each attribute is called and what type it holds, but not who may access it. That is shown by a **visibility symbol** written in front of the name. In Java terms, visibility is the access modifier. `name`, `age` and `rollNo` are all `private`, so each gets a minus sign.

| Symbol | UML visibility | Java access modifier | Who can access it in Java |
|---|---|---|---|
| `+` | public | `public` | any class |
| `-` | private | `private` | only the declaring class |
| `#` | protected | `protected` | subclasses, and every class in the same package |
| `~` | package | none (the default, called package-private) | only classes in the same package |

A **package** in Java is a named group of classes, declared by the `package` line at the top of each file. The last column of the table is easy to get wrong, so here it is run. `Person` lives in a package called `school` and has one field of each of the two less common kinds:

```java
// src/school/Person.java
package school;

public class Person {
    String nickname = "Ash";
    protected String surname = "Rao";
}
```

`Registrar` is in the same package, so it can read both fields:

```java
// src/school/Registrar.java
package school;

public class Registrar {
    public String read(Person p) {
        return p.nickname + " " + p.surname;
    }
}
```

`Teacher` is in a different package, `other`, but extends `Person`, so it can read the protected `surname` of its own object:

```java
// src/other/Teacher.java
package other;

import school.Person;

public class Teacher extends Person {
    public String readOwnSurname() {
        return surname;
    }
}
```

```java
// src/other/Main.java
package other;

import school.Person;
import school.Registrar;

public class Main {
    public static void main(String[] args) {
        System.out.println(new Registrar().read(new Person()));
        System.out.println(new Teacher().readOwnSurname());
    }
}
```

```text
Ash Rao
Rao
```

`Outsider` is also in `other` but does not extend `Person`. The same read that worked in `Registrar` now fails to compile, on both fields:

```java
// src/other/Outsider.java
package other;

import school.Person;

public class Outsider {
    public String read(Person p) {
        return p.nickname + " " + p.surname;
    }
}
```

```text
other/Outsider.java:7: error: nickname is not public in Person; cannot be accessed from outside package
other/Outsider.java:7: error: surname has protected access in Person
```

> [!warning] Java's protected is wider than UML's protected.
> In UML, a protected member is visible to elements that inherit from the class. Java's `protected` grants that and also grants access to every class in the same package, whether it inherits or not. When a diagram shows `#` and the code is Java, the code is slightly more open than the diagram says.

In practice Java code mostly uses `public` and `private`; `protected` and package-private are rare. So the minus and the plus are the two symbols to focus on.

## Operations: name, brackets, colon, return type

An operation is written the same way round. **The name and its brackets come first, then a colon, then the return type.** Both methods of `Student` return nothing, so their return type is `void`, and both are public, so each gets a plus:

```text
+ markAttendance(): void
+ enrollCourse(courseName: String): void
```

If a method returned a `long`, an `int` or a `boolean`, that type would go after the colon instead.

Parameters inside the brackets follow the attribute pattern (name, colon, type) and are separated by commas. The general form, as the UML specification defines it, is:

```text
visibility name(parameterName: Type, ...): ReturnType
```

## Constructors have no return type

The constructor is drawn as an operation named after the class. It takes three arguments, written name-colon-type like everything else:

```text
+ Student(name: String, age: int, rollNo: int)
```

There is nothing after the closing bracket, because **a constructor has no return type** — not even `void`.

> [!bug] Adding void to a constructor silently turns it into a method.
> Java does not reject this. A method named exactly like its class, with `void` in front, compiles as an ordinary method, and the class quietly falls back to the default no-argument constructor. The mistake only surfaces where an object is created:
>
> ```java
> // t1/Student.java
> public class Student {
>     private String name;
>
>     public void Student(String name) {
>         this.name = name;
>     }
>
>     public static void main(String[] args) {
>         Student s = new Student("Asha");
>     }
> }
> ```
>
> ```text
> Student.java:9: error: constructor Student in class Student cannot be applied to given types;
>         Student s = new Student("Asha");
>                     ^
>   required: no arguments
> ```

## Static members are underlined

A **static** member belongs to the class itself rather than to any one object. `getTotalStudents` is static because the total number of students in the college is not a property of any single student: every `Student` object shares the one counter.

The text for a static operation looks exactly like any other: plus sign, name, brackets, colon, return type. What marks it as static is that **the whole line is underlined**. The same rule applies to a static attribute: write it normally and underline it. In the specification's own words, static features are underlined.

```text
+ getTotalStudents(): int        (underlined)
- totalStudents: int             (underlined)
```

In the full `Student` box, the two static lines are the underlined ones:

```mermaid
classDiagram
    class Student {
        -totalStudents: int$
        -name: String
        -age: int
        -rollNo: int
        +Student(name: String, age: int, rollNo: int)
        +markAttendance() void
        +enrollCourse(courseName: String) void
        +getTotalStudents()$ int
    }
```

## Abstract classes and interfaces are labelled above the name

An **abstract class** is a class that cannot be instantiated with `new`; it exists to be extended, and it may leave some methods without a body for its subclasses to fill in. An **interface** is a pure contract: a list of methods that any class implementing it must provide. Both are drawn as the same three-compartment box, with a label above the name to say which kind of thing it is. A concrete class, an ordinary class you can create objects from, needs no label at all.

| Kind | How it is marked |
|---|---|
| Concrete class | nothing, just the name |
| Interface | the keyword `<<interface>>` above the name, written with guillemets as `«interface»` in the specification |
| Abstract class | the name in italics, or `{abstract}` after or below the name, per the specification; `<<abstract>>` above the name is a widespread tool convention that means the same thing |

```java
// src/drawing/LibraryItem.java
package drawing;

public abstract class LibraryItem {
    private String title;

    public LibraryItem(String title) {
        this.title = title;
    }

    public abstract int getMaxBorrowDays();
}
```

```java
// src/drawing/CourseWork.java
package drawing;

public interface CourseWork {
    void submit();
}
```

```mermaid
classDiagram
    direction LR
    class LibraryItem:::step {
        <<abstract>>
        -title: String
        +getMaxBorrowDays()* int
    }
    class CourseWork:::mech {
        <<interface>>
        +submit() void
    }
    class Student:::inert {
        -name: String
        +markAttendance() void
    }
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef inert fill:#3a3a3a,stroke:#5a5a5a,stroke-width:1.5px,color:#fff
```

Inside the `LibraryItem` box, the method `getMaxBorrowDays` is drawn slanted. That marks it as an abstract method, one declared without a body for subclasses to supply. Slanting abstract methods is a common convention of diagram tools; the UML specification itself only says how to mark an abstract class.

The label is not decoration. Java refuses to create either one directly:

```java
// src/drawing/Instantiate.java
package drawing;

public class Instantiate {
    Object item = new LibraryItem("Dune");
    Object work = new CourseWork();
}
```

```text
drawing/Instantiate.java:4: error: LibraryItem is abstract; cannot be instantiated
drawing/Instantiate.java:5: error: CourseWork is abstract; cannot be instantiated
```

Java reports the interface as abstract too, because every interface is implicitly abstract.

## How strictly the rules are followed in practice

Everything above is the official rule set, and a diagram on a documentation website will follow it: the minus and plus symbols, name before type, colon before return type. In an interview, almost nobody follows it that strictly, and no interviewer expects it. The goal is not to become a UML expert. The goal is low-level design, and you need exactly as much UML as it takes to convey a design.

So the same `Student` is very often drawn like this, in Java order, with no symbols:

```text
Student
----------------------------
String name
int age
int rollNo
----------------------------
void markAttendance()
void enrollCourse(String courseName)
int getTotalStudents()
```

The relaxations that are generally accepted:

- **Visibility symbols are often dropped**, because it is understood that most fields are private and most methods are public. A method that genuinely is private is then marked with a minus.
- **The constructor is usually left out** when it only assigns values to fields, as `Student`'s does. It earns a place when it does real work that matters to the design — some pre-processing, or loading an expensive resource the moment the object is created.
- **Getters, setters and other boilerplate are left out.** They do no extra work, so they add lines without adding meaning.

The rule of thumb behind all three: a box should hold only the variables and methods that explain something about the design. Code can have many methods and variables that are not very important; the diagram is where only the important ones appear, so that a line like `markAttendance()` stands out as something that matters.

> [!tip] Know the full rules even though you will relax them.
> There is no hard rule that every interview must follow standard UML. But knowing the standard rules means you can switch to them when a diagram needs to be precise, or when an interviewer asks. Which shortcuts are acceptable becomes clear as you practise problems.

| The strict notation guarantees | The strict notation does not guarantee |
|---|---|
| Anyone who knows UML reads the box the same way | A better design than the relaxed version |
| Visibility, types and static members are all explicit | That every member shown actually matters to the design |
