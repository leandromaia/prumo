# UC-05 – Register Investments

## Goal

Allow the Family Steward to register, maintain and manage investments as part of the household financial planning.

Investments represent intentional allocations of financial resources and shall remain distinguishable from regular expenses.

---

## Primary Actor

Family Steward

---

## Trigger

The Family Steward decides to register or manage an investment.

---

## Preconditions

* The Family Steward is authenticated.
* The system is available.

---

## Main Flow

1. The Family Steward opens the **Investments** module.

2. The system displays all registered investments.

3. The Family Steward chooses one of the available actions:

   * Create
   * Edit
   * Change Status
   * View Details

4. If creating a new investment, the system requests:

   * Description
   * Investment Type
   * Amount
   * Investment Frequency
   * Start Date
   * Optional End Date
   * Notes (optional)

5. The Family Steward provides the required information.

6. The system validates the entered information.

7. The system registers the investment.

8. The investment becomes available for financial planning and reporting.

9. The system confirms the successful operation.

---

## Alternative Flows

### AF-01 – Edit Investment

The Family Steward updates an existing investment.

Future planning shall reflect the updated information.

Historical information remains unchanged.

---

### AF-02 – Change Status

The Family Steward may change the status of an investment.

Available statuses:

* Active
* Inactive
* Archived

Status behavior:

#### Active

The investment participates in financial planning.

#### Inactive

The investment no longer generates future planned occurrences.

It may be reactivated later.

#### Archived

The investment is preserved only for historical reference.

Archived investments cannot be reactivated.

---

### AF-03 – Validation Failure

If mandatory information is invalid or missing, the system shall:

* Display validation errors.
* Preserve entered information.
* Allow corrections.

---

## Postconditions

* The investment is registered.
* Future financial planning reflects the configured investment.
* The operation is recorded in the audit history.

---

## Business Rules

* BR-08 – Financial Transaction Traceability
* BR-17 – Investment Registration
* BR-23 – User Authority

---

## Related Use Cases

* UC-12 – View Financial Dashboard

---

## Notes

Examples of supported investments include:

* Treasury Bonds
* Stocks
* ETFs
* Investment Funds
* Cryptocurrency
* Savings Accounts

Recurring and one-time investments shall both be supported.

---

## User Interface Considerations

The system should provide:

* Search by description.
* Filtering by investment type.
* Filtering by status.
* Sorting by amount.
* Quick status change.
* Duplicate investment.
