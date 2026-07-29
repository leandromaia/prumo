# UC-09 – Extract Financial Data

## Goal

Allow the system to extract structured financial information from imported financial documents.

The extraction process transforms unstructured document contents into standardized financial data that can be processed by subsequent stages of the import pipeline.

---

## Primary Actor

Family Steward

---

## Trigger

The Family Steward confirms the import of a supported Financial Document.

---

## Preconditions

* The Family Steward is authenticated.
* A supported Financial Document has been uploaded.
* The uploaded document passed file validation.

---

## Main Flow

1. The system receives the uploaded Financial Document.

2. The system identifies the document type.

3. The system extracts the document content.

4. The system identifies financial information contained in the document.

5. The system extracts all detected financial transactions.

6. The system extracts complementary information, including:

   * Transaction Date
   * Description
   * Merchant
   * Amount
   * Currency
   * Installment Information
   * Imported Category (when available)

7. The system converts the extracted information into standardized Financial Transactions.

8. The extracted transactions become available for normalization.

---

## Alternative Flows

### AF-01 – Unsupported Document

If the uploaded document cannot be recognized, the extraction process is aborted.

The system shall notify the Family Steward.

---

### AF-02 – Partial Extraction

If only part of the document can be extracted:

* Successfully extracted transactions shall be preserved.
* Failed transactions shall be reported.

---

### AF-03 – Extraction Failure

If extraction completely fails:

* The original document remains stored.
* No transactions are created.
* The detected errors are presented.

---

## Postconditions

* Structured Financial Transactions are created in memory.
* Original document remains preserved.
* Extracted information becomes available for normalization.

---

## Business Rules

* BR-08 – Financial Transaction Traceability
* BR-13 – Financial Document Processing
* BR-22 – Financial Integrity

---

## Related Use Cases

* UC-06 – Import Credit Card Statement
* UC-07 – Import Bank Statement
* UC-08 – Import Payslip
* UC-10 – Automatically Categorize Transactions

---

## Notes

Supported document types include:

* Credit Card Statements
* Bank Statements
* Payslips
* Boletos

The extraction process shall never modify the original imported document.

---

## User Interface Considerations

This use case is executed automatically.

Progress information should be displayed during extraction.

Any extraction errors shall be clearly presented to the Family Steward.
