# UC-01 – Manage Expected Expenses

## Goal

Allow the Family Steward to create, maintain and manage recurring household expenses that compose the Financial Baseline.

Expected Expenses represent planned financial obligations that are automatically considered during financial planning whenever no corresponding Actual Expense exists.

---

## Primary Actor

Family Steward

---

## Trigger

The Family Steward decides to create or manage a recurring household expense.

---

## Preconditions

- The Family Steward is authenticated.
- The system is available.

---

## Main Flow

1. The Family Steward opens the **Expected Expenses** module.

2. The system displays all Expected Expenses.

3. The Family Steward chooses one of the available actions:

   - Create
   - Edit
   - Change Status
   - View Details

4. If creating a new Expected Expense, the system requests:

   - Description
   - Category
   - Expected Amount
   - Recurrence Pattern
   - Start Date
   - Optional End Date
   - Notes (optional)

5. The Family Steward enters the required information.

6. The system validates all provided information.

7. The system creates the Expected Expense.

8. The Expected Expense is automatically included in the Financial Baseline.

9. The system confirms the successful operation.

---

## Alternative Flows

### AF-01 – Edit Expected Expense

1. The Family Steward selects an existing Expected Expense.

2. The system displays its current information.

3. The Family Steward modifies one or more attributes.

4. The system validates the changes.

5. The system updates the Expected Expense.

6. Future planning shall consider the updated information.

Historical financial data shall remain unchanged.

---

### AF-02 – Change Status

The Family Steward may change the status of an Expected Expense.

Available statuses:

- Active
- Inactive
- Archived

Status behavior:

#### Active

The Expected Expense participates in financial planning.

#### Inactive

The Expected Expense no longer generates future planned occurrences.

It remains available for future reactivation.

#### Archived

The Expected Expense is preserved only for historical reference.

Archived Expected Expenses cannot be reactivated.

---

### AF-03 – Validation Failure

If any required information is invalid or missing, the system shall:

- Display the validation errors.
- Preserve the previously entered information.
- Allow the Family Steward to correct the data.

---

## Postconditions

- The Financial Baseline is updated.
- Future planning reflects the latest Expected Expense configuration.
- The performed operation is recorded in the audit history.

---

## Business Rules

- BR-01 – Financial Transaction Origin
- BR-02 – Financial Baseline
- BR-06 – Expected Expense Resolution
- BR-08 – Financial Transaction Traceability
- BR-23 – User Authority

---

## Related Use Cases

- UC-12 – View Financial Dashboard
- UC-13 – View Expense Details

---

## Notes

Examples of Expected Expenses include:

- Mortgage
- Rent
- Internet
- Electricity
- Water
- Vehicle Financing
- Car Consortium
- Insurance
- Streaming Services
- Gym Membership

---

## User Interface Considerations

The system should provide:

- Search by description.
- Filtering by category.
- Filtering by status.
- Sorting by amount.
- Sorting by next occurrence.
- Quick status change.
- Duplicate Expected Expense.