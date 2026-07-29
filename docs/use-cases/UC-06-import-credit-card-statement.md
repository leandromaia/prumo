# UC-06 – Import Credit Card Statement

## Goal

Allow the Family Steward to import a credit card statement and automatically transform its contents into financial transactions.

The import process shall extract, normalize and categorize the information while preserving the original document.

---

## Primary Actor

Family Steward

---

## Trigger

The Family Steward selects a credit card statement for import.

---

## Preconditions

* The Family Steward is authenticated.
* The system is available.
* A supported credit card statement is available.

---

## Main Flow

1. The Family Steward opens the **Import Credit Card Statement** module.

2. The system requests a credit card statement file.

3. The Family Steward selects the document.

4. The system validates the file format.

5. The system imports the document.

6. The system extracts financial data from the statement.

7. The system normalizes merchant names and transaction descriptions.

8. The system categorizes the extracted transactions.

9. The system identifies installment purchases.

10. The system displays the extracted transactions for review.

11. The Family Steward reviews the extracted information.

12. The Family Steward confirms the import.

13. The system persists the transactions.

14. The system confirms the successful import.

---

## Alternative Flows

### AF-01 – Unsupported File

If the selected file format is not supported, the system shall:

* Reject the file.
* Display an appropriate error message.

---

### AF-02 – Categorization Review

If one or more transactions have uncertain categories, the system shall request user confirmation before persisting the transactions.

---

### AF-03 – Duplicate Statement

If the statement has already been imported, the system shall:

* Warn the Family Steward.
* Allow cancellation.
* Allow a forced re-import if explicitly confirmed.

---

### AF-04 – Extraction Failure

If document extraction fails, the system shall preserve the original document and present the detected errors.

---

## Postconditions

* The original statement is preserved.
* The imported transactions are stored.
* The operation is recorded in the audit history.

---

## Business Rules

* BR-01 – Financial Transaction Origin
* BR-08 – Financial Transaction Traceability
* BR-09 – Smart Categorization
* BR-10 – Category Confirmation
* BR-11 – Merchant Recognition
* BR-12 – Keyword Recognition
* BR-13 – Financial Document Processing
* BR-14 – Credit Card Processing
* BR-21 – Installment Processing
* BR-22 – Financial Integrity

---

## Related Use Cases

* UC-09 – Extract Financial Data
* UC-10 – Automatically Categorize Transactions
* UC-11 – Review Suggested Categories
* UC-12 – View Financial Dashboard
* UC-13 – View Expense Details

---

## Notes

Supported information includes:

* Purchases
* Installments
* Merchant
* Transaction Date
* Amount
* Imported Category
* Statement Information

The original imported category shall always be preserved, even when a different category is suggested by the system.

---

## User Interface Considerations

The system should provide:

* Drag-and-drop file upload.
* Import progress indicator.
* Transaction preview.
* Highlighted categorization suggestions.
* Installment visualization.
* Import summary.
* Error report for failed imports.
