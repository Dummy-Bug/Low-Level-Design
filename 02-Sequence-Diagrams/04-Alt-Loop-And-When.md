The earlier notes covered the core of a sequence diagram: actors and participants, lifelines, messages and replies, synchronous and asynchronous calls, self-calls, activation bars, and creation and destruction. That is what a design discussion usually needs, and in practice sequence diagrams are kept at a fairly high level: nobody walks through every object being created and destroyed. Low-level design is about writing clean code, and UML diagrams are a tool for it rather than the goal. Still, real flows branch and repeat, and a sequence diagram has a way to show both.

## Branches: the alt fragment

Real enrolment is not a straight line. Before the enrolment service enrols anybody, it checks a series of rules, and each failed rule sends the flow down a different path. Here are four:

- The student must be **active**. A student whose account is inactive is rejected.
- The student must not be **already enrolled** in this course.
- A student may take **at most five courses**. One who already has five is rejected.
- The course must have a **free seat**. A course whose enrolments have reached its capacity is full.

Only if every check passes is the enrolment saved, through an `EnrollmentRepository`, the repository that stores enrolments. This version of `enroll` receives the `Student` and `Course` objects themselves rather than their IDs: fetching them by ID, as `findById` did in the previous note, has already happened, so the checks can read them directly. In code, each failed check throws an exception. `IllegalStateException` is a standard Java exception meaning that the request is not allowed in the current state of things, which is exactly what each rule expresses. The `!` in the first check is Java's not operator: `!student.isActive()` is true when the student is not active.

```java
// src/sequence/fragments/EnrollmentService.java
package sequence.fragments;

public class EnrollmentService {
    private static final int MAX_COURSES = 5;
    private final EnrollmentRepository enrollmentRepository;

    public EnrollmentService(EnrollmentRepository enrollmentRepository) {
        this.enrollmentRepository = enrollmentRepository;
    }

    public Enrollment enroll(Student student, Course course) {
        if (!student.isActive()) {
            throw new IllegalStateException("user is not active");
        }
        if (enrollmentRepository.isEnrolled(student.getId(), course.getId())) {
            throw new IllegalStateException("user is already enrolled");
        }
        if (enrollmentRepository.countForStudent(student.getId()) >= MAX_COURSES) {
            throw new IllegalStateException("user has taken max courses");
        }
        if (enrollmentRepository.countForCourse(course.getId()) >= course.getCapacity()) {
            throw new IllegalStateException("course is full");
        }
        Enrollment enrollment = new Enrollment(student, course);
        enrollmentRepository.save(enrollment);
        return enrollment;
    }
}
```

```java
// src/sequence/fragments/EnrollmentRepository.java
package sequence.fragments;

import java.util.ArrayList;
import java.util.List;

public class EnrollmentRepository {
    private final List<Enrollment> enrollments = new ArrayList<>();

    public void save(Enrollment enrollment) {
        enrollments.add(enrollment);
    }

    public boolean isEnrolled(long studentId, long courseId) {
        return enrollments.stream()
                .anyMatch(e -> e.getStudent().getId() == studentId && e.getCourse().getId() == courseId);
    }

    public long countForStudent(long studentId) {
        return enrollments.stream().filter(e -> e.getStudent().getId() == studentId).count();
    }

    public long countForCourse(long courseId) {
        return enrollments.stream().filter(e -> e.getCourse().getId() == courseId).count();
    }

    public List<Student> studentsIn(long courseId) {
        return enrollments.stream()
                .filter(e -> e.getCourse().getId() == courseId)
                .map(Enrollment::getStudent)
                .toList();
    }
}
```

The repository keeps enrolments in a list and answers questions about them with streams; `studentsIn` is used further down, by the loop example.

```java
// src/sequence/fragments/Student.java
package sequence.fragments;

public class Student {
    private final long id;
    private final String name;
    private final boolean active;

    public Student(long id, String name, boolean active) {
        this.id = id;
        this.name = name;
        this.active = active;
    }

    public long getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public boolean isActive() {
        return active;
    }
}
```

```java
// src/sequence/fragments/Course.java
package sequence.fragments;

public class Course {
    private final long id;
    private final String title;
    private final int capacity;

    public Course(long id, String title, int capacity) {
        this.id = id;
        this.title = title;
        this.capacity = capacity;
    }

    public long getId() {
        return id;
    }

    public String getTitle() {
        return title;
    }

    public int getCapacity() {
        return capacity;
    }
}
```

```java
// src/sequence/fragments/Enrollment.java
package sequence.fragments;

public class Enrollment {
    private final Student student;
    private final Course course;

    public Enrollment(Student student, Course course) {
        this.student = student;
        this.course = course;
    }

    public Student getStudent() {
        return student;
    }

    public Course getCourse() {
        return course;
    }
}
```

Now the question: the code has four `if` statements, each leading somewhere different, plus a path for when none of them fires. How does a sequence diagram express if this, do that; if that, do this other thing; otherwise, do the normal thing?

