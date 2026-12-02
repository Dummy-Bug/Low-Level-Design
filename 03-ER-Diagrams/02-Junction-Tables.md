The previous note mapped a class to a table: each object becomes a row, each field a column, and a primary key, unique and never null, identifies every row. That works as long as every field holds one value. A student, though, takes several courses, and a field that holds a list breaks the mapping.

## A list does not fit in a column

In the class diagram, a student has courses: a plain association, drawn with a `1` at the student end and a `*` (many) at the course end. It is not aggregation or composition, because a student is not a container that courses are parts of; the two are simply linked. In Java that is simply a list field:

```java
// src/er/mapping/Student.java
package er.mapping;

import java.util.ArrayList;
import java.util.List;

public class Student {
    private final long studentId;
    private final String name;
    private final List<Course> courseList = new ArrayList<>();

    public Student(long studentId, String name) {
        this.studentId = studentId;
        this.name = name;
    }

    public void enroll(Course course) {
        courseList.add(course);
    }

    public List<Course> getCourseList() {
        return courseList;
    }
}
```

```java
// src/er/mapping/Course.java
package er.mapping;

public class Course {
    private final long courseId;
    private final String title;
    private final int capacity;

    public Course(long courseId, String title, int capacity) {
        this.courseId = courseId;
        this.title = title;
        this.capacity = capacity;
    }

    public String getTitle() {
        return title;
    }
}
```

```java
// src/er/mapping/Main.java
package er.mapping;

public class Main {
    public static void main(String[] args) {
        Course java = new Course(201, "Java", 45);
        Course lld = new Course(202, "Low Level Design", 50);

        Student asha = new Student(101, "Asha");
        asha.enroll(java);
        asha.enroll(lld);

        // In Java, a list inside one object is no problem at all
        for (Course course : asha.getCourseList()) {
            System.out.println("Asha takes " + course.getTitle());
        }
    }
}
```

```text
Asha takes Java
Asha takes Low Level Design
```

Now map that class to a table the way the previous note did. The list field needs a column, so the `student` table gains a `course_list` column, and Asha's row has to hold two courses in one cell. The only way to do that is to join them with a separator, `Java,LLD` (a comma here, though a pipe or a colon would do as well).

It can be done. Then try asking the database which students take a given course:

```sql
-- sql/02-list-in-a-column.sql
CREATE TABLE student_with_list (
    student_id BIGINT PRIMARY KEY,
    name VARCHAR(100),
    course_list VARCHAR(255)
);

INSERT INTO student_with_list VALUES (101, 'Asha', 'Java,LLD');
INSERT INTO student_with_list VALUES (102, 'Ravi', 'JavaScript');

SELECT name FROM student_with_list WHERE course_list = 'LLD';
SELECT name FROM student_with_list WHERE course_list LIKE '%Java%';
SELECT name FROM student_with_list WHERE FIND_IN_SET('Java', course_list) > 0;
```

```text
SELECT name FROM student_with_list WHERE course_list = 'LLD'
Empty set (0.00 sec)

SELECT name FROM student_with_list WHERE course_list LIKE '%Java%'
+------+
| name |
+------+
| Asha |
| Ravi |
+------+

SELECT name FROM student_with_list WHERE FIND_IN_SET('Java', course_list) > 0
+------+
| name |
+------+
| Asha |
+------+
```

Three attempts at one question:

| Query | Result | Why |
|---|---|---|
| `course_list = 'LLD'` | nobody, though Asha takes LLD | the cell holds `Java,LLD`, which is not equal to `LLD` |
| `course_list LIKE '%Java%'` (contains the text Java) | Asha and Ravi, though Ravi takes JavaScript, not Java | it matches the letters, not the course |
| `FIND_IN_SET('Java', course_list)` | Asha, correctly | a MySQL function that splits the cell on commas and searches the pieces |

Only the third is right, and it still has to open every row and split its text to look inside it. The column has stopped being a value the database understands and become a string the query has to pick apart. Rearranging tables so that every cell holds a single value is part of what database design calls **normalization**, and the next section is the normalized design.

> [!failure] A list stored in one column breaks the simplest question.
> Asking which students take Java returned nobody, then the wrong student, and only a database-specific function got it right, by scanning the text of every row.

## The junction table

Keep the `student` and `course` tables exactly as the previous note made them, with no list column anywhere, and add a **third table** whose only job is to record which student takes which course. Each enrolment, one student in one course, becomes one row:

| Column | Holds |
|---|---|
| `enrollment_id` | the primary key, identifying this enrolment |
| `student_id` | a value copied from the `student` table's primary key |
| `course_id` | a value copied from the `course` table's primary key |

A column that holds another table's primary key, so that each value points at one row over there, is called a **foreign key**, marked **FK**. `enrollment` has two: `student_id` points into `student`, and `course_id` points into `course`.

Asha's two courses, which the list column crammed into one cell, now become two rows: 301 says student 101 takes course 201, and 302 says student 101 takes course 202. Ravi taking Java is row 303.

