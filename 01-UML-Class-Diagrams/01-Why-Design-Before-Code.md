Imagine you have just joined a company and your manager hands you a task: build a library management system. It never arrives as one line. It comes with requirements of two kinds: the functional ones, which say what the system must do (issue a book, return it, search the catalogue), and the non-functional ones, which say how well it must do it (how fast, how many users at once). Before anything is built, those requirements are gathered properly and written down as concrete points.

Now you are holding a list of requirements and you know Java. You know object-oriented programming (OOP), the style of building a program out of objects that each bundle some data with the behaviour that works on it, and you know its four pillars:

- **Abstraction**: showing what an object does while hiding how it does it.
- **Encapsulation**: keeping an object's data private and reachable only through its own methods.
- **Inheritance**: letting one class reuse and extend the members of another.
- **Polymorphism**: one method call behaving differently depending on which object receives it.

You also know where each pillar fits. Two larger subjects sit on top of these pillars: **design principles**, rules of thumb for deciding which class should do what and how classes should depend on each other, so that changing one part does not force changes everywhere; and **design patterns**, named, reusable solutions to design problems that keep recurring. Neither is the subject of this folder, which is about how a design is drawn. So the obvious question is: why not start writing classes, functions and objects right now?

The answer starts with what the job actually is. When you work on a real problem at a company, the biggest skill is not typing code but visualising the problem: being able to represent your own problem as a diagram, to understand someone else's problem from theirs, and to lay out the clean architecture you have in mind so that others can see it.

## Code first works, until the application grows

For a small application, writing code straight away is fine. Small here means four or five classes that interact a little. For a library you would write a `BookShelf` class, a `Book` class, a couple more, and the whole thing fits in your head.

The trouble starts when it stops fitting in your head. You read requirement 1 and write code for it. You read requirement 2 and write code for that. Each step looks reasonable, because each step only ever looked at one small part of the application. After a dozen requirements you notice the application is getting complicated, and the reason is that **nobody ever looked at it whole**. Classes have started depending on each other in ways nobody chose. The application has become tightly coupled (a change to one class forces changes in others), and it got that way one requirement at a time.

```mermaid
flowchart LR
    REQ["Requirements<br/>gathered and written down"]
    subgraph CODEFIRST["Code first"]
        R1["Requirement 1<br/>straight to code"] --> R2["Requirement 2<br/>straight to code"] --> R3["Requirement 3<br/>straight to code"] --> TANGLE["Complicated,<br/>tightly coupled application"]
    end
    subgraph DESIGNFIRST["Design first"]
        D["Design<br/>the whole application drawn as diagrams"] --> C["Code<br/>written from the design"]
    end
    REQ --> R1
    REQ --> D
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef broken fill:#7a1f1f,stroke:#b03030,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    class REQ actor
    class R1,R2,R3 step
    class TANGLE broken
    class D,C good
```

The fix is to put a phase between requirements and code. Building any application goes through three phases in order: **requirements**, then **design**, then **code**. The design phase is the one that matters most, because it is where the whole application is visualised before any of it exists. Code is not written until the design is as good as it can be made.

## UML is the language the design is drawn in

The design is expressed as a set of diagrams called **UML diagrams**. UML stands for **Unified Modeling Language**: a standardised visual language for describing software systems. It is closely tied to object-oriented design, and it defines many kinds of diagram, each explaining a different part of an application.

You do not need all of them. Low-level design (LLD) is designing the classes, their responsibilities and how they connect, as opposed to designing servers and networks. Machine coding rounds are interview rounds where you design a small system and then write working code for it within a fixed time. To be strong at both, three diagrams carry almost all the weight:

1. **Class diagram**
2. **Sequence diagram**
3. **ER diagram**, where ER stands for **entity relationship**

The first two describe the application itself, each from a different angle. The third describes the database behind it. This folder teaches the class diagram in full; the sequence and ER diagrams appear here only as an overview, so that you know what each one is for.

```mermaid
flowchart LR
    R["Requirements"] --> DES
    subgraph DES["Design — drawn as diagrams"]
        CD["Class diagram<br/>the static structure"]
        SD["Sequence diagram<br/>the flow of one journey"]
        ER["ER diagram<br/>the database tables"]
    end
    DES --> CODE["Code"]
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    class CD,SD,ER mech
    class R actor
    class CODE good
```

## Three reasons to draw before you code


```mermaid
flowchart TB
    UML["Drawing the design<br/>before writing code"]
    UML --> V["Visualise<br/>see every class and link at once"]
    UML --> COM["Communicate<br/>explain the design without code"]
    UML --> MIS["Discover mistakes early<br/>edge cases and coupling found on paper"]
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    class UML mech
    class V,COM,MIS good
```


### Class diagram: the static structure

A class diagram answers: if I wrote a class for the student entity, what would it look like? What characteristics (data) and behaviours (methods) would it have? Which characteristics and behaviours does a course have, or a module? How do they interact? Perhaps a student calls a method on a course, and a course calls a method on a module? What does a module's constructor look like?

It shows the architecture of the whole application as it stands still. A well-drawn class diagram converts almost directly into code. What it leaves out is logic: a method appears by name, with what it does, never with how it does it — the how is what the code is for.

Here is a first look at one. Each box is a class, listing its data and then its methods, and each arrow is a link between two classes. Every symbol in it (the minus and plus signs, the colons, the kinds of arrow) is explained in the notes that follow. For now, only the overall shape matters.