UML has a keyword for it: **`alt`**, short for alternative. A box is drawn around the part of the flow that branches, with `alt` written in its top-left corner. Dashed horizontal lines divide the box into sections, one per alternative. Each section starts with a **guard**, a condition written in square brackets, and only a section whose guard is true takes place. A section guarded by `else` covers the case where none of the other guards holds. `alt` is the diagram's version of an `if` / `else if` / `else` chain, and a `switch` statement, being a choice among several cases, is drawn with `alt` too.

```mermaid
---
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    box rgba(75,85,99,0.45) Caller
        participant P as CollegePortal
    end
    box rgba(47,110,166,0.45) Enrolment
        participant ES as EnrollmentService
        participant ER as EnrollmentRepository
    end
    P->>ES: enroll(student, course)
    Note over ES,ER: Student and course details<br/>already fetched.
    alt Student is inactive
        ES-->>P: Error: inactive student
    else Already enrolled
        ES-->>P: Error: already enrolled
    else Five courses taken
        ES-->>P: Error: max courses reached
    else Course is full
        ES-->>P: Error: no seats available
    else All checks pass
        ES->>ER: save(enrollment)
        ER-->>ES: saved enrollment
        ES-->>P: Enrollment successful
    end
```

Read it from the top: the college portal calls `enroll`, and then exactly one of the five sections happens. Four of them reply with an error at once. Only the last, all checks pass, goes on to the repository, saves the enrolment, and replies with success.

```java
// src/sequence/fragments/Main.java
package sequence.fragments;

public class Main {
    public static void main(String[] args) {
        EnrollmentRepository repository = new EnrollmentRepository();
        EnrollmentService service = new EnrollmentService(repository);

        Student asha = new Student(7, "Asha", true);
        Student ravi = new Student(8, "Ravi", true);
        Student meera = new Student(9, "Meera", true);
        Student kabir = new Student(10, "Kabir", false);

        Course[] courses = {
            new Course(101, "Databases", 30), new Course(102, "Networks", 30),
            new Course(103, "Operating Systems", 30), new Course(104, "Compilers", 30),
            new Course(105, "Algorithms", 30), new Course(106, "Graphics", 30)
        };
        Course seminar = new Course(201, "Design Seminar", 1);

        for (int i = 0; i < 5; i++) {
            tryEnroll(service, asha, courses[i]);    // five successes
        }
        tryEnroll(service, asha, courses[5]);        // a sixth course
        tryEnroll(service, asha, courses[0]);        // the same course again
        tryEnroll(service, kabir, courses[0]);       // an inactive student
        tryEnroll(service, ravi, seminar);           // takes the only seat
        tryEnroll(service, meera, seminar);          // no seat left
        tryEnroll(service, ravi, courses[0]);

        new Scheduler(new ReminderService(repository, new NotificationService())).runFor(101);
    }

    private static void tryEnroll(EnrollmentService service, Student student, Course course) {
        try {
            service.enroll(student, course);
            System.out.println(student.getName() + " -> " + course.getTitle() + ": enrolled");
        } catch (IllegalStateException e) {
            System.out.println(student.getName() + " -> " + course.getTitle() + ": rejected, " + e.getMessage());
        }
    }
}
```

```text
Asha -> Databases: enrolled
Asha -> Networks: enrolled
Asha -> Operating Systems: enrolled
Asha -> Compilers: enrolled
Asha -> Algorithms: enrolled
Asha -> Graphics: rejected, user has taken max courses
Asha -> Databases: rejected, user is already enrolled
Kabir -> Databases: rejected, user is not active
Ravi -> Design Seminar: enrolled
Meera -> Design Seminar: rejected, course is full
Ravi -> Databases: enrolled
Reminder sent to Asha
Reminder sent to Ravi
Processing complete
```

Every section of the `alt` box shows up in the run: the four rejections, each with its own message, and the successful enrolments. The last three lines come from the loop example below.

> [!tip] Draw the simple outcome unless the branches are the point.
> Alternative flows get complicated fast. Five sections for one method call is already a large diagram, and a real system has many such methods. They are very good for understanding how a system behaves, but a design discussion rarely needs them. Most of the time, show the main path and say in words which checks can stop it.

## Repetition: the loop fragment

A sequence diagram can also show repetition. Suppose there is a notification service whose job is to remind students about a course. A reminder service goes through the list of students enrolled in the course and asks the notification service to remind each one:

```java
// src/sequence/fragments/ReminderService.java
package sequence.fragments;

public class ReminderService {
    private final EnrollmentRepository enrollmentRepository;
    private final NotificationService notificationService;

    public ReminderService(EnrollmentRepository enrollmentRepository, NotificationService notificationService) {
        this.enrollmentRepository = enrollmentRepository;
        this.notificationService = notificationService;
    }

    public String sendCourseReminders(long courseId) {
        for (Student student : enrollmentRepository.studentsIn(courseId)) {
            notificationService.sendReminder(student);
        }
        return "Processing complete";
    }
}
```

