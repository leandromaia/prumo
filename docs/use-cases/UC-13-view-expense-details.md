# UC-13 – View Expense Details

## Goal

Allow the Family Steward to analyze all expenses for a selected period in detail, providing complete transaction visibility, category summaries and traceability.

The expense details view enables the Family Steward to understand where money was spent, identify spending patterns and inspect every financial transaction.

---

## Primary Actor

Family Steward

---

## Trigger

The Family Steward selects **View Expense Details** from the Financial Dashboard.

---

## Preconditions

* The Family Steward is authenticated.
* The system is available.
* Financial data exists for the selected period.

---

## Main Flow

1. The Family Steward opens **Expense Details**.

2. The system displays the currently selected month.

3. The system retrieves all expense transactions for the selected period.

4. The system groups transactions by category.

5. For each category, the system calculates and displays the category subtotal.

6. Within each category, the system displays every transaction, including:

   * Transaction Date
   * Description
   * Merchant
   * Category
   * Amount
   * Transaction Origin
   * Payment Method (when available)

7. The system calculates and displays:

   * Total Expenses
   * Number of Transactions
   * Number of Categories

8. The Family Steward may expand or collapse each category.

9. The Family Steward may filter or search the displayed transactions.

10. The Family Steward may select a transaction to view additional information.

---

## Alternative Flows

### AF-01 – No Expenses

If no expense transactions exist for the selected period, the system shall:

* Display an informative message.
* Display zero totals.
* Allow navigation to other periods.

---

### AF-02 – Expected Expenses Only

If only Expected Expenses exist:

* The system shall display projected expenses.
* Projected values shall be visually identified.

---

### AF-03 – Mixed Expenses

If Expected Expenses and Actual Expenses coexist:

* Actual Expenses shall be used for totals.
* Expected Expenses shall only appear when no corresponding Actual Expense exists.
* The difference shall be visually distinguishable.

---

## Postconditions

The Family Steward obtains a complete and detailed view of household expenses for the selected period.

---

## Business Rules

* BR-06 – Expected Expense Resolution
* BR-07 – Actual Expense Priority
* BR-08 – Financial Transaction Traceability
* BR-18 – Category Summaries
* BR-19 – Monthly Navigation
* BR-20 – Dashboard Calculations

---

## Related Use Cases

* UC-04 – Register Manual Transaction
* UC-06 – Import Credit Card Statement
* UC-07 – Import Bank Statement
* UC-12 – View Financial Dashboard

---

## Notes

Each displayed transaction shall preserve its complete traceability.

Information that should be available includes:

* Transaction Origin
* Import Source
* Import Date
* Merchant
* Category
* Original Description
* Notes (if available)

Whenever an expense originates from an imported document, the Family Steward shall be able to identify its source.

---

## User Interface Considerations

The Expense Details view should provide:

### Summary

* Total Expenses
* Number of Transactions
* Number of Categories

---

### Category View

Each category should display:

* Category Name
* Category Subtotal
* Percentage of Total Expenses

Categories should be sorted by descending subtotal.

---

### Transaction List

Each transaction should display:

* Date
* Description
* Merchant
* Amount
* Origin
* Payment Method

---

### Filters

The Family Steward should be able to filter by:

* Category
* Merchant
* Transaction Origin
* Payment Method
* Date Range
* Amount Range

---

### Search

The system should provide text search by:

* Description
* Merchant
* Notes

---

### Navigation

The Family Steward should be able to:

* Navigate to previous months.
* Navigate to next months.
* Return to the Financial Dashboard.

---

### Export

Future versions may support exporting the displayed data to:

* PDF
* CSV
* Excel

---

### Performance

The Expense Details view should load efficiently even when displaying hundreds of transactions.
