# SQL Practice — README

This README file provides a structured outline of SQL commands and examples used for learning and practice. The commands are categorized for easier navigation.

---

## 1. Database Operations

* **Create Database:** `CREATE DATABASE myDB;`
* **Use Database:** `USE myDB;`
* **Drop Database:** `DROP DATABASE myDB;`
* **Alter Database:** `ALTER DATABASE myDB READ ONLY = 1;`

---

## 2. Table Operations

* **Create Table** (`employees` example)
* **Select Data:** `SELECT * FROM employees;`
* **Rename Table:** `RENAME TABLE employees TO workers;`
* **Drop Table:** `DROP TABLE employees;`
* **Add Column / Rename Column / Modify Column / Drop Column**

---

## 3. Insert, Select, Update, Delete

* **Insert Data** into `employees`
* **Select with Conditions** (e.g., `WHERE`, `IS NULL`)
* **Update Rows**
* **Delete Rows**
* **Commit & Rollback**

---

## 4. Date & Time Functions

* `CURRENT_DATE`, `CURRENT_TIME`, `NOW()`
* Practice with `TEST` table.

---

## 5. Constraints

* **UNIQUE**
* **NOT NULL**
* **CHECK**
* **DEFAULT**
* **PRIMARY KEY & AUTO\_INCREMENT**
* **FOREIGN KEY** (+ add, drop, cascade, set null)

---

## 6. Joins

* **INNER JOIN**
* **LEFT JOIN**
* **RIGHT JOIN**
* **SELF JOIN**

---

## 7. Functions

* Aggregate Functions: `COUNT`, `MAX`, `MIN`, `AVG`, `SUM`
* String Functions: `CONCAT`

---

## 8. Operators

* **Logical:** `AND`, `OR`, `NOT`
* **Range/Set:** `BETWEEN`, `IN`
* **Wildcard:** `LIKE`

---

## 9. Sorting & Limiting

* **ORDER BY**
* **LIMIT & OFFSET**

---

## 10. Set Operations

* **UNION** & **UNION ALL**

---

## 11. Views

* **Create View**
* **Select from View**
* **Drop View**

---

## 12. Indexes

* Show & Create Indexes

---

## 13. Subqueries

* Inline subqueries with `SELECT`

---

## 14. Grouping

* **GROUP BY**
* **HAVING**
* **ROLLUP**

---

## 15. Referential Integrity

* **ON DELETE SET NULL**
* **ON DELETE CASCADE**

---

## 16. Stored Procedures

* Create, Call, Drop Procedures
* Procedures with Parameters

---

## 17. Triggers

* Create Triggers (Before Update example)
* Show Triggers

---

### Notes

* This document covers SQL basics to advanced features.
* Practice queries in **MySQL Workbench** or similar environment.
* Use `SET SQL_SAFE_UPDATES = 0;` when updates/deletes are restricted.

---

**Author:** Amjadul Alam Chowdhury
**Version:** 1.0
**Last Updated:** 2025-09-15
