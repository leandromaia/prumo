# UC-12 – View Financial Dashboard

## Goal

Allow the Family Steward to visualize the overall financial situation of the household for a selected period through a consolidated dashboard.

The dashboard provides a high-level overview of income, expenses, investments and financial balance, while allowing navigation to more detailed financial information.

---

## Primary Actor

Family Steward

---

## Trigger

The Family Steward opens the Financial Dashboard.

---

## Preconditions

* The Family Steward is authenticated.
* The system is available.
* Financial information exists for at least one period.

---

## Main Flow

1. The Family Steward opens the **Financial Dashboard**.

2. The system automatically selects the current month.

3. The system loads all financial information for the selected period.

4. The system calculates:

   * Total Income
   * Total Expenses
   * Total Investments
   * Total Family Contributions
   * Monthly Balance

5. The system displays financial summary cards.

6. The system groups expenses by category and calculates category subtotals.

7. The system displays graphical summaries of the selected period.

8. The Family Steward may navigate to previous or future months.

9. The system refreshes all calculations for the newly selected period.

10. The Family Steward may open detailed expense or income views.

---

## Alternative Flows

### AF-01 – No Financial Data

If no financial information exists for the selected month, the system shall:

* Display an empty dashboard.
* Inform the Family Steward that no financial data is available.
* Allow navigation to other months.

---

### AF-02 – Expected Data Only

If Actual Transactions are unavailable for the selected period, the dashboard shall use the Financial Baseline to calculate the projected financial situation.

The dashboard shall clearly indicate that projected values are being displayed.

---

### AF-03 – Mixed Data

If both Expected and Actual Transactions exist for the selected period:

* Actual Transactions shall be used whenever available.
* Expected Transactions shall be used only when no corresponding Actual Transaction exists.
* The dashboard may visually distinguish projected and actual values.

---

## Postconditions

* The Family Steward obtains an updated overview of the selected financial period.
* Detailed financial information remains available through related use cases.

---

## Business Rules

* BR-02 – Financial Baseline
* BR-03 – Expected Income Resolution
* BR-04 – Actual Income Priority
* BR-05 – Income Comparison
* BR-06 – Expected Expense Resolution
* BR-07 – Actual Expense Priority
* BR-18 – Category Summaries
* BR-19 – Monthly Navigation
* BR-20 – Dashboard Calculations

---

## Related Use Cases

* UC-01 – Manage Expected Expenses
* UC-02 – Manage Expected Income
* UC-03 – Register Family Contributions
* UC-04 – Register Manual Transaction
* UC-05 – Register Investments
* UC-13 – View Expense Details
* UC-14 – View Income Details

---

## Notes

The Financial Dashboard is the primary entry point of the application.

Whenever possible, information should be presented using visual indicators that allow the Family Steward to quickly identify financial trends, unexpected expenses and income variations.

The dashboard shall support historical navigation without modifying financial data.

---

## User Interface Considerations

The Financial Dashboard should present the following sections:

### Financial Summary

* Total Income
* Total Expenses
* Total Investments
* Total Family Contributions
* Monthly Balance

---

### Expense Categories

Display all expense categories with:

* Category Name
* Category Total
* Percentage of Total Expenses

Categories should be ordered by descending amount.

---

### Charts

The dashboard should include graphical visualizations such as:

* Expenses by Category
* Income vs Expenses
* Monthly Balance
* Expense Distribution
* Investment Distribution

---

### Monthly Navigation

Provide intuitive navigation to:

* Previous Month
* Next Month
* Current Month

The selected month shall always remain visible.

---

### Quick Actions

Provide shortcuts to:

* Register Manual Transaction
* Import Credit Card Statement
* Import Bank Statement
* Import Payslip
* View Expense Details
* View Income Details

---

### Indicators

The dashboard should visually distinguish:

* Expected Values
* Actual Values
* Positive Balance
* Negative Balance
* Pending Financial Planning (Expected Data Only)

Whenever applicable, indicators should use colors, icons or badges to improve readability.

---

### Performance

The Financial Dashboard should load within a few seconds for a typical monthly dataset and update automatically after any confirmed financial import or manual transaction.
