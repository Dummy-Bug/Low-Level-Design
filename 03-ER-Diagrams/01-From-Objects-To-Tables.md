A Java object is made of two things: its characteristics, the data it holds in its fields, and its behaviour, the methods it offers. A program models real things as objects, so a college application has `Student` objects and `Course` objects, and a student enrols in courses such as Java, Low Level Design or Spring Boot. A class diagram describes those classes, and a sequence diagram describes how their objects talk. Neither says where the objects are kept once the program stops. That is the job of the third diagram, the **entity-relationship diagram**, or ER diagram. When a design discussion needs to show the whole database at once, every table and how they connect, the ER diagram is the one to draw.

## Objects need somewhere to live

An object exists only while the program that created it is running. Close the program and every object in memory is gone: every student who signed up, every course that was created. An application whose users log in, enrol and come back next week needs **persistent storage**, somewhere the data survives the program stopping. That somewhere is a database.

As soon as the data has to go into a database, questions appear that the class diagram never had to answer. Should students and courses go into one table, or a table each? A student holds a list of courses; how does a list go into a table? This folder works through those questions.

The databases in question are **relational databases**, such as MySQL, Oracle Database or PostgreSQL. A relational database holds data in tables: rows and columns, like a spreadsheet, with one database containing many tables. Non-relational databases such as MongoDB and Cassandra store data differently and are not covered here; most ER diagrams are drawn for relational databases, whichever one it is.

```mermaid
flowchart LR
    subgraph MEM["In memory: gone when the program stops"]
        OBJ["Student object<br/>101, Asha, asha@example.com"]
    end
    subgraph DB["In the database: survives"]
        ROW["Row in the student table<br/>101 | Asha | asha@example.com"]
    end
    OBJ -->|"saved as"| ROW
    classDef broken fill:#7a1f1f,stroke:#b03030,stroke-width:1.5px,color:#fff
    classDef good fill:#1f6f3f,stroke:#2e9c5a,stroke-width:1.5px,color:#fff
    class OBJ broken
    class ROW good
```

## A class becomes a table

Take a `Student` with three characteristics: a student ID, a name and an email. Its behaviour is left out for now, because only the data is going into the database.

The common-sense design is this: create a database for the application, here called `college_db`, and inside it a table called `student` with three columns, `student_id`, `name` and `email`. Then every `Student` object becomes one **row** of that table, with each field's value in the matching column. Create a student with ID 101, name Asha and her email, and the table gains a row `101 | Asha | asha@example.com`. Create a second, ID 102, Ravi, and a second row appears. **One row represents one student, and the whole table represents every student the application has on record.**

The mapping can be written out by hand. This `Student` can turn itself into the SQL statement that inserts its row; SQL is the language relational databases are queried in, and `INSERT INTO` adds a row:

```java
// src/er/tables/Student.java
package er.tables;

public class Student {
    private final long studentId;
    private final String name;
    private final String email;

    public Student(long studentId, String name, String email) {
        this.studentId = studentId;
        this.name = name;
        this.email = email;
    }

    // One object becomes one row: each field becomes one column value
    public String toInsertSql() {
        return "INSERT INTO student (student_id, name, email) VALUES ("
                + studentId + ", '" + name + "', '" + email + "');";
    }
}
```

```java
// src/er/tables/Main.java
package er.tables;

public class Main {
    public static void main(String[] args) {
        Student s1 = new Student(101, "Asha", "asha@example.com");
        Student s2 = new Student(102, "Ravi", "ravi@example.com");
        System.out.println(s1.toInsertSql());
        System.out.println(s2.toInsertSql());
    }
}
```

```text
INSERT INTO student (student_id, name, email) VALUES (101, 'Asha', 'asha@example.com');
INSERT INTO student (student_id, name, email) VALUES (102, 'Ravi', 'ravi@example.com');
```

The table itself also needs a blueprint, the way a class is the blueprint its objects are made from. For a table that blueprint is a `CREATE TABLE` statement, saying which columns the table has and what type each one holds. Here is the full script, run on MySQL 8.4 against `college_db`, including the two statements the Java program printed:

```sql
-- sql/01-student-and-course.sql
CREATE TABLE student (
    student_id BIGINT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(255)
);

INSERT INTO student (student_id, name, email) VALUES (101, 'Asha', 'asha@example.com');
INSERT INTO student (student_id, name, email) VALUES (102, 'Ravi', 'ravi@example.com');
SELECT * FROM student;

INSERT INTO student (student_id, name, email) VALUES (102, 'Meera', 'meera@example.com');
INSERT INTO student (student_id, name, email) VALUES (NULL, 'Kabir', 'kabir@example.com');

CREATE TABLE course (
    course_id BIGINT PRIMARY KEY,
    title VARCHAR(100),
    capacity INT
);

INSERT INTO course (course_id, title, capacity) VALUES (201, 'Java', 45);
INSERT INTO course (course_id, title, capacity) VALUES (202, 'Low Level Design', 50);
SELECT * FROM course;
```

