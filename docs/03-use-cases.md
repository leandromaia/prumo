# Prumo

# Use Case Specification

**Version:** 0.1
**Status:** Draft
**Language:** English

---

# 1. Introduction

## 1.1 Purpose

This document defines the initial high-level use cases of **Prumo**, a personal and family financial management platform.

The objective of this document is to describe the primary business capabilities of the system from the perspective of the end user, establishing the foundation for future functional requirements, domain modeling, software architecture, and implementation.

---

## 1.2 Scope

Prumo enables families to organize their financial life by managing:

* Expenses
* Income
* Investments
* Financial contributions
* Payment documents
* Recurring obligations
* Installments

The platform also provides intelligent automation for document processing and expense categorization.

---

# 2. Primary Actor

## Family Steward

The **Family Steward** is the primary actor responsible for managing the family's financial activities.

The Family Steward supervises household finances by recording income, expenses, investments, recurring obligations, and financial documents.

---

# 3. High-Level Use Cases

## UC-01 — Manage Fixed Expenses

### Description

Allows the Family Steward to register and maintain recurring household expenses.

### Examples

* Mortgage
* Car financing
* Car consortium
* Insurance
* Water
* Electricity
* Internet
* Mobile phone
* Streaming services
* HOA fees
* Property taxes

### Notes

Recurring expenses may define:

* Recurrence period
* Start date
* End date
* Payment method
* Category

---

## UC-02 — Manage Occasional Expenses

### Description

Allows the Family Steward to register expenses that occur only occasionally.

### Examples

* School materials
* Home maintenance
* Vehicle maintenance
* Medical treatments
* Travel
* Furniture
* Electronics

### Notes

Occasional expenses may include:

* Installment information
* Due dates
* Payment method
* Supporting documents

---

## UC-03 — Manage Income

### Description

Allows the Family Steward to register all household income sources.

### Examples

* Salary
* Rental income
* Freelance work
* Bonus
* Tax refund
* Other income

---

## UC-04 — Register Family Contributions

### Description

Allows the Family Steward to register financial contributions made by other family members.

### Examples

* Spouse contribution
* Children's contribution
* Parents
* Other relatives

### Notes

Family contributions shall remain distinguishable from the Family Steward's personal income.

---

## UC-05 — Manage Investments

### Description

Allows the Family Steward to record investments as planned financial allocations.

### Examples

* Treasury bonds
* ETFs
* Retirement plans
* Emergency fund
* Savings
* Stocks
* Mutual funds

### Notes

Investments may be:

* One-time
* Recurring

---

## UC-06 — Register Manual Expense

### Description

Allows the Family Steward to manually register an expense.

### Typical Information

* Description
* Amount
* Date
* Category
* Payment method
* Notes

---

## UC-07 — Import Payment Documents

### Description

Allows the Family Steward to upload payment-related documents.

### Initially Supported Formats

* PDF Bank Slips (Boleto)
* Utility Bills
* School Invoices
* Condominium Invoices

Future releases may support additional document formats.

---

## UC-08 — Extract Financial Information

### Description

Automatically extracts structured financial information from uploaded documents.

### Extracted Information

* Payee
* Amount
* Due date
* Barcode
* Reference number
* Description

---

## UC-09 — Automatically Categorize Expenses

### Description

Automatically classifies imported expenses based on merchant recognition and business rules.

### Example

| Merchant        | Suggested Category |
| --------------- | ------------------ |
| Supermercado BH | Grocery            |
| Shell           | Fuel               |
| Amazon          | Shopping           |
| School Invoice  | Education          |

The Family Steward may review and modify the suggested category before confirming the expense.

---

# 4. Use Case Relationships

| Source Use Case                   | Relationship | Target Use Case                   |
| --------------------------------- | ------------ | --------------------------------- |
| Manage Fixed Expenses             | includes     | Register Manual Expense           |
| Manage Occasional Expenses        | includes     | Register Manual Expense           |
| Import Payment Documents          | includes     | Extract Financial Information     |
| Extract Financial Information     | includes     | Automatically Categorize Expenses |
| Automatically Categorize Expenses | extends      | Register Manual Expense           |

---

# 5. Use Case Summary

| ID    | Use Case                          | Goal                                        | Primary Actor  |
| ----- | --------------------------------- | ------------------------------------------- | -------------- |
| UC-01 | Manage Fixed Expenses             | Register recurring household expenses       | Family Steward |
| UC-02 | Manage Occasional Expenses        | Register non-recurring expenses             | Family Steward |
| UC-03 | Manage Income                     | Register household income                   | Family Steward |
| UC-04 | Register Family Contributions     | Register contributions from family members  | Family Steward |
| UC-05 | Manage Investments                | Register recurring and one-time investments | Family Steward |
| UC-06 | Register Manual Expense           | Manually register an expense                | Family Steward |
| UC-07 | Import Payment Documents          | Upload financial documents                  | Family Steward |
| UC-08 | Extract Financial Information     | Extract structured data from documents      | System         |
| UC-09 | Automatically Categorize Expenses | Categorize imported expenses                | System         |

---

# 6. PlantUML Diagram

```plantuml
@startuml
title Prumo - High-Level Use Case Diagram

left to right direction

actor "Family Steward" as Steward

rectangle "Prumo" {

    usecase "Manage Fixed Expenses" as UC1
    usecase "Manage Occasional Expenses" as UC2
    usecase "Manage Income" as UC3
    usecase "Register Family Contributions" as UC4
    usecase "Manage Investments" as UC5
    usecase "Register Manual Expense" as UC6
    usecase "Import Payment Documents" as UC7
    usecase "Extract Financial Information" as UC8
    usecase "Automatically Categorize Expenses" as UC9

}

Steward --> UC1
Steward --> UC2
Steward --> UC3
Steward --> UC4
Steward --> UC5
Steward --> UC6
Steward --> UC7

UC1 .> UC6 : <<include>>
UC2 .> UC6 : <<include>>

UC7 .> UC8 : <<include>>
UC8 .> UC9 : <<include>>
UC9 .> UC6 : <<extend>>

@enduml
```

---

# 7. Future Use Cases

The following capabilities are outside the scope of the current iteration and will be addressed in future versions:

* Manage Budgets
* Manage Financial Goals
* Manage Credit Cards
* Import Credit Card Statements
* Import OFX Files
* Open Finance Integration
* Bank Account Reconciliation
* Manage Assets and Liabilities
* Investment Portfolio Tracking
* Financial Reports
* Dashboards and Analytics
* Notifications and Reminders
* Family Member Management
* Multi-user Collaboration
* AI Financial Assistant
* Export to Excel, PDF, and CSV
* Data Backup and Synchronization

---

# 8. Revision History

| Version | Date       | Description                                             |
| ------- | ---------- | ------------------------------------------------------- |
| 0.1     | YYYY-MM-DD | Initial draft of the high-level use case specification. |
