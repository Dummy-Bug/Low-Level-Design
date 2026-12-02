The previous note established that a message is one participant calling a method of another, drawn as a solid arrow, and that the answer comes back as a dashed reply. Messages divide further by one question: does the caller stop and wait for that reply, or carry on without it? A caller that waits sends a **synchronous** message. A caller that carries on sends an **asynchronous** one.

## Synchronous: the caller waits

Go back to the enrolment flow: the student clicks **Enroll**, the college portal calls `enroll` on the enrolment service, and the confirmation is shown when the reply arrives. In code, the portal holds an `EnrollmentService` in a field (an association, a has-a link) and has a method that runs when the button is clicked. That method receives the student's ID and the course's ID as `long` values, calls `enroll`, and stores what comes back in a variable of type `Enrollment`. It also times the call, so that the wait can be measured, and for that it uses a small helper class:

```java
// src/sequence/messages/Delay.java
package sequence.messages;

public class Delay {
    // Stands in for real work: a database write, a network call
    public static void of(long millis) {
        try {
            Thread.sleep(millis);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    public static long roundDown(long millis) {
        return millis / 100 * 100;
    }
}
```

`Delay` only exists to make the example measurable. `Delay.of(200)` pauses for 200 milliseconds to stand in for real work, and `roundDown` trims a measured time to the hundred below it, so a run that took 213 ms prints as 200.

The portal itself:

```java
// src/sequence/messages/CollegePortal.java
package sequence.messages;

public class CollegePortal {
    private final EnrollmentService es;

    public CollegePortal(EnrollmentService es) {
        this.es = es;
    }

    public void enroll(long studentId, long courseId) {
        long start = System.currentTimeMillis();
        Enrollment enrollment = es.enroll(studentId, courseId); // synchronous: waits here
        long waited = System.currentTimeMillis() - start;
        System.out.println("Portal: student " + enrollment.getStudentId() + " enrolled in course "
                + enrollment.getCourseId() + ", confirmation shown after " + Delay.roundDown(waited) + " ms");
    }
}
```

The line after `es.enroll(...)` cannot run until `enroll` has returned an `Enrollment`. Until then the portal is stuck on that one line. That is what makes the message synchronous: **the caller cannot move past the call until the reply comes back.** All the time the enrolment service spends processing the message (checking the request, perhaps storing the enrolment in a database) is time the portal spends waiting, and the measured wait is printed at the end of the program below.

```java
// src/sequence/messages/Enrollment.java
package sequence.messages;

public class Enrollment {
    private final long studentId;
    private final long courseId;

    public Enrollment(long studentId, long courseId) {
        this.studentId = studentId;
        this.courseId = courseId;
    }

    public long getStudentId() {
        return studentId;
    }

    public long getCourseId() {
        return courseId;
    }
}
```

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
    box rgba(47,110,166,0.45) Callee
        participant ES as EnrollmentService
    end
    CP->>ES: enroll(studentId, courseId)
    Note over ES: Processing.<br/>The portal waits.
    ES-->>CP: Enrollment
```

## Asynchronous: the caller moves on

Now suppose that, besides showing the confirmation, the application should also email the student. Should the portal send that email synchronously? That would mean: the user clicks Enroll, the enrolment succeeds, then the portal asks a third service, an email notification service, to send the email, and the user's request stays open, with the user waiting, until the email has actually gone out.

No. The enrolment has already succeeded, and the email can just as well arrive later. An email, like a one-time password sent by text message, can take a while to arrive, and holding the user's request open until it does buys nothing. For a message like this the caller should fire it off and carry on, and that is an asynchronous message: **the caller sends it and does not wait for any reply.**

The usual tool for this is a **message queue** such as Kafka or RabbitMQ. One component pushes an event, a small record of something that happened, onto the queue and returns at once. Another component, the consumer, takes the event off the queue whenever it is ready and acts on it. The one who pushed never learns when that happens.

In the enrolment flow, this means the enrolment service **publishes** a `StudentEnrolled` event to an **event broker** (the component that holds the queue) and returns to the portal straight away. An **event worker** fetches the event in its own time and sends the confirmation email. If the email fails, the worker can retry; nobody upstream is waiting on it.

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
    end
    box rgba(176,138,46,0.45) Email, in the background
        participant EB as EventBroker
        participant EW as EventWorker
    end
    S->>CP: click Enroll
    CP->>ES: enroll(studentId, courseId)
    ES-)EB: publish StudentEnrolled
    ES-->>CP: Enrollment
    CP-->>S: display confirmation
    EW->>EB: take()
    EB-->>EW: StudentEnrolled
    EW->>EW: send confirmation email
```

