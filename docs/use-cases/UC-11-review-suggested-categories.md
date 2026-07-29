# UC-11 – Review Suggested Categories

## Goal

Allow the Family Steward to review, accept or modify automatically suggested transaction categories before imported transactions become permanent.

---

## Primary Actor

Family Steward

---

## Trigger

The automatic categorization process has completed.

---

## Preconditions

* Imported transactions are available.
* Suggested Categories have been generated.

---

## Main Flow

1. The system displays every imported transaction.

2. For each transaction, the system presents:

   * Description
   * Merchant
   * Amount
   * Imported Category
   * Suggested Category
   * Confidence Level

3. The Family Steward reviews each transaction.

4. For every transaction, the Family Steward may:

   * Accept the Suggested Category.
   * Keep the Imported Category.
   * Select another Category.

5. The Family Steward confirms the review.

6. The system persists the selected categories.

7. The system records the user decisions.

---

## Alternative Flows

### AF-01 – Accept All

The Family Steward accepts every Suggested Category.

The system immediately applies all suggestions.

---

### AF-02 – Mixed Decisions

Some categories are accepted while others are modified.

The system stores each individual decision.

---

### AF-03 – Cancel Review

The Family Steward cancels the review.

No imported transactions are persisted.

The imported document remains available for future processing.

---

## Postconditions

* Final transaction categories are stored.
* Imported transactions become available throughout the system.
* User decisions become part of the categorization history.

---

## Business Rules

* BR-09 – Smart Categorization
* BR-10 – Category Confirmation
* BR-23 – User Authority

---

## Related Use Cases

* UC-06 – Import Credit Card Statement
* UC-07 – Import Bank Statement
* UC-08 – Import Payslip
* UC-10 – Automatically Categorize Transactions
* UC-12 – View Financial Dashboard

---

## Notes

User decisions may be used to improve future categorization suggestions.

The original imported category shall always remain preserved.

---

## User Interface Considerations

The system should provide:

* Side-by-side comparison between Imported and Suggested Categories.
* Confidence indicators.
* Accept All action.
* Bulk category editing.
* Search and filtering.
* Keyboard shortcuts for fast review.
