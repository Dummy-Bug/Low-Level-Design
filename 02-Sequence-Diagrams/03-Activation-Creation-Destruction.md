The first note in this folder described a lifeline as the vertical line under a participant, showing how long it is present in the interaction. Being present is not the same as being busy, though. This note adds the marker for when a participant is actually working, and then the two cases where a lifeline does not run the full height of the diagram: an object created partway through, and an object destroyed before the end.

## Activation bars

Take the college portal. Its object was probably created when the application started, and it stays available for as long as the application runs, because nothing ever destroys it. So its lifeline runs the whole height of the diagram. But the portal is not doing something the whole time. It starts working when the student clicks **Enroll**, it calls the enrolment service and waits for the result, and it stops once the `Enrollment` has come back and the confirmation is shown.

That stretch, the period inside a lifeline during which the participant is executing some behaviour, is drawn as an **activation bar**: a narrow rectangle laid over the lifeline, from the moment the work starts to the moment it ends. The UML specification calls it an execution specification and draws it as a thin grey or white rectangle covering the lifeline. You can fill the bars with a colour to make them stand out.

Every participant can have activation bars. Now extend the flow. While the enrolment service is active, it needs information about the student before it can enrol them: is this student authorised at all, and are they allowed to take this particular course? So it calls a third participant, a repository. The first note mentioned one in passing as a class whose only job is talking to the database; this is the place to look at it properly. A **repository** sits close to the database layer and fetches or stores records of one kind, here students, so the rest of the code never has to know how they are stored. It calls the repository's `findById` method, passing the student ID, and the repository works for a while and hands the student's record back.

```mermaid
---
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    autonumber
    box rgba(75,85,99,0.45) Caller
        actor S as Student
        participant CP as CollegePortal
    end
    box rgba(47,110,166,0.45) Enrolment
        participant ES as EnrollmentService
        participant SR as StudentRepository
    end
    S->>+CP: click Enroll
    CP->>+ES: enroll(studentId, courseId)
    ES->>+SR: findById(studentId)
    SR-->>-ES: Student
    ES-->>-CP: Enrollment
    CP-->>-S: display confirmation
```

Read the bars against the steps. The portal becomes active at step 1 and stays active until step 6, because it is waiting on a synchronous call the whole time. The enrolment service is active from step 2 to step 5. The repository is active only from step 3 to step 4, the time it spends on `findById`. The bars nest: each one sits inside the bar of the participant that called it, which is how a synchronous call chain looks. The lifelines, by contrast, all run from top to bottom, because all four participants exist for the whole flow.

```java
// src/sequence/lifecycle/StudentRepository.java
package sequence.lifecycle;

import java.util.HashMap;
import java.util.Map;

public class StudentRepository {
    private final Map<Long, Student> students = new HashMap<>();

    public void add(Student student) {
        students.put(student.getId(), student);
    }

    public Student findById(long studentId) {
        return students.get(studentId);
    }
}
```

```java
// src/sequence/lifecycle/Student.java
package sequence.lifecycle;

public class Student {
    private final long id;
    private final String name;

    public Student(long id, String name) {
        this.id = id;
        this.name = name;
    }

    public long getId() {
        return id;
    }

    public String getName() {
        return name;
    }
}
```

This repository keeps its students in a `HashMap` rather than a real database, which is enough to run the flow.

| | Lifeline | Activation bar |
|---|---|---|
| Shows | that the participant exists in the interaction | that the participant is executing something |
| Drawn as | a vertical line, often dashed, under the participant's box | a thin rectangle laid over the lifeline |
| For `CollegePortal` | the whole height: the object lives as long as the application | from the click until the confirmation is shown |

## Object creation

Sometimes a message causes a brand-new object to come into existence partway through the flow. That message is an **object creation message**, and the new object's lifeline starts at that point rather than at the top of the diagram.

The enrolment flow already contains one, hidden. The enrolment service returns an `Enrollment` object, and to return one it first has to create one. Inside its `enroll` method it calls the `Enrollment` constructor with `new`, and that constructor call is the creation message:

```java
// src/sequence/lifecycle/EnrollmentService.java
package sequence.lifecycle;

public class EnrollmentService {
    private final StudentRepository studentRepository;

    public EnrollmentService(StudentRepository studentRepository) {
        this.studentRepository = studentRepository;
    }

    public Enrollment enroll(long studentId, long courseId) {
        Student student = studentRepository.findById(studentId); // a nested call
        return new Enrollment(student, courseId);                // object creation
    }
}
```

