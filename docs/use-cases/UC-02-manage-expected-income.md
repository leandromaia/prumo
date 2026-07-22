# UC-02 – Manage Expected Income

## Goal

Allow the Family Steward to create, maintain and manage recurring household income that composes the Financial Baseline.

Expected Income represents planned recurring revenue and shall be used whenever no corresponding Actual Income exists for the selected period.

---

## Primary Actor

Family Steward

---

## Trigger

The Family Steward decides to create or manage an Expected Income.

---

## Preconditions

* The Family Steward is authenticated.
* The system is available.

---

## Main Flow

1. The Family Steward opens the **Expected Income** module.

2. The system displays all registered Expected Income entries.

3. The Family Steward chooses one of the available actions:

   * Create
   * Edit
   * Change Status
   * View Details

4. If creating a new Expected Income, the system requests:

   * Description
   * Income Source
   * Expected Amount
   * Recurrence Pattern
   * Start Date
   * Optional End Date
   * Notes (optional)

5. The Family Steward provides the required information.

6. The system validates the entered information.

7. The system creates the Expected Income.

8. The Expected Income becomes part of the Financial Baseline.

9. The system confirms the successful operation.

---

## Alternative Flows

### AF-01 – Edit Expected Income

1. The Family Steward selects an existing Expected Income.

2. The system displays its current information.

3. The Family Steward updates one or more attributes.

4. The system validates the changes.

5. The system saves the updated information.

6. Future financial planning reflects the updated values.

Historical data remains unchanged.

---

### AF-02 – Change Status

The Family Steward may change the status of an Expected Income.

Available statuses:

* Active
* Inactive
* Archived

Status behavior:

#### Active

The Expected Income participates in financial planning.

#### Inactive

The Expected Income no longer generates future planned occurrences.

It may be reactivated later.

#### Archived

The Expected Income is preserved only for historical reference.

Archived Expected Income entries cannot be reactivated.

---

### AF-03 – Validation Failure

If mandatory information is invalid or missing, the system shall:

* Display the validation errors.
* Preserve previously entered information.
* Allow corrections.

---

## Postconditions

* The Financial Baseline is updated.
* Future planning reflects the configured Expected Income.
* The operation is recorded in the audit history.

---

## Business Rules

* BR-02 – Financial Baseline
* BR-03 – Expected Income Resolution
* BR-04 – Actual Income Priority
* BR-05 – Income Comparison
* BR-08 – Financial Transaction Traceability
* BR-23 – User Authority

---

## Related Use Cases

* UC-12 – View Financial Dashboard
* UC-14 – View Income Details
* UC-08 – Import Payslip
* UC-07 – Import Bank Statement

---

## Notes

Examples of Expected Income include:

* Monthly Salary
* Rental Income
* Pension
* Fixed Allowance
* Scholarship
* Retirement Benefit

Expected Income defines the financial planning baseline and does not represent money that has already been received.

---

## User Interface Considerations

The system should provide:

* Search by description.
* Filtering by income source.
* Filtering by status.
* Sorting by amount.
* Sorting by next occurrence.
* Quick status change.
* Duplicate Expected Income.
