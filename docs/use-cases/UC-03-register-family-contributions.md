# UC-03 – Register Family Contributions

## Goal

Allow the Family Steward to register, maintain and manage financial contributions received from other household members.

Family Contributions represent income that is external to the primary recurring income and shall remain distinguishable from salaries and other income sources.

---

## Primary Actor

Family Steward

---

## Trigger

The Family Steward decides to register or manage a Family Contribution.

---

## Preconditions

* The Family Steward is authenticated.
* The system is available.

---

## Main Flow

1. The Family Steward opens the **Family Contributions** module.

2. The system displays all registered Family Contributions.

3. The Family Steward chooses one of the available actions:

   * Create
   * Edit
   * Change Status
   * View Details

4. If creating a new Family Contribution, the system requests:

   * Contributor
   * Description
   * Expected Amount
   * Recurrence Pattern
   * Start Date
   * Optional End Date
   * Notes (optional)

5. The Family Steward provides the requested information.

6. The system validates the entered information.

7. The system creates the Family Contribution.

8. The Family Contribution becomes part of the Financial Baseline.

9. The system confirms the successful operation.

---

## Alternative Flows

### AF-01 – Edit Family Contribution

1. The Family Steward selects an existing Family Contribution.

2. The system displays its current information.

3. The Family Steward updates one or more attributes.

4. The system validates the changes.

5. The system saves the updated information.

Future planning reflects the updated values.

Historical information remains unchanged.

---

### AF-02 – Change Status

The Family Steward may change the status of a Family Contribution.

Available statuses:

* Active
* Inactive
* Archived

Status behavior:

#### Active

The Family Contribution participates in financial planning.

#### Inactive

The Family Contribution no longer generates future planned occurrences.

It may be reactivated later.

#### Archived

The Family Contribution is preserved only for historical reference.

Archived Family Contributions cannot be reactivated.

---

### AF-03 – Validation Failure

If mandatory information is invalid or missing, the system shall:

* Display validation errors.
* Preserve previously entered information.
* Allow corrections.

---

## Postconditions

* The Financial Baseline is updated.
* Future planning reflects the configured Family Contribution.
* The operation is recorded in the audit history.

---

## Business Rules

* BR-02 – Financial Baseline
* BR-08 – Financial Transaction Traceability
* BR-20 – Dashboard Calculations
* BR-23 – User Authority

---

## Related Use Cases

* UC-12 – View Financial Dashboard
* UC-14 – View Income Details

---

## Notes

Examples of Family Contributions include:

* Spouse Contribution
* Parents Contribution
* Children's Contribution
* Shared Household Expenses
* Financial Assistance

Family Contributions are considered income but shall remain distinguishable from salaries, rental income and other recurring income sources.

---

## User Interface Considerations

The system should provide:

* Search by contributor.
* Filtering by status.
* Sorting by amount.
* Sorting by next occurrence.
* Quick status change.
* Duplicate Family Contribution.