Steps 2 and 4 are a synchronous call and its reply, exactly as before. Step 3 is the asynchronous one: the enrolment service publishes the event and gets no response, nor does it wait for one, so step 4 follows immediately. Steps 6 to 8 happen whenever the worker gets to them, possibly after Asha already has her confirmation on screen. The broker does not push the event to the worker: the worker asks for the next event with `take` (step 6), receives `StudentEnrolled` as the answer (step 7), and sends the email (step 8). If the queue is empty when the worker asks, `take` simply waits until an event arrives. In the program below the worker thread starts first, so it is already waiting inside `take` about 200 ms before the service publishes, and step 7 comes the moment step 3 publishes the event; the diagram draws the worker's steps last because that is the easiest order to follow.

Here is the same flow as running Java. The queue is Java's `BlockingQueue`, a queue whose `take` method waits until an item is available, which is enough to play the part of a broker inside one program.

```java
// src/sequence/messages/StudentEnrolled.java
package sequence.messages;

public class StudentEnrolled {
    private final long studentId;
    private final long publishedAt = System.currentTimeMillis();

    public StudentEnrolled(long studentId) {
        this.studentId = studentId;
    }

    public long getStudentId() {
        return studentId;
    }

    public long getPublishedAt() {
        return publishedAt;
    }
}
```

```java
// src/sequence/messages/EventBroker.java
package sequence.messages;

import java.util.concurrent.BlockingQueue;
import java.util.concurrent.LinkedBlockingQueue;

public class EventBroker {
    private final BlockingQueue<StudentEnrolled> queue = new  LinkedBlockingQueue<>();

    public void publish(StudentEnrolled event) {
        queue.add(event); // returns at once; nobody waits for the email
    }

    public StudentEnrolled take() throws InterruptedException {
        return queue.take();    // blocks until an event arrives
    }
}
```

```java
// src/sequence/messages/EnrollmentService.java
package sequence.messages;

public class EnrollmentService {
    private final EventBroker broker;

    public EnrollmentService(EventBroker broker) {
        this.broker = broker;
    }

    public Enrollment enroll(long studentId, long courseId) {
        Delay.of(200);     // validation and saving
        broker.publish(new StudentEnrolled(studentId)); // asynchronous: no reply awaited
        return new Enrollment(studentId, courseId);
    }
}
```

The email server below is rigged to fail the first time it is called, so the run shows a retry. Each attempt takes 500 ms.

```java
// src/sequence/messages/EmailServer.java
package sequence.messages;

public class EmailServer {
    private int calls = 0;

    public void send(long studentId) {
        Delay.of(500);
        calls++;
        if (calls == 1) {
            throw new IllegalStateException("mail server timed out"); // the first attempt fails
        }
    }
}
```

