# Prumo – Glossary

**Version:** 1.0

**Status:** Draft

---

# Purpose

This glossary defines the official business terminology used throughout the Prumo project.

All documentation, source code, database entities, APIs and user interface elements shall follow the definitions established in this document.

---

# Actor

## Family Steward

The primary actor responsible for planning, organizing and monitoring the household finances.

The Family Steward manages financial planning, imports financial documents, reviews financial reports and makes financial decisions.

---

# Financial Concepts

## Financial Transaction

Any financial event that affects the household balance.

A financial transaction may represent either income or an expense.

Examples:

* Salary
* Grocery purchase
* Fuel
* Mortgage payment
* Investment contribution

---

## Expected Transaction

A recurring financial transaction manually registered by the Family Steward to represent financial planning.

Expected transactions define the household financial baseline.

Examples:

* Monthly salary
* Internet bill
* Mortgage
* Vehicle insurance
* Water bill

Expected transactions remain available every month unless modified by the user.

---

## Actual Transaction

A financial transaction that actually occurred.

Actual transactions may be created manually or imported from financial documents.

Whenever an Actual Transaction exists for a given period, it becomes the preferred source for all financial calculations.

---

## Financial Baseline

The collection of all Expected Transactions configured by the Family Steward.

The Financial Baseline represents the expected monthly financial scenario before actual financial data becomes available.

---

# Income

## Expected Income

A recurring income registered manually as part of the Financial Baseline.

Examples:

* Salary
* Rental income
* Pension
* Fixed allowance

---

## Actual Income

Income effectively received during a specific period.

Sources may include:

* Bank Statement
* Payslip
* Manual Registration

Whenever both Expected Income and Actual Income exist, Actual Income shall be used for all calculations.

---

## Family Contribution

Money received from another household member.

Family Contributions are considered income but remain distinguishable from salaries or other recurring income sources.

Examples:

* Contribution from spouse
* Contribution from parents
* Contribution from children

---

# Expenses

## Expected Expense

A recurring expense registered as part of the Financial Baseline.

Examples:

* Mortgage
* Internet
* Electricity
* Water
* Insurance
* Vehicle financing

---

## Actual Expense

An expense that effectively occurred.

Actual expenses may originate from:

* Credit Card Statements
* Bank Statements
* Boletos
* Manual Registration

---

# Investments

## Investment

Money intentionally allocated to investment products.

Examples:

* Treasury Bonds
* Stocks
* ETFs
* Cryptocurrency
* Savings Accounts

Investments are treated as financial outflows but remain distinguishable from regular expenses.

---

# Documents

## Financial Document

Any document containing financial information that can be processed by Prumo.

Examples:

* Credit Card Statement
* Bank Statement
* Payslip
* Payment Slip (Boleto)

---

## Credit Card Statement

A financial document issued by a credit card provider containing purchases, installments and payment information.

---

## Bank Statement

A financial document issued by a financial institution containing account transactions.

---

## Payslip

A payroll document containing employee earnings and deductions.

Typical information includes:

* Salary
* Overtime
* On-call
* Vacation Bonus
* Thirteenth Salary
* INSS
* IRPF
* Benefits
* Discounts

---

## Boleto

A payment document commonly used in Brazil for scheduled payments.

---

# Transaction Classification

## Category

A logical grouping used to classify financial transactions.

Examples:

* Groceries
* Fuel
* Housing
* Utilities
* Healthcare
* Education
* Entertainment

---

## Merchant

The business or organization responsible for a financial transaction.

Examples:

* Supermercado BH
* Drogaria Araújo
* Shell
* Amazon
* Netflix

---

## Installment

A partial payment belonging to a larger financial transaction.

Each installment contains:

* installment number
* total installments
* installment amount

---

# Data Origin

Every financial transaction shall preserve its origin.

Supported origins include:

* Manual Registration
* Credit Card Statement
* Bank Statement
* Payslip
* Boleto

---

# Financial Processing

## Financial Extraction

The process of identifying structured financial information from imported documents.

Extracted information may include:

* Transactions
* Dates
* Merchants
* Categories
* Installments
* Amounts

---

## Smart Categorization

The process of automatically assigning categories to financial transactions.

The categorization process may consider:

* Imported category
* Merchant name
* Keywords
* User history
* Artificial Intelligence

Suggested categories shall always require user confirmation before replacing the original classification.

---

# Financial Analysis

## Dashboard

The primary financial visualization interface.

The Dashboard presents:

* Monthly Balance
* Total Income
* Total Expenses
* Investments
* Category Summaries
* Historical Navigation

---

## Category Summary

The subtotal of all financial transactions belonging to the same category within a selected period.

---

## Monthly Balance

The difference between Total Income and Total Expenses for the selected month.

---

# General Principles

The following principles apply throughout the entire system.

* Every transaction shall preserve its origin.
* Actual Transactions have priority over Expected Transactions for financial calculations.
* Expected Transactions remain available even when no import occurs.
* Automatic processing shall never silently overwrite user decisions.
* Every imported document shall remain traceable.
* Financial calculations shall always be reproducible.
