The previous note showed that a foreign key, left to itself, may be empty and may repeat, and that `NOT NULL` and `UNIQUE` are what forbid either. Those two words are how a table expresses **cardinality**: how many rows on one side of a relationship relate to how many on the other. There are three cardinalities, one-to-one, one-to-many and many-to-many, and each comes out differently in the tables.

## One-to-one: a student and their profile

A student has a profile, and only one. In Java that is a single field, an association to one object:

```java
// src/er/cardinality/Student.java
package er.cardinality;

public class Student {
    private final String name;
    private Profile profile;   // one-to-one: at most one profile, possibly none yet

    public Student(String name) {
        this.name = name;
    }

    public void setProfile(Profile profile) {
        this.profile = profile;
    }

    public Profile getProfile() {
        return profile;
    }
}
```

```java
// src/er/cardinality/Profile.java
package er.cardinality;

public class Profile {
    private final String bio;

    public Profile(String bio) {
        this.bio = bio;
    }

    public String getBio() {
        return bio;
    }
}
```

Is it exactly one profile, though? Think of a student who has just registered and not yet filled in a profile. That student has none. So one student has **zero or one** profile, while every profile that exists belongs to **exactly one** student. Both sides still count as one-to-one; the zero only says the profile is optional.

In the tables, `profile` gets the foreign key, `student_id`, and that column must be both `NOT NULL` and `UNIQUE`:

- `NOT NULL`, because a profile has to belong to someone.
- `UNIQUE`, because if 101 could appear in two rows, Asha would have two profiles, and the relationship would be one-to-many.

```sql
-- sql/04-one-to-one-and-one-to-many.sql
CREATE TABLE profile (
    profile_id BIGINT PRIMARY KEY,
    student_id BIGINT NOT NULL UNIQUE,
    bio VARCHAR(255),
    FOREIGN KEY (student_id) REFERENCES student(student_id)
);

INSERT INTO profile VALUES (3001, 101, 'Backend developer');
INSERT INTO profile VALUES (3002, 101, 'A second profile for Asha');
INSERT INTO profile VALUES (3003, NULL, 'A profile for nobody');
SELECT * FROM profile;

CREATE TABLE instructor (
    instructor_id BIGINT PRIMARY KEY,
    name VARCHAR(100)
);

CREATE TABLE taught_course (
    course_id BIGINT PRIMARY KEY,
    title VARCHAR(100),
    capacity INT,
    instructor_id BIGINT NOT NULL,
    FOREIGN KEY (instructor_id) REFERENCES instructor(instructor_id)
);

INSERT INTO instructor VALUES (501, 'Instructor A');
INSERT INTO instructor VALUES (502, 'Instructor B');
INSERT INTO taught_course VALUES (201, 'Java', 45, 501);
INSERT INTO taught_course VALUES (202, 'Low Level Design', 50, 501);
INSERT INTO taught_course VALUES (203, 'Generative AI', 40, NULL);
SELECT * FROM taught_course;
```

The profile half of the run:

```text
ERROR 1062 (23000) at line 9: Duplicate entry '101' for key 'profile.student_id'
ERROR 1048 (23000) at line 10: Column 'student_id' cannot be null
+------------+------------+-------------------+
| profile_id | student_id | bio               |
+------------+------------+-------------------+
|       3001 |        101 | Backend developer |
+------------+------------+-------------------+
```

The second profile for Asha was refused by `UNIQUE`, and the profile for nobody by `NOT NULL`. One row survives: Asha's single profile.

In crow's foot notation the line has two bars at the student end (each profile belongs to exactly one student) and a circle with a bar at the profile end (a student has zero or one profile):

```mermaid
erDiagram
    STUDENT ||--o| PROFILE : "has"
    STUDENT {
        BIGINT student_id PK
        VARCHAR name
    }
    PROFILE {
        BIGINT profile_id PK
        BIGINT student_id FK,UK "NOT NULL UNIQUE"
        VARCHAR bio
    }
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:2px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:2px,color:#fff
    class STUDENT mech
    class PROFILE good
```

## One-to-many: an instructor and their courses

An instructor can teach several courses, say Java, Spring Boot and Low Level Design. But each course is taught by exactly one instructor: if one instructor teaches Low Level Design, no other instructor teaches it. That last rule is what makes this one-to-many rather than many-to-many. In Java the instructor holds a list:

```java
// src/er/cardinality/Instructor.java
package er.cardinality;

import java.util.ArrayList;
import java.util.List;

public class Instructor {
    private final String name;
    private final List<Course> courses = new ArrayList<>();   // one-to-many

    public Instructor(String name) {
        this.name = name;
    }

    public void teach(Course course) {
        courses.add(course);
    }

    public List<Course> getCourses() {
        return courses;
    }
}
```

```java
// src/er/cardinality/Course.java
package er.cardinality;

public class Course {
    private final String title;

    public Course(String title) {
        this.title = title;
    }

    public String getTitle() {
        return title;
    }
}
```

In the tables, the list does not go into `instructor`; a list in a column is exactly what the junction table note ruled out. It goes the other way: each course row records its one instructor, in a foreign key `instructor_id`. That column is `NOT NULL`, since every course must have an instructor, but **not** `UNIQUE`, since one instructor's ID appears on every course they teach. In the script above, that course table is called `taught_course` rather than `course` only because this runs in the same `college_db` database as the earlier notes, where a `course` table already exists and the junction table's foreign key points at it; a separate table keeps this example from disturbing that one. In a real design there would be one `course` table, and `instructor_id` would simply be one more column in it. The instructor half of the run:

