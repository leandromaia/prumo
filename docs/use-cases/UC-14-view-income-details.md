# UC-14 – View Income Details

## Goal

Allow the Family Steward to analyze all household income for a selected period in detail, providing complete visibility of expected and actual income, reconciliation results and transaction traceability.

The income details view enables the Family Steward to understand how household income was composed during the selected period and identify differences between planned and actual earnings.

---

## Primary Actor

Family Steward

---

## Trigger

The Family Steward selects **View Income Details** from the Financial Dashboard.

---

## Preconditions

* The Family Steward is authenticated.
* The system is available.
* Financial data exists for the selected period.

---

## Main Flow

1. The Family Steward opens **Income Details**.

2. The system displays the currently selected month.

3. The system retrieves all income transactions for the selected period.

4. The system groups income by source.

5. For each source, the system calculates and displays the source subtotal.

6. For each income transaction, the system displays:

   * Transaction Date
   * Description
   * Income Source
   * Amount
   * Transaction Origin
   * Financial Status
   * Notes (when available)

7. Whenever both Expected Income and Actual Income exist for the same income source and period:

   * Both values shall be displayed.
   * The Expected Income shall be identified as **Planned**.
   * The Actual Income shall be identified as **Imported** or **Actual**.
   * Financial calculations shall always use the Actual Income.

8. The system calculates and displays:

   * Total Planned Income
   * Total Actual Income
   * Total Family Contributions
   * Total Income
   * Income Variance

9. The Family Steward may expand or collapse each income source.

10. The Family Steward may filter or search the displayed transactions.

11. The Family Steward may select an income transaction to view additional details.

---

## Alternative Flows

### AF-01 – No Income

If no income exists for the selected period, the system shall:

* Display an informative message.
* Display zero totals.
* Allow navigation to other periods.

---

### AF-02 – Planned Income Only

If only Expected Income exists for the selected period:

* The system shall display the planned income.
* The values shall be visually identified as projected.
* The dashboard shall indicate that no imported income is available.

---

### AF-03 – Actual Income Imported

If Actual Income has been imported:

* The imported values shall be displayed.
* Imported values shall become the official values for all financial calculations.
* Expected values shall remain visible for comparison.

---

### AF-04 – Income Variance

If the imported amount differs from the planned amount:

* Both values shall be displayed.
* The calculated variance shall be presented.
* The Family Steward shall be able to identify the difference.

Examples include:

* Overtime
* On-call Payments
* Bonuses
* Salary Adjustments
* Payroll Corrections

---

## Postconditions

The Family Steward obtains a complete view of household income for the selected period, including planned values, imported values and calculated variances.

---

## Business Rules

* BR-02 – Financial Baseline
* BR-03 – Expected Income Resolution
* BR-04 – Actual Income Priority
* BR-05 – Income Comparison
* BR-08 – Financial Transaction Traceability
* BR-19 – Monthly Navigation
* BR-20 – Dashboard Calculations
* BR-22 – Financial Integrity

---

## Related Use Cases

* UC-02 – Manage Expected Income
* UC-03 – Register Family Contributions
* UC-07 – Import Bank Statement
* UC-08 – Import Payslip
* UC-12 – View Financial Dashboard

---

## Notes

The Income Details view shall preserve complete traceability for every income transaction.

Displayed information should include, whenever available:

* Original Description
* Income Source
* Transaction Origin
* Imported Document
* Import Date
* Payroll Period
* Notes

The system shall always preserve both Planned and Actual values when they coexist for the same period.

However, all financial balances, reports and dashboard calculations shall use the Actual Income whenever it is available.

This behavior guarantees that the Financial Baseline remains available for future planning while accurately reflecting the household's actual financial situation.

---

## User Interface Considerations

The Income Details view should provide:

### Summary

* Total Planned Income
* Total Actual Income
* Total Family Contributions
* Total Income
* Income Variance

---

### Income Sources

Each source should display:

* Source Name
* Source Subtotal
* Percentage of Total Income

Sources should be sorted by descending subtotal.

---

### Income List

Each income transaction should display:

* Date
* Description
* Source
* Planned Amount
* Actual Amount
* Variance
* Origin

---

### Filters

The Family Steward should be able to filter by:

* Income Source
* Transaction Origin
* Planned or Actual
* Date Range
* Amount Range

---

### Search

The system should provide text search by:

* Description
* Source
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

The Income Details view should load efficiently even when displaying a large number of income records.