```java
// src/sequence/messages/EventWorker.java
package sequence.messages;

public class EventWorker implements Runnable {
    private static final int MAX_ATTEMPTS = 3;
    private final EventBroker broker;
    private final EmailServer emailServer;

    public EventWorker(EventBroker broker, EmailServer emailServer) {
        this.broker = broker;
        this.emailServer = emailServer;
    }

    @Override
    public void run() {
        try {
            StudentEnrolled event = broker.take();
            sendConfirmationEmail(event, 1);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    private void sendConfirmationEmail(StudentEnrolled event, int attempt) {
        try {
            emailServer.send(event.getStudentId());
            long after = System.currentTimeMillis() - event.getPublishedAt();
            System.out.println("Worker: attempt " + attempt + " emailed student " + event.getStudentId()
                    + ", " + Delay.roundDown(after) + " ms after the event was published");
        } catch (IllegalStateException e) {
            System.out.println("Worker: attempt " + attempt + " failed: " + e.getMessage());
            if (attempt < MAX_ATTEMPTS) {
                sendConfirmationEmail(event, attempt + 1);   // the self-call
            }
        }
    }
}
```

The worker runs on its own thread, a separate line of execution inside the same program, which is what lets it work while the portal carries on. `EventWorker` implements `Runnable`, Java's interface for a task a thread can execute, and its `run` method is what that thread runs. The `@Override` above `run` asks the compiler to check that this method really is the one `Runnable` requires: misspell it as `runn` and the class fails to compile with `method does not override or implement a method from a supertype`, rather than compiling into a method that no thread ever calls.

In `Main` below, `new Thread(...)` wraps the worker in a thread and `worker.start()` sets it running. **`start` does not wait for `run` to finish.** It returns at once (within a millisecond, measured against a `run` that took 500 ms), and the main thread carries on to the portal while the new thread executes `run` alongside it. When `run` returns, that thread ends. `worker.join()` at the end of `main` is the opposite of `start`: it makes the main thread wait until the worker's thread has ended, which keeps the program alive until the email is done.

Inside `run`, `broker.take()` takes the next event off the queue. **If the queue is empty, the thread waits at this line until an event arrives, without using the CPU.** Because `start` is called before the portal does anything, the worker reaches `take` first and waits there through the 200 ms of `enroll`. The moment the service publishes the event, `take` returns it and the worker calls `sendConfirmationEmail` with attempt number 1. The `try` and `catch` around those two lines are explained in their own section after the run.

```mermaid
---
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    autonumber
    box rgba(75,85,99,0.45) Main thread
        participant M as main, portal<br/>and service
    end
    box rgba(176,138,46,0.45) Shared
        participant B as EventBroker<br/>queue
    end
    box rgba(47,110,166,0.45) Worker thread
        participant W as EventWorker
    end
    M-)W: start(), returns at once
    W->>B: take()
    Note over W: waiting, no CPU used
    M->>M: enroll(7, 42), 200 ms
    M-)B: publish(StudentEnrolled)
    B-->>W: StudentEnrolled
    M->>W: join()
    W->>W: sendConfirmationEmail(event, 1)
    W-->>M: run() ends, join() returns
```

Step 1 is the asynchronous message of this note in miniature: the main thread fires `start` and carries on, so steps 2 and 3 run at the same time on two threads. Step 6 is a synchronous wait, because `join` holds the main thread until step 8.

```java
// src/sequence/messages/Main.java
package sequence.messages;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        EventBroker broker = new EventBroker();
        Thread worker = new Thread(new EventWorker(broker, new EmailServer()));
        worker.start();

        CollegePortal portal = new CollegePortal(new EnrollmentService(broker));
        portal.enroll(7, 42);

        worker.join();   // keep the program alive until the email is done
    }
}
```

```text
Portal: student 7 enrolled in course 42, confirmation shown after 200 ms
Worker: attempt 1 failed: mail server timed out
Worker: attempt 2 emailed student 7, 1000 ms after the event was published
```

The output came out the same on three runs. The portal waited 200 ms, the time of the synchronous `enroll` call, and showed the confirmation. The email took two attempts and a further 1,000 ms, and the portal waited for none of it. Had the email been sent synchronously inside `enroll`, the confirmation would have had to wait for both attempts as well: 200 + 1,000 = 1,200 ms instead of 200, and longer still with a slower mail server.

