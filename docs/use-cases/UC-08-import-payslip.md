# UC-08 – Import Payslip

## Goal

Allow the Family Steward to import a payslip and automatically identify earnings and deductions.

Imported values shall be used to reconcile the Financial Baseline and accurately represent the actual monthly income.

---

## Primary Actor

Family Steward

---

## Trigger

The Family Steward selects a payslip for import.

---

## Preconditions

* The Family Steward is authenticated.
* The system is available.
* A supported payslip document is available.

---

## Main Flow

1. The Family Steward opens the **Import Payslip** module.

2. The system requests the payslip document.

3. The Family Steward selects the document.

4. The system validates the file format.

5. The system imports the document.

6. The system extracts all earnings and deductions.

7. The system identifies the payment period.

8. The system reconciles imported income with the Expected Income registered in the Financial Baseline.

9. If imported values differ from Expected Income, both values are displayed.

10. The imported values become the official values for financial calculations.

11. The Family Steward reviews the extracted information.

12. The Family Steward confirms the import.

13. The system persists the imported transactions.

14. The system confirms the successful import.

---

## Alternative Flows

### AF-01 – Unsupported File

If the selected file format is not supported, the system shall reject the document.

---

### AF-02 – Duplicate Payslip

If the same payslip has already been imported, the system shall warn the Family Steward before allowing a re-import.

---

### AF-03 – Extraction Failure

If extraction fails, the original document shall be preserved and the detected errors shall be presented.

---

## Postconditions

* The payslip is preserved.
* Imported earnings become available for calculations.
* Imported deductions become available as expenses.
* The operation is recorded in the audit history.

---

## Business Rules

* BR-03 – Expected Income Resolution
* BR-04 – Actual Income Priority
* BR-05 – Income Comparison
* BR-08 – Financial Transaction Traceability
* BR-13 – Financial Document Processing
* BR-16 – Payslip Processing
* BR-22 – Financial Integrity

---

## Related Use Cases

* UC-09 – Extract Financial Data
* UC-12 – View Financial Dashboard
* UC-14 – View Income Details

---

## Notes

Supported earnings include:

* Salary
* Overtime
* On-call
* Vacation Bonus
* Thirteenth Salary
* Bonuses

Supported deductions include:

* INSS
* IRPF
* Health Insurance
* Transportation
* Meal Allowance
* Other Payroll Deductions

Imported values always have priority over Expected Income for the corresponding payroll period.

---

## User Interface Considerations

The system should provide:

* Drag-and-drop upload.
* Payroll preview.
* Earnings and deductions grouped separately.
* Comparison between Expected and Actual Income.
* Import summary.
* Error report.
