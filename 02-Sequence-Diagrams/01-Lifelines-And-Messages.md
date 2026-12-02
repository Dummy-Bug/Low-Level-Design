A class diagram shows the static structure of an application: which classes exist, what each one holds and does, and how they are linked. Those links come in six kinds that fall into three families. **Is-a** is inheritance (generalization and realization), **has-a** is one class keeping an object of another in a field (association, aggregation and composition), and **uses** is one class borrowing another for a single operation (dependency). Every one of them describes what a class is or holds. None of them says **what happens**, or **in what order**, when the application is actually used. That is the gap a **sequence diagram** fills.

## A question a class diagram cannot answer

Say a college asks you to build its portal. The application is a dashboard where any student can come and enrol in subjects for their semester. A student called Asha wants to take the Low Level Design course, and from her side the whole journey is four steps:

1. Open the college portal.
2. Select a course, here Low Level Design.
3. Click the **Enroll** button.
4. Receive a confirmation that the course is enrolled.

Thinking in class diagrams, you would turn the course, the enrolment, the college and the user into separate classes and draw the relationships between them. Now an interviewer looking at that design asks a different kind of question:

> What exactly happens in the background when the user clicks the Enroll button? Can you walk me through it?

Your class diagram cannot answer that. It is a static diagram: it shows what exists, standing still, and says nothing about who calls whom once the button is clicked. Answering needs a picture of **one particular flow** through the application, step by step in time order. That picture is a sequence diagram.

Here is the sequence diagram for clicking Enroll. Read it from top to bottom, because time runs downwards: each horizontal arrow is one step, and a step lower down happens later.

```mermaid
---
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    autonumber
    box rgba(75,85,99,0.45) Outside the system
        actor S as Student
    end
    box rgba(47,110,166,0.45) The application
        participant CP as CollegePortal
        participant ES as EnrollmentService
    end
    S->>CP: click Enroll
    CP->>ES: enroll(studentId, courseId)
    ES-->>CP: Enrollment successful
    CP-->>S: display confirmation
```

1. Asha, the student, clicks **Enroll**, and her request arrives at the college portal.
2. The portal calls a method named `enroll` on the enrolment service, passing two values: the student's ID and the course's ID. For Asha, the student ID is hers and the course ID is the Low Level Design course's.
3. The enrolment service does its work in the background (it may store the enrolment in a database, for instance) and answers that the enrolment succeeded.
4. When that answer reaches the portal, the portal displays a confirmation to Asha.

That is the whole flow, kept deliberately simple. More could be added: behind the enrolment service you could draw an enrolment repository, a class whose only job is talking to the database, which actually stores the data. The diagram leaves it out because the question was about what happens on a click, and a sequence diagram shows only as much as the question needs.

> [!note] A sequence diagram shows one flow, not the whole application.
> The flow of an entire application would be enormous. Each sequence diagram picks one user journey, here clicking Enroll, and shows that journey alone. A different journey, such as dropping a course, gets its own diagram.

The rest of this note takes the diagram apart, one element at a time.

## Actors and participants

Look at which entities take part in the flow. There are three:

| Entity | Why it takes part |
|---|---|
| Student | comes to the platform and clicks Enroll |
| `CollegePortal` | receives the click and calls `enroll` on the enrolment service |
| `EnrollmentService` | performs the enrolment |

All three are **participants**: anything that takes part in the interaction, whether a person, an object, a service or an outside system. One of them is special. The student is the one who starts the whole flow, by clicking first, and the student sits outside the application rather than inside it. A participant like that is called an **actor**: **the one who initiates the request from outside**. So in this diagram the student is the actor, and the college portal and the enrolment service are the other participants. The UML specification draws an actor as a stick figure, as above, and every other participant as a box with its name.

## Lifelines

Under every participant runs a vertical line. That line is its **lifeline**, and it shows for how long the participant is present during the interaction. In the specification's words, the lifeline is a box forming its head followed by a vertical line, which may be dashed, representing the participant's lifetime.

In the enrolment diagram all three lifelines run straight from the top to the bottom. The student, the college portal and the enrolment service are all there from the moment the flow starts until it ends, so each line is unbroken. A lifeline can be shorter: an object created partway through a flow starts its line lower down, and an object destroyed before the end stops early. Both cases, and a way of showing when a participant is actually busy rather than merely present, come in a later note of this folder.

```mermaid
---
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    box rgba(47,110,166,0.45) Present for the whole flow
        actor S as Student
        participant CP as CollegePortal
        participant ES as EnrollmentService
    end
    Note over S,ES: Each vertical line is a lifeline. All three run top to bottom,<br/>because all three are present for the whole flow.
    S->>CP: click Enroll
    CP-->>S: display confirmation
```

## Messages

The arrows between lifelines are **messages**. Take the second arrow, `enroll(studentId, courseId)`. The college portal is calling a method on the enrolment service. In code, some method inside `CollegePortal` received the click, and that method in turn called the `enroll` method of an `EnrollmentService` object it holds. Whenever one participant invokes a method of another, it is sending a message, and the arrow is drawn from the caller to the participant whose method runs.

The dashed arrows going back, `Enrollment successful` and `display confirmation`, are **replies**. A message was sent, and its answer comes back along a dashed line. In general every call has a reply somewhere, because the caller usually needs to know how the call went.

So a message can stand for two kinds of thing:

| Kind | Example in the diagram | Drawn as |
|---|---|---|
| A method call | `click Enroll`, `enroll(studentId, courseId)` | a solid line with an arrowhead |
| A response | `Enrollment successful`, `display confirmation` | a dashed line with an arrowhead |

```mermaid
---
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    box rgba(47,110,166,0.45) The application
        participant CP as CollegePortal
        participant ES as EnrollmentService
    end
    CP->>ES: a call: enroll(studentId, courseId)
    ES-->>CP: a reply: Enrollment successful
```

Messages also split another way, by whether the caller waits for the reply or carries on without it. That distinction, synchronous against asynchronous, is the subject of the next note.

## Write what the reply returns

The reply's label says what came back. In the first diagram the label is `Enrollment successful`, which might mean the method returned a plain `boolean`, `true` or `false`. But `enroll` can just as well return an object of a class called `Enrollment`, recording which student enrolled in which course. In that case the reply is labelled with what was returned:

```mermaid
---
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    box rgba(75,85,99,0.45) Outside the system
        actor S as Student
    end
    box rgba(47,110,166,0.45) The application
        participant CP as CollegePortal
        participant ES as EnrollmentService
    end
    S->>CP: click Enroll
    CP->>ES: enroll(studentId, courseId)
    ES-->>CP: Enrollment
    CP-->>S: display confirmation
```

Naming the returned object helps whatever follows. If the portal goes on to use that `Enrollment` (passing it in a further message to the enrolment service, or to some other service, so the conversation continues), the reader can see where it came from. A label that only says success would leave the reader guessing what the next message is carrying.

> [!info] A reply that comes back with an answer is called a return message.
> Its label is the returned value or type, written on the dashed line, as `Enrollment` is above. The UML specification allows the dashed reply line to end in either an open or a filled arrowhead.

| A sequence diagram guarantees | It does not guarantee |
|---|---|
| The order in which the participants exchange messages for one flow | Anything about any other flow, which needs its own diagram |
| Which participant calls which method, with which arguments | How each method does its work inside, unless a further message shows it |
| Who starts the flow: the actor | The structure of the classes, their fields and their relationships, which is the class diagram's job |