> [!failure] Sending the email synchronously ties the user to the slowest service.
> Every second the mail server takes, and every retry it needs, becomes a second the student waits for a confirmation of something that has already succeeded.

## Waiting in `take`, and being interrupted

`take` can wait forever: if no event ever arrives, the worker's thread stays inside it. So Java gives other threads a way to cancel the wait. Calling `worker.interrupt()` from another thread **interrupts** the worker. It sets a yes-or-no marker on that thread, its **interrupted flag**, and a thread waiting inside `take` wakes up at once with an `InterruptedException` instead of an event.

`InterruptedException` is a **checked exception**, one the compiler forces the code to handle, which is why `run` wraps `take` in `try` and `catch`. Without them the class does not compile:

```text
error: unreported exception InterruptedException; must be caught or declared to be thrown
```

Nor can `run` pass the exception on by declaring `throws InterruptedException`, because the `run` method of `Runnable` declares no exceptions, and a method that implements it may not add one:

```text
error: run() in EventWorker cannot implement run() in Runnable
  overridden method does not throw InterruptedException
```

Catching it is therefore the only option. `Delay.of` wraps `Thread.sleep` in the same `try` and `catch` for the same reason: `sleep` declares the same exception.

The line inside the `catch` is about the flag. **When `take` throws the exception, Java clears the interrupted flag**, so the request to stop would be forgotten the moment it was caught. `Thread.currentThread().interrupt()` sets the flag again on the worker's own thread, so any code further up that checks it can still see that somebody asked this thread to stop.

```mermaid
---
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    autonumber
    box rgba(75,85,99,0.45) Main thread
        participant M as main
    end
    box rgba(176,138,46,0.45) Shared
        participant B as EventBroker<br/>queue
    end
    box rgba(47,110,166,0.45) Worker thread
        participant W as WaitingWorker
    end
    W->>B: take(), queue empty
    Note over W: waiting
    M-)W: interrupt()
    B-->>W: InterruptedException
    Note over W: flag cleared: false
    W->>W: currentThread().interrupt()
    Note over W: flag set again: true
    W-->>M: run() returns, thread ends
```

The worker below is a cut-down `EventWorker` that prints what happens. It takes one event, then calls `take` again on the now empty queue, and the main thread interrupts it there:

```java
// src/sequence/messages/WaitingWorker.java
package sequence.messages;

public class WaitingWorker implements Runnable {
    private final EventBroker broker;

    public WaitingWorker(EventBroker broker) {
        this.broker = broker;
    }

    @Override
    public void run() {
        try {
            StudentEnrolled event = broker.take();
            System.out.println("Worker: got the event for student " + event.getStudentId());
            broker.take();   // the queue is empty again, so this waits
        } catch (InterruptedException e) {
            System.out.println("Worker: take() threw InterruptedException");
            System.out.println("Worker: interrupted flag inside the catch = "
                    + Thread.currentThread().isInterrupted());
            Thread.currentThread().interrupt();
            System.out.println("Worker: interrupted flag after interrupt() = "
                    + Thread.currentThread().isInterrupted());
        }
    }
}
```

The main method also measures how much CPU time the worker's thread uses while it waits, with `ThreadMXBean`, Java's built-in source of per-thread statistics:

```java
// src/sequence/messages/InterruptDemo.java
package sequence.messages;

import java.lang.management.ManagementFactory;
import java.lang.management.ThreadMXBean;

public class InterruptDemo {
    public static void main(String[] args) throws InterruptedException {
        ThreadMXBean threads = ManagementFactory.getThreadMXBean();
        EventBroker broker = new EventBroker();
        Thread worker = new Thread(new WaitingWorker(broker));
        worker.start();

        Delay.of(100);
        long cpuBefore = threads.getThreadCpuTime(worker.threadId());   // nanoseconds
        Delay.of(1000);
        long cpuAfter = threads.getThreadCpuTime(worker.threadId());
        System.out.println("Main: worker is " + worker.getState()
                + ", CPU used in 1 s of waiting = " + (cpuAfter - cpuBefore) / 1_000_000 + " ms");

        broker.publish(new StudentEnrolled(7));
        Delay.of(100);
        System.out.println("Main: worker is " + worker.getState());

        worker.interrupt();
        worker.join();
        System.out.println("Main: worker is " + worker.getState());
    }
}
```