```java
// src/sequence/lifecycle/Enrollment.java
package sequence.lifecycle;

public class Enrollment {
    private final Student student;
    private final long courseId;

    public Enrollment(Student student, long courseId) {
        this.student = student;
        this.courseId = courseId;
    }

    public Student getStudent() {
        return student;
    }

    public long getCourseId() {
        return courseId;
    }
}
```

The UML specification draws an object creation message as a **dashed line with an open arrowhead**, pointing at the new object's box, which sits level with the arrow instead of at the top:

```mermaid
---
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    box rgba(75,85,99,0.45) Caller
        participant CP as CollegePortal
    end
    box rgba(47,110,166,0.45) Enrolment
        participant ES as EnrollmentService
    end
    CP->>ES: enroll(studentId, courseId)
    create participant E as Enrollment
    ES--)E: new Enrollment(student, courseId)
    ES-->>CP: Enrollment
```

The `Enrollment` box sits outside the blue Enrolment band only because the diagramming tool cannot place a participant that is created partway through inside a band; the new object belongs to the enrolment side, because the enrolment service is what creates it.

The earlier diagrams in this folder did not show this creation, and that was deliberate. A sequence diagram never shows every internal step, only as much as the question needs. The question was what happens when the student clicks Enroll, and the creation of the `Enrollment` object is a detail inside the enrolment service. Zoom in on that service, and the constructor call becomes worth drawing.

## Object destruction

Destruction is the same idea in reverse. A message is sent, and as a result an object is destroyed: its lifetime is over. The UML specification calls this a deletion message and says it must end in a destruction, which is drawn as **a cross, an X, at the bottom of the lifeline**. Nothing happens on that lifeline after the X.

The enrolment flow has no destruction, because the `Enrollment` it creates is kept. Destruction fits a temporary object: one created for a single job and thrown away once that job is done.

```mermaid
---
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    box rgba(47,110,166,0.45) A participant and a temporary object
        participant A
        participant B
    end
    A->>B: do the job
    B-->>A: done
    destroy B
    A-xB: no longer needed
    A->>A: carry on without B
```

Destroying an object means freeing the memory it occupies. Java has no statement for that. Java uses **garbage collection**: a part of the runtime, the garbage collector, finds objects that no reference points to any more and frees their memory itself. So in Java, destroying an object means removing every reference to it, and the garbage collector does the rest at a time of its own choosing.

That can be observed. A `WeakReference` is a special reference that does not keep its object alive. Its `get` method returns the object, until the garbage collector finds that nothing else references the object; at that point the collector clears the weak reference, and `get` returns `null` from then on. The program below creates an `Enrollment`, watches it through a weak reference, drops the only ordinary reference, and asks for a garbage collection:

```java
// src/sequence/lifecycle/Main.java
package sequence.lifecycle;

import java.lang.ref.WeakReference;

public class Main {
    public static void main(String[] args) {
        StudentRepository repository = new StudentRepository();
        repository.add(new Student(7, "Asha"));
        EnrollmentService service = new EnrollmentService(repository);

        Enrollment enrollment = service.enroll(7, 42);
        System.out.println("Created: " + enrollment.getStudent().getName() + " in course " + enrollment.getCourseId());

        // Destruction: drop the only reference, then see whether the object is gone
        WeakReference<Enrollment> watcher = new WeakReference<>(enrollment);
        enrollment = null;
        System.gc();   // a request to the garbage collector, not a command
        System.out.println("Collected: " + (watcher.get() == null));
    }
}
```

```text
Created: Asha in course 42
Collected: true
```

> [!info] `System.gc()` is a request, and the result above is a measurement.
> The Java documentation says calling `System.gc()` only suggests that the runtime make an effort to recycle unused objects, with no guarantee about how much it reclaims or when. On JDK 25 with its default collector, G1, the weak reference had been cleared on all three runs. Another JVM or another collector may keep it longer, so the X on a diagram marks the point where the program lets go of the object, not the moment its memory is freed.

| Activation bars, creation and destruction guarantee | They do not guarantee |
|---|---|
| The reader sees when each participant is working, not just that it exists | That the diagram shows every call: internal steps are routinely left out |
| A lifeline starting lower down means the object did not exist before that message | That a Java object marked with an X has been freed: the garbage collector decides when |
| Nothing happens on a lifeline after its X | That every reference to the object is really gone: if one survives, the Java object lives on whatever the diagram says |
