# Part 04 — Data Types and Constraints

**Target time:** 3 hours  
**Goal:** Choose the correct data types and protect your database using constraints.

---

## 1. Common PostgreSQL Data Types

A data type defines what kind of value a column can store.

| Data Type | Meaning | Example |
|---|---|---|
| INTEGER | Whole numbers | 18, 100 |
| BIGINT | Large whole numbers | 9876543210 |
| NUMERIC(p,s) | Exact decimal numbers | 10.25 |
| REAL / FLOAT | Approximate decimal numbers | 10.25 |
| VARCHAR(n) | Text with a maximum length | 'Barham' |
| TEXT | General text without a declared length limit | 'Hello World' |
| BOOLEAN | TRUE or FALSE | TRUE |
| DATE | Calendar date | '2026-12-02' |
| TIMESTAMP | Date and time without time zone | '2026-12-02 10:30:00' |
| TIMESTAMPTZ | Date and time with time zone handling | '2026-12-02 10:30:00+03' |

### NUMERIC vs FLOAT

**This is important when working with money.**

Imagine a product costs $10.25.

- NUMERIC stores exact decimal values.
- FLOAT stores approximate decimal values.

For financial amounts, prefer NUMERIC because you don't want rounding inaccuracies in money calculations.

**Remember:**

`NUMERIC(10,2)` means:
- 10 = maximum total number of digits.
- 2 = number of digits after the decimal point.

Example:

`12345678.90`

This has 10 total digits and 2 decimal places.

### VARCHAR vs TEXT

| Type | Meaning |
|---|---|
| VARCHAR(50) | Text with a maximum of 50 characters |
| TEXT | General text without a declared length limit |

**When should you use them?**

- VARCHAR(50): When you want to enforce a maximum length.
- TEXT: When you don't need to declare a maximum length.

### What is the purpose of TIMESTAMPTZ?

`TIMESTAMPTZ` stores a moment in time with time-zone-aware handling.

**Why is it useful?**

Imagine your application has users in Iraq, Germany, and the USA.

Each user may see the same event in their local time zone.

PostgreSQL handles the time-zone conversion when displaying the value.

**Important:** PostgreSQL stores the instant internally in UTC. It does not remember the original time-zone name supplied when inserting the value.

**When should you use it?**

Use TIMESTAMPTZ for:
- Account creation dates.
- Login times.
- Payment timestamps.
- Order creation times.

---

## 2. Constraints

Constraints are rules that PostgreSQL uses to protect the correctness of your data.

Think of them as security rules for your database.

### The easiest way to remember

Ask yourself these questions:

| Question | Constraint | Purpose |
|---|---|---|
| Who am I? | PRIMARY KEY | Identifies a row |
| Who am I connected to? | FOREIGN KEY | Connects tables |
| Am I duplicated? | UNIQUE | Prevents duplicate values |
| Is this required? | NOT NULL | Prevents missing values |
| Is this valid? | CHECK | Enforces a condition |
| What if no value is provided? | DEFAULT | Supplies a default value |

### Understand each constraint

**1. PRIMARY KEY**

Uniquely identifies each row in a table.

- Must be unique.
- Cannot contain NULL.
- A table has one primary key constraint (which can contain multiple columns).

**2. FOREIGN KEY**

Connects two tables by referencing a key in another table.

For example, an employee belongs to a department.

**3. UNIQUE**

Prevents duplicate values in a column or combination of columns.

Important: PostgreSQL allows multiple NULL values in a UNIQUE column by default.

**4. NOT NULL**

Makes a column require a value.

Example: Every student must have a name.

**5. CHECK**

Ensures that inserted or updated values satisfy a condition.

Example: An account balance cannot be negative.

**6. DEFAULT**

Provides a value automatically when you don't provide one.

Example: A new account starts with a balance of 0.

---

## 3. Identity Columns

Imagine creating 100 student records.

Do you want to manually write student ID numbers from 1 to 100?

No. PostgreSQL can generate them automatically.

### Understand the syntax

`INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY`