```mermaid
classDiagram
    direction LR
    class Student {
        -name: String
        +enroll(course: Course) void
    }
    class Course {
        -title: String
        +addModule(module: Module) void
    }
    class Module {
        -title: String
    }
    class Teacher {
        -name: String
    }
    Student --> Course : enrols in
    Course --> Module : contains
    Teacher --> Course : teaches
```

### Sequence diagram: the flow of one journey

A sequence diagram is **dynamic**. The flow of a whole application would be enormous, so a sequence diagram shows the flow of **one particular user journey**: which object called which, in what order, what response came back, and what happened next.

Take enrolment. A student comes to the college website's dashboard and sees a list of 50 courses. A college rule says every student must enrol in 5. The student picks their 5 favourites and clicks **Enroll now**, and a message says the courses are enrolled. From the front end that is the whole story.

The back end, the server-side code the student never sees, did far more. When the dashboard opened, an API call (a request from the web page to the server) fetched every course. When **Enroll now** was clicked, another API call asked the back end to enrol this student in these courses. The back end then ran a set of validations: is this student allowed to take this course at all (a computer science student, say, may not take civil engineering courses)? Is the user authenticated (proven to be who they claim, through login and sign-up) and authorised to do this? Then a back-end service actually performed the enrolment, possibly through an asynchronous message queue such as Kafka — a system that lets one service hand work to another without waiting for it to finish. A sequence diagram is how that whole order of events is shown.

To read the one below: each participant has a vertical line, time runs from top to bottom (the numbers give the order), a solid arrow is a request one participant sends another, and a dashed arrow is the reply coming back. The shaded bands group the participants into what the student sees and the back end.

```mermaid
---
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    autonumber
    box rgba(75,85,99,0.45) What the student sees
        actor S as Student
        participant D as Dashboard
    end
    box rgba(47,110,166,0.45) Back end
        participant API as Back end<br/>API
        participant V as Validation
        participant E as Enrolment<br/>service
    end
    S->>D: opens the dashboard
    D->>API: fetch all courses
    API-->>D: 50 courses
    S->>D: picks 5, clicks Enroll now
    D->>API: enrol in these 5
    API->>V: authenticated and authorised?
    API->>V: allowed each course?
    V-->>API: all checks pass
    API->>E: enrol the student
    E-->>API: done
    API-->>D: courses enrolled
    D-->>S: Your courses are enrolled
    Note over API,E: Steps 6 to 10 happen out of the student's sight.
```

Sometimes an interviewer asks for a sequence diagram directly, and some problems are explained far better by one than by a class diagram. Which problem calls for which diagram becomes clear with practice.

### ER diagram: the database

The first two diagrams discuss **objects**: the class diagram shows the relationships between them, and the sequence diagram shows the flow between them. But those entities also have to be stored in an actual database — you do not keep everything in memory. An ER diagram shows how they are stored: which tables exist (a student table, a course table, a teacher table) and what the relationship between those tables is.

**Relationships** between tables carry a **cardinality**: how many rows on one side relate to how many on the other. For example, many students may relate to one teacher, a many-to-one relationship. Cardinality gets its own note at the end of this folder, where it is drawn with UML's numbers. ER diagrams usually draw it with marks on the end of each line instead, the crow's foot notation used below:

| Mark at the end of a line | Means |
|---|---|
| two short bars | exactly one |
| a ring and a three-pronged crow's foot | zero or more |

Read the first line below as: each student is guided by exactly one teacher, and a teacher guides zero or more students.

```mermaid
erDiagram
    TEACHER ||--o{ STUDENT : guides
    STUDENT }o--o{ COURSE : enrols_in
    TEACHER ||--o{ COURSE : teaches
```

An ER diagram is not needed for every problem. It becomes essential in the specific cases where how the data is stored is itself part of the design.

## How much of an interview goes on the diagram

In an LLD interview, expect to spend at least the first 15 to 20 minutes drawing a diagram and explaining your architecture. There is no exact answer to how long to draw before you start coding. Nobody can tell you to stop after exactly 15 or 20 minutes. It depends heavily on the interviewer, and how much they care about diagrams versus code.

Sometimes the whole interview goes on diagrams and very little code is written at all. That happens in roughly half of LLD interviews (a rough estimate from experience rather than a measured figure). The interviewer learns most of what they want from the design: how well you think, which edge cases you catch, how you handle them. The diagram forms their first impression of you, and once that impression is good, a few mistakes in the code, or running out of time before finishing it, weigh much less. Once you can draw a class diagram well, writing the code from it becomes easy, because the class diagram already is the code in outline.

> [!important] Drawing UML well does not make a design good.
> UML is a way to express a design, not a guarantee that the design is any good. You can draw flawless UML of a terrible, tightly coupled application. Whether the design is clean depends on applying design principles — the rules of thumb, met at the start of this note, for deciding which class does what and how classes depend on each other. The diagram only makes the design visible, good or bad.

| UML diagrams guarantee | UML diagrams do not guarantee |
|---|---|
| The design can be seen whole before it is coded | That the design is a good one |
| The design can be explained without writing code | Clean code, even when the diagram is drawn perfectly |
| Some mistakes surface before they are written into code | That every mistake surfaces: a tangled design can be drawn just as neatly |