```java
// src/sequence/fragments/NotificationService.java
package sequence.fragments;

public class NotificationService {
    public String sendReminder(Student student) {
        System.out.println("Reminder sent to " + student.getName());
        return "Accepted";
    }
}
```

```java
// src/sequence/fragments/Scheduler.java
package sequence.fragments;

public class Scheduler {
    private final ReminderService reminderService;

    public Scheduler(ReminderService reminderService) {
        this.reminderService = reminderService;
    }

    public void runFor(long courseId) {
        System.out.println(reminderService.sendCourseReminders(courseId));
    }
}
```

A scheduler, the component that triggers jobs at set times, starts the whole thing. In place of `alt`, the box around the repeated part says **`loop`**, and its guard says what the loop runs over: here, for each enrolled student.

```mermaid
---
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    box rgba(75,85,99,0.45) Trigger
        participant SC as Scheduler
    end
    box rgba(47,110,166,0.45) Reminders
        participant RS as ReminderService
        participant NS as NotificationService
    end
    SC->>RS: sendCourseReminders(courseId)
    loop For each enrolled student
        RS->>NS: sendReminder(student)
        NS-->>RS: Accepted
    end
    RS-->>SC: Processing complete
```

The scheduler asks the reminder service to send the reminders for one course, passing the course's ID. Inside the loop box, the reminder service calls `sendReminder` and gets `Accepted` back, once per enrolled student. When the loop has gone through every student, the reminder service replies `Processing complete` to the scheduler. In the run above, course 101 had two students, Asha and Ravi, so the loop ran twice. The UML specification also lets a loop's guard state a minimum and a maximum number of iterations when that matters.

Activation bars are left off this diagram to keep it readable, but they could be drawn on all three lifelines as usual.

| `alt` and `loop` guarantee | They do not guarantee |
|---|---|
| With `alt`, at most one section runs, and only one whose guard is true | Which section runs when several guards are true at once. The specification only requires the chosen one's guard to be true, while the code checks in a fixed order: an inactive student who is also already enrolled gets `user is not active`, because that check comes first |
| With `loop`, the boxed messages repeat as the guard describes | How many times the loop runs in a given case, unless the guard states a minimum and maximum |
| The reader sees every branch and repetition the diagram chooses to show | That the diagram shows every branch in the code: branches are routinely left out |

## Going further: the opt fragment

`alt` chooses between alternatives. Sometimes there is no alternative, only a step that either happens or does not, such as sending a confirmation email only when the student has email notifications turned on. For that, UML has **`opt`**, for optional: a box with a single section and a single guard. In the specification's words, either the sole operand happens or nothing happens.

```mermaid
---
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    box rgba(47,110,166,0.45) Enrolment
        participant ES as EnrollmentService
    end
    box rgba(176,138,46,0.45) Email, in the background
        participant EB as EventBroker
    end
    opt Email notifications enabled
        ES-)EB: publish StudentEnrolled
    end
```

| | `alt` | `opt` |
|---|---|---|
| Sections | several, one per alternative | exactly one |
| Like in code | `if` / `else if` / `else` | an `if` with no `else` |
| When no guard is true | nothing in the box happens | the box is skipped |

## Which diagram to draw, and when

Low-level design uses three diagrams: the class diagram, the sequence diagram, and the **ER diagram** (entity-relationship diagram), which shows the tables a database stores and how the tables relate. That does not mean every design problem needs all three, one after another.

- **A class diagram is always drawn.** Most design problems spend most of their time on the class diagram, even if only a small one is needed before writing the code.
- **A sequence diagram is drawn for a particular flow worth explaining.** It is rarely asked for by name. But when you want to make a point about one flow, or the interviewer is keen to understand a specific path (the happy path, where everything succeeds, or an edge case, where something goes wrong), a sequence diagram of that flow shows that you can describe how the system actually behaves, not just name its parts.
- **An ER diagram is drawn when the problem is about data.** Some design problems are entirely database-specific. There the class diagram and the sequence diagram help little, and the work is an ER diagram plus the SQL queries that run against it.

Sometimes the class diagram and the sequence diagram are drawn together. All three together is rare, and for a practical reason: drawing all three can use up an entire two-to-three-hour interview and leave no time to write any code.

Sequence diagrams only come easily with practice, the same as class diagrams. Drawing one for each flow you design, and reading the arrowheads back to check what each one claims, is how the notation stops being something to decode.

```mermaid
flowchart TD
    START["A design problem"] --> CD["Class diagram<br/>always"]
    CD --> Q1{"Is one flow worth<br/>walking through?"}
    Q1 -->|"yes"| SD["Sequence diagram<br/>of that flow"]
    Q1 -->|"no"| CODE["Write the code"]
    SD --> CODE
    START --> Q2{"Is the problem<br/>about the data?"}
    Q2 -->|"yes"| ER["ER diagram<br/>and SQL queries"]
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    class START actor
    class CD mech
    class SD,ER step
    class CODE good
```

> [!important] The class diagram is the one that is never skipped.
> The sequence diagram and the ER diagram are tools reached for when a flow or the data is the point. The class diagram comes first in every problem, however small, and the code is written from it.
