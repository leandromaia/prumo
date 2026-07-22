# UC-04 – Register Manual Transaction

## Goal

Allow the Family Steward to manually register financial transactions that were not imported from financial documents.

Manual Transactions may represent income, expenses, investments or future transaction types supported by the system.

---

## Primary Actor

Family Steward

---

## Trigger

The Family Steward decides to manually register a financial transaction.

---

## Preconditions

* The Family Steward is authenticated.
* The system is available.

---

## Main Flow

1. The Family Steward opens the **Manual Transactions** module.

2. The system displays the transaction registration form.

3. The Family Steward provides:

   * Transaction Type
   * Description
   * Category
   * Amount
   * Transaction Date
   * Merchant or Source (optional)
   * Notes (optional)

4. The system validates the entered information.

5. The system creates the Manual Transaction.

6. The transaction is immediately available for financial calculations and reports.

7. The system confirms the successful operation.

---

## Alternative Flows

### AF-01 – Edit Manual Transaction

1. The Family Steward selects an existing Manual Transaction.

2. The system displays its current information.

3. The Family Steward modifies one or more attributes.

4. The system validates the changes.

5. The system saves the updated transaction.

---

### AF-02 – Archive Manual Transaction

The Family Steward may archive a Manual Transaction.

Archived transactions:

* Remain available for audit purposes.
* Shall not participate in financial calculations.
* Cannot be modified.

---

### AF-03 – Validation Failure

If mandatory information is invalid or missing, the system shall:

* Display validation errors.
* Preserve previously entered information.
* Allow corrections.

---

## Postconditions

* The Manual Transaction is stored.
* The transaction is immediately available in reports.
* The operation is recorded in the audit history.

---

## Business Rules

* BR-01 – Financial Transaction Origin
* BR-08 – Financial Transaction Traceability
* BR-17 – Investment Registration
* BR-23 – User Authority

---

## Related Use Cases

* UC-12 – View Financial Dashboard
* UC-13 – View Expense Details
* UC-14 – View Income Details

---

## Notes

Supported transaction types include:

* Expense
* Income
* Investment

Additional transaction types may be introduced in future versions.

All Manual Transactions preserve their origin as **Manual Registration**.

---

## User Interface Considerations

The system should provide:

* Date picker.
* Category selector.
* Transaction type selector.
* Searchable merchant/source field.
* Transaction duplication.
* Validation feedback before saving.
