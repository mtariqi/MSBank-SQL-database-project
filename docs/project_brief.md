# Project Brief

**Author:** Md Tariqul Islam (Tariq)
**Course:** SQL Programming, Metro College of Technology
**Date:** 16 August 2020
**RDBMS:** Microsoft SQL Server (T-SQL)

## Overview

A relational database design and query project for a fictional bank
system, **MSBank**. The project involved designing an entity-relationship
schema for core banking operations — user authentication, accounts,
customers, employees, transactions, and error logging — then
implementing it in SQL Server and answering a set of business questions
using views and stored procedures.

## Introduction: What is SQL

SQL (Structured Query Language) is the standard language for
communicating with relational database management systems. It's used
to perform tasks like creating and modifying schema (`CREATE`, `ALTER`,
`DROP`), and to insert, update, retrieve, and delete data (`INSERT`,
`UPDATE`, `SELECT`, `DELETE`). This project uses Microsoft SQL Server as
the implementation platform.

## Database Schema

The database consists of **18 tables**:

| Table | Purpose |
|---|---|
| `UserLogins` | Login credentials |
| `UserSecurityQuestions` | Security question bank |
| `UserSecurityAnswer` | Each user's security answer |
| `AccountType` | Account type reference (Checking, Savings, TFSA, RRSP, Money Market) |
| `AccountStatusType` | Description of what each account type allows |
| `SavingsInterestRates` | Interest rate reference table |
| `LoginErrorLog` | Failed login attempt log |
| `FailedTransactionErrorType` | Transaction failure reason reference |
| `FailedTransactionLog` | Failed transaction log |
| `TransactionType` | Transaction type reference (Withdrawal, Deposit, ATM, E-transfer, Interac) |
| `Employee` | Bank employee records |
| `TransactionLog` | Completed transaction records |
| `Account` | Bank account records |
| `OverDraftLog` | Overdraft event log |
| `Login-Account` | Login ↔ Account mapping |
| `Customer` | Customer records |
| `Customer-Account` | Customer ↔ Account mapping |

See [`../output/figures/00_entity_relationship_diagram.png`](../output/figures/00_entity_relationship_diagram.png)
for the full ERD.

## Business Questions & Solutions

The project answers 10 business questions via SQL views and stored
procedures:

1. **View** — get all customers with a checking account from ON province
2. **View** — get all customers with total account balance (including
   interest) greater than $5,000
3. **View** — get counts of checking and savings accounts by customer
4. **View** — get a particular user's login and password using AccountID
5. **View** — get all customers' overdraft amounts
6. **Stored procedure** — add `"User_"` as a prefix to everyone's login
   (username)
7. **Stored procedure** — accept an `AccountID` parameter and return
   the customer's full name (using an `OUTPUT` parameter)
8. **Stored procedure** — return error logs inserted in the last 24 hours
9. **Stored procedure** — accept a deposit amount as a parameter and
   update `CurrentBalance` for that account
10. **Stored procedure** — accept a withdrawal amount as a parameter
    and update `CurrentBalance` for that account (parameterized, with
    multiple `OUTPUT` parameters)

Full T-SQL for each is in [`../sql/bank_project.sql`](../sql/bank_project.sql),
and 3 of the queries are walked through with sample output screenshots
in [`../output/figures/`](../output/figures/).

## Known Issues in the Original Script

The originally submitted script reflects an iteratively-developed
student project and has a few quirks worth knowing before running it
end-to-end in a fresh database:

- **`TransactionLog` is defined twice** (as "table 11" and again later
  as "table 17"), with the second `CREATE TABLE` failing against an
  existing table of the same name unless the first is dropped first.
- **Forward references** — a few tables (e.g. `TransactionLog`) declare
  foreign keys to tables (`Account`, `Customer`, `Employee`) that are
  created *later* in the script. In SQL Server, the referenced table
  must already exist when the constraint is created, so running this
  top-to-bottom in a single pass on a fresh database will error at
  those points. Reordering the `CREATE TABLE` statements so that
  referenced tables come first (or adding foreign keys later via
  `ALTER TABLE ... ADD CONSTRAINT`) resolves this.
- **`DROP TABLE AccountStatusType`** appears before that table has been
  created for the first time — this line assumes a prior run of the
  script (i.e., "drop it if it exists from last time") rather than a
  truly fresh database.
- A couple of `INSERT` statements reference a `TestMoney` /
  `table_name` placeholder not defined in this script — these are
  inline syntax-reference examples/notes rather than part of the
  executable MSBank schema.

None of this affects the SQL logic of the views and stored procedures
themselves (which is the graded deliverable) — it's specifically about
running the full schema-creation script from scratch in one pass.

See [`../README.md`](../README.md) for the full repository overview.