The column types mirror the Java types. `BIGINT` is a 64-bit whole number, the same range as Java's `long`. `VARCHAR(100)` is text of up to 100 characters, playing the part of a `String`. `INT` is a 32-bit whole number, like Java's `int`. The names follow a convention too: Java writes two-word names in camel case, `studentId`, while SQL separates the words with an underscore, `student_id`.

`SELECT * FROM student` reads every column of every row back:

```text
+------------+------+------------------+
| student_id | name | email            |
+------------+------+------------------+
|        101 | Asha | asha@example.com |
|        102 | Ravi | ravi@example.com |
+------------+------+------------------+
```

| In Java | In the database |
|---|---|
| a class, `Student` | a table, `student` |
| a field, `studentId` | a column, `student_id` |
| an object, `new Student(101, "Asha", ...)` | a row, <code>101 &#124; Asha &#124; ...</code> |
| the class as blueprint for objects | `CREATE TABLE` as blueprint for rows |

## The primary key

`CREATE TABLE` said one more thing: `student_id BIGINT PRIMARY KEY`. A table needs a way to point at exactly one row. Names cannot do it, because two students can share a name. The **primary key** is the column whose value uniquely identifies each row, and the student ID is the natural choice. On a diagram it is marked **PK**.

MySQL enforces it. The script tries two bad inserts after the good ones, a second student with ID 102 and a student with no ID at all:

```text
ERROR 1062 (23000) at line 11: Duplicate entry '102' for key 'student.PRIMARY'
ERROR 1048 (23000) at line 12: Column 'student_id' cannot be null
```

Both rows were rejected, and the table still holds only Asha and Ravi. **A primary key is unique and never null**, and the database refuses any row that breaks either rule. Other columns can be given rules of their own in the same `CREATE TABLE`, such as `email VARCHAR(255) UNIQUE` so that no two students share an address; the notes that follow use exactly these rules.

## A second table, and keys that number themselves

A `Course` has a course ID, a title, and a capacity: the number of students who can enrol. A capacity of 45 means only 45 students can take that course. It becomes a table the same way, and the script above created it and added two courses:

```text
+-----------+------------------+----------+
| course_id | title            | capacity |
+-----------+------------------+----------+
|       201 | Java             |       45 |
|       202 | Low Level Design |       50 |
+-----------+------------------+----------+
```

Typing every ID by hand invites mistakes. Give two students 102 by accident and the primary key rejects the second, but better never to make the mistake. So primary keys are usually generated: MySQL's `AUTO_INCREMENT` gives each new row the next number, and the insert leaves the ID out entirely. Here the counter starts at 201 to match the IDs above:

```sql
-- sql/01-auto-increment.sql
CREATE TABLE course_auto (
    course_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(100),
    capacity INT
) AUTO_INCREMENT = 201;

INSERT INTO course_auto (title, capacity) VALUES ('Java', 45);
INSERT INTO course_auto (title, capacity) VALUES ('Low Level Design', 50);
SELECT * FROM course_auto;
```

```text
+-----------+------------------+----------+
| course_id | title            | capacity |
+-----------+------------------+----------+
|       201 | Java             |       45 |
|       202 | Low Level Design |       50 |
+-----------+------------------+----------+
```

> [!note] Table names are often plural.
> Many teams name tables `students` and `courses`, since a table holds many rows. These notes keep the singular, `student` and `course`, so that each table matches its class name exactly.

## Entities, and doing it by hand

In database terms, the thing a table stores is an **entity**: a kind of thing the application keeps data about. The `student` table represents the student entity, and each of its rows, 101, 102 and so on, is one record of that entity. The `Student` object in the program and the student entity in the database are the same idea seen from two sides.

> [!info] Object-relational mapping does this translation automatically.
> The technique of mapping objects to tables is called **object-relational mapping**, or **ORM** (a table is formally called a relation, hence the name). Java libraries such as Hibernate, which Spring Boot uses, provide it: the class is marked with the `@Entity` annotation and the library maps the class to a table, its fields to columns and its objects to rows, without hand-written `CREATE TABLE` or `INSERT` statements. ORM is not run anywhere in these notes. In a design interview no framework is used: the tables are designed and written by hand, as above.

## Drawing an entity

An ER diagram draws each entity as a box, much like a class in a class diagram: the entity's name on top, then one line per attribute (a column), with its type, its name, and a key marker where it applies.

```mermaid
erDiagram
    STUDENT {
        BIGINT student_id PK
        VARCHAR name
        VARCHAR email
    }
    COURSE {
        BIGINT course_id PK
        VARCHAR title
        INT capacity
    }
```

What the ER diagram adds over a list of tables is the lines between entities: the **relationships**, and how many rows on one side relate to how many on the other. Those are the same kinds of relationship a class diagram has, one-to-one and one-to-many among them, with one exception: there is no inheritance between tables. Connecting `STUDENT` and `COURSE` is not as simple as it looks, and the next note is about why.

| Mapping objects to tables guarantees | It does not guarantee |
|---|---|
| Every object's data can be stored as one row and read back after the program stops | That every field fits in one column: a field holding a list does not, as the next note shows |
| With a primary key, every row can be found again by a value no other row has | That the stored data is correct: the database stores whatever the program inserts, within the column types |