```sql
-- sql/02-junction-table.sql
CREATE TABLE enrollment (
    enrollment_id BIGINT PRIMARY KEY,
    student_id BIGINT,
    course_id BIGINT,
    FOREIGN KEY (student_id) REFERENCES student(student_id),
    FOREIGN KEY (course_id) REFERENCES course(course_id)
);

INSERT INTO enrollment VALUES (301, 101, 201);
INSERT INTO enrollment VALUES (302, 101, 202);
INSERT INTO enrollment VALUES (303, 102, 201);
SELECT * FROM enrollment;

SELECT s.name
FROM enrollment e
JOIN student s ON s.student_id = e.student_id
JOIN course c ON c.course_id = e.course_id
WHERE c.title = 'Java';

INSERT INTO enrollment VALUES (304, 999, 201);
```

```text
+---------------+------------+-----------+
| enrollment_id | student_id | course_id |
+---------------+------------+-----------+
|           301 |        101 |       201 |
|           302 |        101 |       202 |
|           303 |        102 |       201 |
+---------------+------------+-----------+

+------+
| name |
+------+
| Asha |
| Ravi |
+------+

ERROR 1452 (23000) at line 20: Cannot add or update a child row: a foreign key constraint fails (`college_db`.`enrollment`, CONSTRAINT `enrollment_ibfk_1` FOREIGN KEY (`student_id`) REFERENCES `student` (`student_id`))
```

The question that defeated the list column is now an ordinary query. `JOIN` combines rows from two tables wherever the named columns match, so the query walks from each enrolment to its student and its course and keeps the rows where the course is Java: Asha and Ravi, exactly. And the last insert, an enrolment for a student 999 who does not exist, is refused: the foreign key will not point at a row that is not there.

Look at which columns repeat. `enrollment_id` never does; it is the primary key. `student_id` repeats, because Asha appears in 301 and 302: one student, many enrolments. `course_id` repeats too, because Java appears in 301 and 303. That second repeat is what makes this more than one-to-many. A course is not limited to one student; it has many, just as a student has many courses. Student and course are **many-to-many**, and a third table like this one, built to hold a many-to-many relationship, is called a **junction table** (also a mapping or associative table).

> [!tip] Name the junction table after a class if there is one.
> This table is called `enrollment` because the program might well have an `Enrollment` class to map to it. Without such a class, the convention is to name it after the two tables it joins, such as `student_course_mapping`. The class diagram does not need an `Enrollment` class at all: `Student` can keep its `List<Course>`. The junction table exists for the database's sake, so that every cell holds one value.

## Drawing the relationships

In the ER diagram there is now no line between `STUDENT` and `COURSE`. Neither table holds anything of the other. The relationships run through `ENROLLMENT`:

- **One student has many enrolments**, because 101 can appear in `enrollment` many times.
- **One course has many enrolments**, because 201 can appear many times too.
- Each enrolment belongs to exactly one student and exactly one course.

Many splits in two: **one or more** (at least one) and **zero or more** (possibly none). Zero or more fits both here: a newly registered student may not have enrolled in anything yet, and a new course may have nobody in it yet.

ER diagrams usually draw these counts with **crow's foot notation**, named after the three-pronged mark for many. Each end of a line carries two marks: the outer one says the maximum (one or many), the inner one the minimum (zero or one).

| Mark at the end of the line | Mermaid syntax | Means |
|---|---|---|
| two bars | <code>&#124;&#124;</code> | exactly one |
| a circle and a bar | <code>o&#124;</code> | zero or one |
| a circle and a crow's foot | `o{` | zero or more |
| a bar and a crow's foot | <code>&#124;{</code> | one or more |

```mermaid
erDiagram
    STUDENT ||--o{ ENROLLMENT : "has"
    COURSE ||--o{ ENROLLMENT : "has"
    STUDENT {
        BIGINT student_id PK
        VARCHAR name
        VARCHAR email
    }
    ENROLLMENT {
        BIGINT enrollment_id PK
        BIGINT student_id FK
        BIGINT course_id FK
    }
    COURSE {
        BIGINT course_id PK
        VARCHAR title
        INT capacity
    }
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:2px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:2px,color:#fff
    class STUDENT,COURSE mech
    class ENROLLMENT step
```

Read each line from the entity to the far end. At `ENROLLMENT`, the circle and crow's foot say each student has zero or more enrolments. At `STUDENT`, the two bars say each enrolment belongs to exactly one student. The `COURSE` line reads the same way.

In a quick design sketch, these marks are often replaced by a plain straight line with `1` at one end and `*` at the other, the way a class diagram writes multiplicity. That carries the point, and it is acceptable when the goal is to explain a design rather than to produce a formal diagram. Diagramming tools ship ready-made crow's foot symbols, so in a tool the exact marks cost nothing.

> [!note] ER diagrams are not part of UML.
> They are usually learned alongside UML's class and sequence diagrams, but they have their own notation, crow's foot among others, rather than UML's.

| A junction table guarantees | It does not guarantee |
|---|---|
| Every cell holds one value, so finding the students on a course is a plain `JOIN` | That a student cannot be enrolled twice in the same course: nothing here stops a second row 101, 201 unless a constraint is added for it |
| A foreign key cannot point at a student or course that does not exist | That a foreign key is filled in at all: whether it may be empty is the subject of the next note |
