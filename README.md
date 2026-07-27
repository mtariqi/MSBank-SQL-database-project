<p align="center">
  <img src="assets/banner.png" alt="MSBank Banking Database System banner" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/SQL-T--SQL%20%2F%20SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white" alt="T-SQL / SQL Server">
  <img src="https://img.shields.io/badge/Schema-18%20Tables-2D6E7E?style=flat-square" alt="Schema size">
  <img src="https://img.shields.io/badge/Views-5-4C8C4A?style=flat-square" alt="Views">
  <img src="https://img.shields.io/badge/Stored%20Procedures-5-C0392B?style=flat-square" alt="Stored procedures">
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square" alt="License: MIT">
  <img src="https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square" alt="Status">
</p>

# 🏦 MSBank — Banking Database System (SQL)

A relational database design and query project for a fictional bank,
**MSBank**, implemented in Microsoft SQL Server (T-SQL). Covers schema
design across 18 tables (accounts, customers, employees, transactions,
security, and error logging), plus 5 views and 5 stored procedures
answering real business questions.

**Author:** Md Tariqul Islam (Tariq) · Metro College of Technology, SQL Programming
**Date:** 16 August 2020

---

## 📋 Table of Contents

- [Overview](#overview)
- [Database Schema](#database-schema)
- [Business Questions & Solutions](#business-questions--solutions)
- [Sample Results](#sample-results)
- [Repository Structure](#repository-structure)
- [Reproducing the Project](#reproducing-the-project)
- [Known Issues](#known-issues)
- [Tech Stack](#tech-stack)

---

## Overview

SQL (Structured Query Language) is the standard language for
communicating with relational database management systems — used to
define schema (`CREATE`, `ALTER`, `DROP`) and to insert, update,
retrieve, and delete data (`INSERT`, `UPDATE`, `SELECT`, `DELETE`). This
project puts those fundamentals to work by designing and implementing a
full banking database in Microsoft SQL Server, then answering 10
business questions using views and stored procedures.

📄 Full write-up of schema, business questions, and script notes:
[`docs/project_brief.md`](docs/project_brief.md)

## Database Schema

**18 tables**, covering:

- **Authentication** — `UserLogins`, `UserSecurityQuestions`, `UserSecurityAnswer`, `LoginErrorLog`
- **Accounts** — `Account`, `AccountType`, `AccountStatusType`, `SavingsInterestRates`, `OverDraftLog`
- **People** — `Customer`, `Employee`
- **Transactions** — `TransactionLog`, `TransactionType`, `FailedTransactionLog`, `FailedTransactionErrorType`
- **Mapping tables** — `Login-Account`, `Customer-Account`

<p align="center">
  <img src="output/figures/00_entity_relationship_diagram.png" alt="MSBank Entity-Relationship Diagram" width="80%">
</p>

Full table definitions with data types, primary keys, and foreign keys
are in [`sql/bank_project.sql`](sql/bank_project.sql).

## Business Questions & Solutions

| # | Type | Business Question |
|---|---|---|
| 1 | View | Get all customers with a checking account from ON province |
| 2 | View | Get all customers with total account balance (incl. interest) > $5,000 |
| 3 | View | Get counts of checking and savings accounts by customer |
| 4 | View | Get a particular user's login and password using AccountID |
| 5 | View | Get all customers' overdraft amounts |
| 6 | Stored Procedure | Add `"User_"` as a prefix to everyone's login (username) |
| 7 | Stored Procedure | Accept an AccountID parameter, return the customer's full name |
| 8 | Stored Procedure | Return error logs inserted in the last 24 hours |
| 9 | Stored Procedure | Accept a deposit amount, update `CurrentBalance` for that account |
| 10 | Stored Procedure | Accept a withdrawal amount, update `CurrentBalance` for that account |

Full T-SQL and explanations for every question are in
[`docs/project_brief.md`](docs/project_brief.md) and
[`sql/bank_project.sql`](sql/bank_project.sql).

## Sample Results

Three of the queries above, shown with sample output:

| Query | Result |
|---|---|
| Login/password lookup by AccountID | `output/figures/01_query_result_login_password_view.png` |
| Checking accounts from ON province | `output/figures/02_query_result_checking_account_on_view.png` |
| Username prefix stored procedure | `output/figures/03_query_result_username_prefix_procedure.png` |

## Repository Structure

```
bank-sql-project/
├── README.md                          <- you are here
├── LICENSE
├── sql/
│   └── bank_project.sql               <- full schema, data, views & stored procedures
├── docs/
│   ├── project_brief.md               <- schema, business questions & script notes
│   └── presentation/
│       └── Bank_Project_Presentation.pptx
└── output/
    └── figures/
        ├── 00_entity_relationship_diagram.png
        ├── 01_query_result_login_password_view.png
        ├── 02_query_result_checking_account_on_view.png
        └── 03_query_result_username_prefix_procedure.png
```

## Reproducing the Project

1. Open [`sql/bank_project.sql`](sql/bank_project.sql) in SQL Server
   Management Studio (SSMS) or Azure Data Studio.
2. The script creates its own database (`CREATE DATABASE MSBank`), so
   just make sure you're connected to a SQL Server instance with
   permission to create databases.
3. **Before running top-to-bottom on a fresh instance**, see
   [Known Issues](#known-issues) below — a couple of `CREATE TABLE`
   statements reference tables that are defined later in the script,
   so some manual reordering (or running in smaller batches) may be
   needed for a completely clean, single-pass execution.
4. Run each section (`go`-batch) and review the `SELECT` statements
   throughout to confirm each step's output.

## Known Issues

The original submitted script reflects an iteratively-developed student
project and has a few quirks worth knowing before a from-scratch run:

- `TransactionLog` is defined twice (as tables "11" and "17").
- A few tables declare foreign keys referencing tables created *later*
  in the script (e.g. `TransactionLog` → `Account`, `Customer`,
  `Employee`) — SQL Server requires the referenced table to already
  exist, so this needs either reordering or splitting into a
  create-tables-first / add-constraints-after pass.
- One `DROP TABLE AccountStatusType` appears before that table is
  created for the first time (assumes a prior run).
- A couple of inline `INSERT` examples reference a placeholder table
  (`TestMoney` / `table_name`) not defined in this script — these are
  syntax-reference notes, not part of the executable schema.

Full details and suggested fixes are in
[`docs/project_brief.md`](docs/project_brief.md#known-issues-in-the-original-script).
None of this affects the SQL logic of the graded views and stored
procedures themselves.

## Tech Stack

- **Microsoft SQL Server (T-SQL)** — `CREATE DATABASE`/`TABLE`,
  `INSERT`/`UPDATE`/`DELETE`/`SELECT`, `CREATE VIEW`,
  `CREATE PROCEDURE` (with `OUTPUT` parameters), `JOIN`, `GROUP BY`/
  `HAVING`, `ALTER TABLE`, foreign key constraints, `XML` and `MONEY`
  data types

---

*This repository documents a coursework database project. Data is
fictional/sample data created for the assignment.*
