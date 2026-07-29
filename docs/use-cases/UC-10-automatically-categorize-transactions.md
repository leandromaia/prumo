# UC-10 – Automatically Categorize Transactions

## Goal

Allow the system to automatically assign categories to imported Financial Transactions.

The categorization process shall improve data quality while preserving the original imported information.

---

## Primary Actor

Family Steward

---

## Trigger

Structured Financial Transactions become available after document extraction.

---

## Preconditions

* Financial Transactions have been successfully extracted.
* Transactions are available for categorization.

---

## Main Flow

1. The system receives the extracted Financial Transactions.

2. The system analyzes each transaction independently.

3. The system evaluates:

   * Imported Category
   * Merchant Name
   * Transaction Description
   * User History
   * Known Keywords
   * Artificial Intelligence (optional)

4. The system determines the most appropriate category.

5. The system calculates a confidence level for the categorization.

6. The system stores:

   * Imported Category
   * Suggested Category
   * Confidence Score

7. Transactions become available for user review.

---

## Alternative Flows

### AF-01 – High Confidence

If categorization confidence exceeds the configured threshold, the Suggested Category is automatically pre-selected.

User confirmation is still required before persistence.

---

### AF-02 – Low Confidence

If confidence is below the threshold:

* No category is automatically selected.
* The transaction is flagged for manual review.

---

### AF-03 – Unknown Merchant

If the merchant cannot be identified:

* Keyword recognition is attempted.
* Artificial Intelligence may assist.
* Manual review is requested if necessary.

---

## Postconditions

* Every imported transaction receives a Suggested Category.
* Confidence information is stored.
* Transactions become available for review.

---

## Business Rules

* BR-09 – Smart Categorization
* BR-10 – Category Confirmation
* BR-11 – Merchant Recognition
* BR-12 – Keyword Recognition

---

## Related Use Cases

* UC-06 – Import Credit Card Statement
* UC-07 – Import Bank Statement
* UC-08 – Import Payslip
* UC-11 – Review Suggested Categories

---

## Notes

Examples of merchant recognition include:

Merchant:

AUTO POSTO SHELL LTDA

Suggested Category:

Fuel

---

Merchant:

SUPERMERCADO BH

Suggested Category:

Groceries

The imported category shall always remain preserved.

---

## User Interface Considerations

This use case is executed automatically.

The confidence level should be available for display during transaction review.
