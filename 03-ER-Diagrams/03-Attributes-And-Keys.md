The previous notes built three tables: `student` and `course`, each with a primary key, and the junction table `enrollment`, whose `student_id` and `course_id` are foreign keys pointing back at them. Each column of an entity is an **attribute** of it. Attributes come in four kinds, and two of the kinds need the same trick the junction table used. After that, this note sets the two kinds of key side by side, including one property of foreign keys that is easy to get wrong.

## Four kinds of attribute

| Kind | Meaning | Example |
|---|---|---|
| Simple | one value that stands on its own | `student_id`, `name`, `email` |
| Composite | made of parts that only mean something together | a name kept as `first_name` and `last_name` |
| Multi-valued | can hold several values for one row | a student's phone numbers |
| Derived | computed from other stored data rather than entered | `current_age`, computed from the date of birth |

### Simple attributes

Every attribute so far is simple. `student_id` is enough on its own, so is `name`, so is `email`. Each is independent of the others, and no two of them combine to say something neither says alone. Most attributes in most tables are simple.

### Composite attributes

So far a student's name has been one column: the user types their whole name, and it is stored as typed. Suppose the design changes and the name is kept as two columns, `first_name` and `last_name` (often shortened to `f_name` and `l_name`). The two columns are related: together they say one thing, the person's name, and neither half means much without the other. An attribute built from parts like that is a **composite attribute**. The name is the composite; first and last name are its parts.

### Multi-valued attributes

A student can have more than one phone number. A phone number column that allows several values in one cell is a **multi-valued attribute**, and storing it as `9876543210,9123456780` in one cell runs straight into the problem the previous note found with a course list: to find whose number 9123456780 is, the database has to open every row and search the text.

The fix is the same idea as the junction table. Take the phone number column out of `student`, leaving `student_id`, `name` and `email`, and give the phone numbers a table of their own, one row per number:

```sql
-- sql/03-multivalued-and-derived.sql
CREATE TABLE student_phone_mapping (
    st_ph_id BIGINT PRIMARY KEY,
    student_id BIGINT NOT NULL,
    phone_number VARCHAR(15) UNIQUE,
    FOREIGN KEY (student_id) REFERENCES student(student_id)
);

INSERT INTO student_phone_mapping VALUES (1001, 101, '9876543210');
INSERT INTO student_phone_mapping VALUES (1002, 101, '9123456780');
SELECT * FROM student_phone_mapping;
SELECT student_id FROM student_phone_mapping WHERE phone_number = '9123456780';

CREATE TABLE student_dob (
    student_id BIGINT PRIMARY KEY,
    name VARCHAR(100),
    dob DATE
);
INSERT INTO student_dob VALUES (101, 'Asha', '1996-05-10');
INSERT INTO student_dob VALUES (102, 'Ravi', '1997-12-01');
SELECT name, dob, TIMESTAMPDIFF(YEAR, dob, '2026-11-18') AS current_age FROM student_dob;
```

```text
+----------+------------+--------------+
| st_ph_id | student_id | phone_number |
+----------+------------+--------------+
|     1001 |        101 | 9876543210   |
|     1002 |        101 | 9123456780   |
+----------+------------+--------------+

+------------+
| student_id |
+------------+
|        101 |
+------------+
```

`student_id` repeats here, because one student has two numbers. The phone number itself never repeats, since a number belongs to one person, so `UNIQUE` is declared on it. A phone number could even serve as the primary key, but it is long, so the table gets a short key of its own, `st_ph_id`. And the question that was a text search is now an exact match: number 9123456780 belongs to student 101.

The difference from `enrollment` is where the pieces came from. `enrollment` connected two existing tables, taking a foreign key from each. `student_phone_mapping` breaks one table in two: a single attribute moved out of `student` into a table of its own, with one foreign key back.

### Derived attributes

Say a student enters their date of birth, and the program stores it. Their current age is then something the database can work out whenever it is asked, so nobody needs to enter it and the `Student` object need not even hold it. An attribute computed from other stored data like this is a **derived attribute**. The second half of the script above derives `current_age` from `dob`, as of 18 November 2026:

```text
+------+------------+-------------+
| name | dob        | current_age |
+------+------------+-------------+
| Asha | 1996-05-10 |          30 |
| Ravi | 1997-12-01 |          28 |
+------+------------+-------------+
```

