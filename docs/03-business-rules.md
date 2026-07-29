# Prumo – Business Rules

**Version:** 1.0

**Status:** Draft

---

# Purpose

This document defines the business rules governing Prumo.

Business Rules describe the behavior of the financial domain independently of user interface, database or implementation details.

All components of the system shall comply with these rules.

---

# BR-01 – Financial Transaction Origin

Every Financial Transaction shall preserve its origin.

Supported origins include:

* Manual Registration
* Credit Card Statement
* Bank Statement
* Payslip
* Boleto

The transaction origin shall never be lost during processing.

---

# BR-02 – Financial Baseline

Expected Transactions compose the Financial Baseline.

The Financial Baseline represents the expected monthly financial scenario.

Expected Transactions shall remain available every month until modified or removed by the Family Steward.

---

# BR-03 – Expected Income Resolution

Expected Income shall be considered valid whenever no Actual Income exists for the selected period.

This allows the Family Steward to maintain a complete financial view even before importing financial documents.

---

# BR-04 – Actual Income Priority

Whenever Actual Income exists for a given period, it shall become the preferred source for every financial calculation.

Expected Income shall remain visible for comparison purposes.

---

# BR-05 – Income Comparison

Whenever Expected Income and Actual Income differ, both values shall be displayed.

The system shall calculate:

* Difference
* Percentage Difference

The dashboard shall always use Actual Income.

---

# BR-06 – Expected Expense Resolution

Expected Expenses remain available every month until replaced or updated.

If no Actual Expense exists, the Expected Expense shall be considered during financial planning.

---

# BR-07 – Actual Expense Priority

Whenever an Actual Expense exists for the same expected financial obligation, the Actual Expense shall be used for financial calculations.

Expected Expense shall remain available for comparison.

---

# BR-08 – Financial Transaction Traceability

Every Financial Transaction shall preserve:

* Source
* Creation Date
* Transaction Date
* Processing Date
* Processing Method

Financial information shall always be auditable.

---

# BR-09 – Smart Categorization

Financial Transactions imported from documents shall be automatically categorized.

The categorization process may consider:

* Original imported category
* Merchant name
* Keywords
* Historical user classifications
* Artificial Intelligence

The original imported category shall never be discarded automatically.

---

# BR-10 – Category Confirmation

Whenever the suggested category differs from the imported category, user confirmation shall be required.

The Family Steward may:

* Accept
* Reject
* Modify

---

# BR-11 – Merchant Recognition

The system shall identify merchants using multiple recognition strategies.

Examples include:

* Merchant database
* Historical transactions
* Keyword recognition
* Artificial Intelligence

Example:

Merchant Name

AUTO POSTO SHELL LTDA

Suggested Category

Fuel

---

# BR-12 – Keyword Recognition

The system shall analyze transaction descriptions searching for meaningful keywords.

Examples:

SUPERMERCADO

PADARIA

MERCADO

HIPERMERCADO

AUTO POSTO

POSTO

FARMÁCIA

LANCHONETE

ACADEMIA

Whenever sufficient confidence exists, the detected keywords may influence the suggested category.

---

# BR-13 – Financial Document Processing

Imported Financial Documents shall be processed without modifying the original document.

The original document shall remain available for future processing.

---

# BR-14 – Credit Card Processing

Credit Card Statements shall allow extraction of:

* Purchases
* Installments
* Merchant
* Amount
* Transaction Date

---

# BR-15 – Bank Statement Processing

Bank Statements shall allow extraction of:

* Income
* Expenses
* Transfers
* Financial Operations

---

# BR-16 – Payslip Processing

Payslips shall allow extraction of:

Income

* Salary
* Overtime
* On-call
* Vacation Bonus
* Thirteenth Salary

Deductions

* INSS
* IRPF
* Health Insurance
* Transportation
* Meal Allowance

Additional earnings and deductions shall be supported whenever identified.

---

# BR-17 – Investment Registration

Investments may be registered as:

* Recurring
* One-time

Investments shall remain distinguishable from regular expenses.

---

# BR-18 – Category Summaries

Expense visualization shall group transactions by category.

Each category shall present:

* Transaction list
* Category subtotal

The system shall also present the grand total for the selected period.

---

# BR-19 – Monthly Navigation

Financial reports shall support navigation through:

* Current month
* Previous months

Future months may be displayed whenever Expected Transactions exist.

---

# BR-20 – Dashboard Calculations

The Dashboard shall display:

* Total Income
* Total Expenses
* Investments
* Family Contributions
* Monthly Balance

Monthly Balance shall be calculated as:

Actual Income (or Expected Income)

minus

Actual Expenses (or Expected Expenses)

minus

Investments

plus

Family Contributions

---

# BR-21 – Installment Processing

Installments shall preserve:

* Installment Number
* Total Installments
* Amount
* Merchant
* Original Purchase

The complete purchase history shall remain traceable.

---

# BR-22 – Financial Integrity

Prumo shall never automatically delete financial information extracted from imported documents.

Every automatic operation shall be traceable and reproducible.

---

# BR-23 – User Authority

The Family Steward is always the final authority regarding:

* Categories
* Corrections
* Manual Adjustments
* Financial Planning

Automatic processing shall assist, but never replace, user decisions.
