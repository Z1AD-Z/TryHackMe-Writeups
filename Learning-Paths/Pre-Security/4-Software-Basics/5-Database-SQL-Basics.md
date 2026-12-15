# Database & SQL Basics

Learner notes from my TryHackMe journey covering structured data storage with databases, tables, rows, and columns, and writing foundational SQL queries using a café scenario.

---

## 1. Overview

In this room, I explored how **databases** store persistent, structured information and how **SQL** (Structured Query Language) lets users retrieve, filter, and sort records quickly—illustrated through a café tracking orders (`drink`, `price`, `time`, `id`) and a `Menu` (`drink`, `price`).

### Learning Objectives

By completing this room, I learned how to:

* Understand what data is and why organized storage matters.
* Explain what a database is and why it scales better than manual or flat notes.
* Understand what SQL is and how queries retrieve information without altering stored data.
* Identify tables, rows, and columns in a database.
* Write basic SQL queries using `SELECT`, `FROM`, `WHERE`, and `ORDER BY`.

---

## 2. Understanding Tables, Rows, and Columns

* **Database:** An organized system for storing data so it persists and can be searched, counted, and sorted rapidly compared to a paper notebook.
* **Table:** Organizes data into rows and columns (similar to a spreadsheet), such as `Orders (id, drink, price, time)` and `Menu (drink, price)`.
* **Column:** A field/category across the table representing one type of information (for example, `drink` or `price`).
* **Row:** A single complete record across the table (for example, one café order). Adding or removing a single row affects only that record while leaving the rest of the table intact.
* **Query:** A question asked to a database using SQL to display requested information without modifying the underlying data.

---

## 3. Writing Your First SQL Query

Working against the `Orders` (`id`, `drink`, `price`, `time`) and `Menu` (`drink`, `price`) tables, the core clauses covered are:

| Clause | Purpose | Example |
|---|---|---|
| `SELECT` | Choose which columns (`*` for all) to display | `SELECT drink, price FROM Orders;` |
| `FROM` | Specify which table to query | `SELECT * FROM Orders;` |
| `WHERE` | Filter rows matching a condition | `SELECT * FROM Orders WHERE drink = 'Coffee';` |
| `ORDER BY` | Sort results (ascending by default; `DESC` for highest to lowest) | `SELECT * FROM Orders ORDER BY price DESC;` |

### Step-by-Step Queries

1. **Select all columns from `Orders`:**

```sql
SELECT * FROM Orders;
```

2. **Select specific columns (`drink` and `price`):**

```sql
SELECT drink, price FROM Orders;
```

3. **Filter rows with `WHERE` (or inspect `Menu` to check available drink names):**

```sql
SELECT * FROM Menu;
SELECT * FROM Orders WHERE drink = 'Coffee';
```

4. **Sort rows with `ORDER BY` (ascending default vs. descending with `DESC`):**

```sql
SELECT * FROM Orders ORDER BY price;
SELECT * FROM Orders ORDER BY price DESC;
```

5. **Combine `WHERE` filtering and `ORDER BY` sorting:**

```sql
SELECT * FROM Orders WHERE drink = 'Coffee' ORDER BY price DESC;
```

---

## 4. Conclusion & Security Reflection

Structured tables and SQL make retrieving and analyzing records fast and reliable. From a security perspective, unauthorized modification or deletion of records (such as altering or removing café orders without permission) threatens **data integrity**—highlighting why access controls and proper permissions around databases matter.

**Learn. Practice. Document.**