Asha, born in May 1996, is 30. Ravi, born in December 1997, is 28, because his birthday has not yet come round in 2026. A derived attribute can appear in the ER diagram like any other, usually with a note saying what it is derived from.

The diagram below puts this note's kinds of attribute on one `STUDENT` entity, so it draws the name split into `first_name` and `last_name`, the composite version from earlier in this note. It is the same student table with the design change applied, not a different design; every other diagram in this folder keeps the single `name` column.

```mermaid
erDiagram
    STUDENT ||--o{ STUDENT_PHONE_MAPPING : "has"
    STUDENT {
        BIGINT student_id PK
        VARCHAR first_name "part of the composite name"
        VARCHAR last_name "part of the composite name"
        VARCHAR email
        DATE dob
        INT current_age "derived from dob"
    }
    STUDENT_PHONE_MAPPING {
        BIGINT st_ph_id PK
        BIGINT student_id FK
        VARCHAR phone_number UK "one row per number"
    }
    classDef mech fill:#1f4f7a,stroke:#2f6ea6,stroke-width:2px,color:#fff
    classDef step fill:#7a5a1f,stroke:#b08a2e,stroke-width:2px,color:#fff
    class STUDENT mech
    class STUDENT_PHONE_MAPPING step
```

`UK` marks a unique key: a column that must be unique but is not the primary key.

## Primary key and foreign key

The two kinds of key do different jobs:

| | Primary key | Foreign key |
|---|---|---|
| Job | identifies each row of its own table | points at one row of another table |
| Holds | a value of its own | a copy of the other table's primary key value |
| Unique | always | only if declared `UNIQUE` |
| May be null | never | yes, unless declared `NOT NULL` |
| Example | `student.student_id` | `enrollment.student_id` |

In SQL, a foreign key is declared inside `CREATE TABLE` by naming the column and the column it points at, as `enrollment` did: `FOREIGN KEY (student_id) REFERENCES student(student_id)` reads as this table's `student_id` refers to the `student_id` column of `student`.

The last row of the comparison is the one that is easy to get wrong. Since a foreign key copies a primary key, and a primary key is never null, it is tempting to conclude that a foreign key is never null either. It is not so. A foreign key column on its own accepts NULL, and accepts the same value many times; the only thing it refuses is a value that does not exist in the other table:

```sql
-- sql/03-nullable-foreign-key.sql
CREATE TABLE note (
    note_id BIGINT PRIMARY KEY,
    student_id BIGINT,
    body VARCHAR(100),
    FOREIGN KEY (student_id) REFERENCES student(student_id)
);

INSERT INTO note VALUES (1, NULL, 'not linked to any student');
INSERT INTO note VALUES (2, 101, 'about Asha');
INSERT INTO note VALUES (3, 101, 'about Asha again');
INSERT INTO note VALUES (4, 999, 'about nobody');
SELECT * FROM note;
```

```text
ERROR 1452 (23000) at line 11: Cannot add or update a child row: a foreign key constraint fails (`college_db`.`note`, CONSTRAINT `note_ibfk_1` FOREIGN KEY (`student_id`) REFERENCES `student` (`student_id`))
+---------+------------+---------------------------+
| note_id | student_id | body                      |
+---------+------------+---------------------------+
|       1 |       NULL | not linked to any student |
|       2 |        101 | about Asha                |
|       3 |        101 | about Asha again          |
+---------+------------+---------------------------+
```

The NULL was accepted, 101 was accepted twice, and only the student who does not exist, 999, was refused. So whether a foreign key may be empty, and whether it may repeat, is not automatic. It is a design decision, written into the table with `NOT NULL` and `UNIQUE`, and the next note shows that those two words are exactly how a table says whether a relationship is one-to-one or one-to-many.

> [!warning] A foreign key alone does not mean the link is required.
> Without `NOT NULL`, a row can leave its foreign key empty and point at nothing. If every enrolment must belong to a student, the column has to say `NOT NULL`, as `student_phone_mapping` does above.

On the ER diagram, keys are marked beside the attribute: `PK` for the primary key, `FK` for a foreign key, as in the diagrams so far. In a quick sketch, an arrow labelled primary key pointing at the column does the same job.

| Keys guarantee | They do not guarantee |
|---|---|
| A primary key: no two rows share a value, and no row lacks one | That the primary key means anything outside the table: 101 is just a number |
| A foreign key: any value it holds exists in the table it points at | That it holds a value at all, or that its values are unique, unless `NOT NULL` and `UNIQUE` say so |