| Part | Meaning |
|---|---|
| INTEGER | Stores a whole number |
| GENERATED ALWAYS AS IDENTITY | PostgreSQL generates the number |
| PRIMARY KEY | Ensures a unique, non-NULL identity |

### Example

```sql
CREATE TABLE students (
    student_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL
);
```

When you insert a student:

```sql
INSERT INTO students (full_name)
VALUES ('Barham');
```

PostgreSQL generates the student ID automatically.

**Important:** You may also see `SERIAL` in older tutorials. Understand it, but prefer identity columns for new tables.

---

## 4. Practical Example — Creating an Accounts Table

Let's combine what we've learned.

```sql
CREATE TABLE accounts (
    account_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    owner_name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE,
    balance NUMERIC(12, 2) NOT NULL DEFAULT 0,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    CHECK (balance >= 0)
);
```

### Understand the example

| Column | Rule | Reason |
|---|---|---|
| account_id | PRIMARY KEY + IDENTITY | Automatically identifies each account |
| owner_name | NOT NULL | Every account needs an owner |
| email | UNIQUE | Prevents duplicate email addresses |
| balance | NUMERIC + DEFAULT | Stores exact money amounts; starts at 0 |
| is_active | BOOLEAN + DEFAULT | New accounts are active |
| balance | CHECK | Prevents negative balances |

Notice that we can use multiple constraints to protect our data.

---

## 5. Foreign Keys — Connecting Two Tables

Imagine a company has two tables:

- departments
- employees

Every employee can belong to a department.

First, create the departments table:

```sql
CREATE TABLE departments (
    department_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    department_name TEXT NOT NULL UNIQUE
);
```

Now create the employees table:

```sql
CREATE TABLE employees (
    employee_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    employee_name TEXT NOT NULL,
    department_id INTEGER REFERENCES departments(department_id)
);
```

### Understand Your SQL

Let's divide this into three pieces:

`department_id INTEGER REFERENCES departments(department_id)`

**1. department_id**

Column name.

We are creating a column called `department_id` inside the employees table.

**2. INTEGER**

Data type.

This column stores whole numbers, such as 1, 2, and 3.

**3. REFERENCES departments(department_id)**

Connection.

The value must match an existing `department_id` in the departments table.

Because we didn't specify NOT NULL, the column can also contain NULL.

### Remember

A FOREIGN KEY does not generate a department ID.

It checks that the referenced department already exists.

---

## 6. How to Choose a Data Type

Before creating a column, ask yourself what kind of information it will store.

| Situation | Recommended Type |
|---|---|
| Student age | INTEGER |
| Large number | BIGINT |
| Product price | NUMERIC |
| Student name | VARCHAR or TEXT |
| Description | TEXT |
| Is account active? | BOOLEAN |
| Birth date | DATE |
| Account creation time | TIMESTAMPTZ |

Choose the data type based on the kind of value, not just how the value looks.

---

## 7. Practice — Real Database Thinking

Imagine you are creating a products table.

You need:

1. A product ID generated automatically.
2. A product name that cannot be NULL.
3. A price that must not be negative.
4. A unique SKU for each product.
5. A category connected to another table.

Think about which data types and constraints you would use.

---

## 8. Final Checklist

- [ ] I understand INTEGER and BIGINT.
- [ ] I understand NUMERIC vs FLOAT.
- [ ] I know when to use VARCHAR vs TEXT.
- [ ] I understand TIMESTAMP vs TIMESTAMPTZ.
- [ ] I understand PRIMARY KEY and FOREIGN KEY.
- [ ] I understand UNIQUE and how it handles NULL.
- [ ] I understand NOT NULL, CHECK, and DEFAULT.
- [ ] I understand GENERATED ALWAYS AS IDENTITY.
- [ ] I can connect two tables using REFERENCES.
- [ ] I can choose suitable data types and constraints for a real project.

---

**The most important idea:**

Data types decide what kind of data a column stores.

Constraints decide what rules that data must follow.

Together, they help PostgreSQL protect the correctness of your database.