```text
Main: worker is WAITING, CPU used in 1 s of waiting = 0 ms
Worker: got the event for student 7
Main: worker is WAITING
Worker: take() threw InterruptedException
Worker: interrupted flag inside the catch = false
Worker: interrupted flag after interrupt() = true
Main: worker is TERMINATED
```

The output was the same on three runs. Before the event arrives, the worker sits in the first `take` in state `WAITING`, the state Java reports for a thread paused until something happens, and in a full second of it the thread used 0 ms of CPU time. After the event it waits again in the second `take`, still `WAITING`. The interrupt wakes it with the exception, the flag reads `false` inside the `catch` and `true` after the call, and `run` then returns, so the thread ends in state `TERMINATED`.

> [!info] In the enrolment program nothing interrupts the worker, so its `catch` block never runs.
> It is there because the compiler demands it. Setting the flag again is the usual way to handle the exception in a method that is not allowed to rethrow it.

## How the arrows differ

The two kinds of message look almost identical on a diagram, and the arrowhead is the whole difference:

| Message | Line | Arrowhead | Meaning |
|---|---|---|---|
| Synchronous call | solid | filled | the caller waits for the reply |
| Asynchronous message | solid | open, a plain V | the caller does not wait |
| Reply | dashed | open or filled | the answer coming back |

The UML specification states it directly: a synchronous message has a filled arrowhead, an asynchronous message has an open arrowhead, and a reply has a dashed line with either an open or a filled arrowhead.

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
    box rgba(176,138,46,0.45) Elsewhere
        participant X as Another<br/>participant
    end
    ES->>X: synchronous: filled head
    X-->>ES: reply: dashed line
    ES-)X: asynchronous: open head
```

> [!warning] An open arrowhead on a call claims that nobody waits for it.
> Drawing `enroll` with an open arrowhead tells the reader the portal fires it and moves on, which would mean showing a confirmation before the enrolment had happened. The arrowhead is small, but it carries the whole difference between the two kinds of message.

## Self-calls

Look again at step 8 of the first asynchronous diagram, the one with the student, `send confirmation email`. The arrow leaves the worker's lifeline and comes back to the same lifeline. That is a **self-call**: a participant sending a message to itself, which in code is an object calling one of its own methods.

The worker calls itself here because it retries. If the email cannot be sent on the first attempt, for whatever reason, the worker tries a second time, then a third. An upper limit on the number of attempts is needed, a threshold, or a mail server that is down for good would keep the worker retrying forever. In the code above that limit is `MAX_ATTEMPTS = 3`, and the self-call is literal: `sendConfirmationEmail` calls `sendConfirmationEmail` with the attempt number raised by one.

```mermaid
---
config:
  sequence:
    mirrorActors: false
---
sequenceDiagram
    box rgba(176,138,46,0.45) Email, in the background
        participant EW as EventWorker
        participant MS as EmailServer
    end
    EW->>MS: send (attempt 1)
    MS-->>EW: mail server timed out
    EW->>EW: sendConfirmationEmail(attempt 2)
    EW->>MS: send (attempt 2)
    MS-->>EW: sent
```

| An asynchronous message guarantees | It does not guarantee |
|---|---|
| The sender is not blocked: the portal showed its confirmation after 200 ms while the email took another 1,000 | That the work ever happens: if all three attempts fail, the email is never sent, and the sender is never told |
| The receiver can do the work at its own pace, including retries | When the work happens, or in what order relative to the sender's next steps |
| A slow or failing receiver does not slow the sender down | That the reply the sender did receive (here `Enrollment`) says anything about the email |