```text
ERROR 1048 (23000) at line 30: Column 'instructor_id' cannot be null
+-----------+------------------+----------+---------------+
| course_id | title            | capacity | instructor_id |
+-----------+------------------+----------+---------------+
|       201 | Java             |       45 |           501 |
|       202 | Low Level Design |       50 |           501 |
+-----------+------------------+----------+---------------+
```

Instructor 501 appears twice, which is allowed, and the course with no instructor was refused. Instructor 502 teaches nothing yet, which is also allowed.

```mermaid
erDiagram
    INSTRUCTOR ||--o{ TAUGHT_COURSE : "teaches"
    INSTRUCTOR {
        BIGINT instructor_id PK
        VARCHAR name
    }
    TAUGHT_COURSE {
        BIGINT course_id PK
        VARCHAR title
        INT capacity
        BIGINT instructor_id FK "NOT NULL"
    }
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:2px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:2px,color:#fff
    class INSTRUCTOR mech
    class TAUGHT_COURSE good
```

Read the two ends carefully, because the circle is easy to put on the wrong side. The circle and crow's foot at the **course** end say an instructor teaches zero or more courses, which is instructor 502. The two bars at the **instructor** end say every course has exactly one instructor, which is why `instructor_id` is `NOT NULL`.

> [!question] What if a course could exist before anyone is assigned to teach it?
> Then the instructor end changes from exactly one to zero or one, drawn with a circle and a bar, and `instructor_id` drops its `NOT NULL` so the column may be empty. The rule moves from the diagram into the table in both cases: the mark at the instructor end and the nullability of `instructor_id` must agree.

```java
// src/er/cardinality/Main.java
package er.cardinality;

public class Main {
    public static void main(String[] args) {
        Student asha = new Student("Asha");
        Student ravi = new Student("Ravi");
        asha.setProfile(new Profile("Backend developer"));
        System.out.println("Asha's profile: " + asha.getProfile().getBio());
        System.out.println("Ravi's profile: " + ravi.getProfile());

        Instructor a = new Instructor("Instructor A");
        Instructor b = new Instructor("Instructor B");
        a.teach(new Course("Java"));
        a.teach(new Course("Low Level Design"));
        System.out.println("Instructor A teaches " + a.getCourses().size() + " courses");
        System.out.println("Instructor B teaches " + b.getCourses().size() + " courses");
    }
}
```

```text
Asha's profile: Backend developer
Ravi's profile: null
Instructor A teaches 2 courses
Instructor B teaches 0 courses
```

The objects show the same optional ends as the tables: Ravi has no profile yet, and Instructor B teaches no courses yet.

## Many-to-many: drawn directly, built with a junction table

The third cardinality is the one the junction table note already built: a student takes many courses and a course has many students. In the tables it needs the third table, `enrollment`, which turns one many-to-many relationship into two one-to-many relationships, student to enrolment and course to enrolment, with no direct link left between student and course.

An ER diagram does not have to show the junction table, though. It can draw the many-to-many relationship directly, with a crow's foot at both ends:

```mermaid
erDiagram
    STUDENT }o--o{ COURSE : "enrols in"
    STUDENT {
        BIGINT student_id PK
        VARCHAR name
    }
    COURSE {
        BIGINT course_id PK
        VARCHAR title
    }
```

Drawing it directly is often clearer early in a design. It matches the Java objects, which may well have no `Enrollment` class, and it does not load the reader with a table that exists only to store the relationship. Including the junction table instead shows the real database layout. Either is acceptable in a diagram. But once the actual tables are created, the junction table is not optional: a many-to-many relationship cannot be stored in two tables without putting a list in a cell.

| Cardinality | Where the link lives in the tables | The foreign key column |
|---|---|---|
| One-to-one | a foreign key in one of the two tables, here `profile.student_id` | `NOT NULL UNIQUE` |
| One-to-many | a foreign key on the many side, here `taught_course.instructor_id` | `NOT NULL`, not unique |
| Many-to-many | a junction table holding a foreign key to each side | two foreign keys, each repeating |

```mermaid
flowchart LR
    Q{"How many on each side?"}
    Q -->|"one and one"| OO["One-to-one<br/>foreign key<br/>NOT NULL UNIQUE"]
    Q -->|"one and many"| OM["One-to-many<br/>foreign key on the many side<br/>NOT NULL"]
    Q -->|"many and many"| MM["Many-to-many<br/>junction table<br/>with two foreign keys"]
    classDef actor fill:#2d333b,stroke:#4b5563,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:1.5px,color:#fff
    class Q actor
    class OO,OM good
    class MM step
```

| Cardinality in the tables guarantees | It does not guarantee |
|---|---|
| With `NOT NULL UNIQUE`, no student ever gets a second profile | That the profile exists: zero profiles is allowed, and nothing forces a student to create one |
| With `NOT NULL`, no course ever lacks an instructor | That an instructor teaches anything: zero courses is allowed |
| The junction table holds any number of enrolments on both sides | That a student is not enrolled twice in the same course, unless a unique constraint covers the pair |

## Going further: from requirements to an ER diagram

A system's ER diagram is usually designed in a fixed order: list what the system must store and the rules it must enforce (students enrol in courses, a student takes several, a course has several students); pick out the entities (student, course, enrolment); list each entity's attributes; choose a primary key for each; decide every relationship's cardinality; then turn each relationship into foreign keys or a junction table, as above.

Database design also distinguishes three levels of detail. A **conceptual** model shows only the main entities and how they relate. A **logical** model adds attributes, identifiers and every relationship. A **physical** model is the actual tables, columns, SQL types and constraints: the `CREATE TABLE` statements of these notes. The diagrams in this folder sit between logical and physical, since they carry SQL types and key markers.
