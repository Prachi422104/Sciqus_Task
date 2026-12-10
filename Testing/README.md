# ContractLens – Test Case Report

## Overview

This repository contains the functional test case report for **ContractLens**, an AI-powered legal contract analysis system designed to analyze Maharashtra Leave & License (rental) agreements.

The testing process evaluates the application's major backend modules to verify that they handle valid inputs, reject invalid inputs, and respond appropriately to unexpected conditions.

The report documents test scenarios, expected results, actual results, execution status, identified defects, and recommended fixes.

## Application Modules Tested

The following modules were covered during testing:

1. **Authentication:** User registration, login, JWT authentication, and profile access.
2. **Document Upload and Parsing:** PDF, TXT, and DOCX uploads, file validation, and text extraction.
3. **PII Masking:** Detection and anonymization of sensitive information such as Aadhaar numbers, PAN, email addresses, phone numbers, bank details, and residential addresses.
4. **Clause Extraction:** Contract segmentation, section identification, and topic classification.
5. **Risk Detection and Health Scoring:** Identification of high-risk clauses and calculation of contract health scores.
6. **Legal Explorer:** Searching and retrieving relevant statutory provisions.
7. **AI Explanations and Chat:** Legal explanations, statutory references, and contract-related question answering.
8. **Analysis History:** Saving and retrieving previous contract analyses.
9. **Error Handling:** Validation of empty inputs, unsupported files, malformed requests, and invalid endpoints.

## Testing Methodology

Black-box functional testing was performed at the API level using FastAPI TestClient.

The following types of test cases were designed:

- **Positive Testing:** Verifying expected behavior with valid inputs.
- **Negative Testing:** Checking how the application handles invalid inputs.
- **Boundary Testing:** Testing empty files, oversized uploads, unusual formats, and edge cases.

Each test case was evaluated by comparing its expected result with the actual API response.

A test case was marked:
- **Pass:** Actual result matched the expected result.
- **Fail:** Actual result differed from the expected result.

## Test Environment

| Component | Technology |
|---|---|
| Backend | FastAPI |
| Programming Language | Python 3 |
| Database | SQLite |
| API Testing | FastAPI TestClient |
| PDF Processing | pdfplumber, pypdf |
| DOCX Processing | python-docx |
| Test Document Generation | ReportLab |

## Test Execution Summary

**Execution Date:** 10 December 2026

| Metric | Result |
|---|---:|
| Total Test Cases | 85 |
| Passed | 72 |
| Failed | 13 |
| Overall Pass Rate | 84.7% |

## Key Findings

The testing identified several issues requiring attention:

- Empty names and passwords were accepted during registration.
- Corrupted and incorrectly formatted PDF files resulted in internal server errors.
- Certain Aadhaar and PAN formats were not detected by the PII masking module.
- Clause extraction failed for some heading and numbering formats.
- Some risky utility-disconnection clauses were not flagged during Stage-1 triage.
- Critical clauses could display an inconsistent legal status.
- Malformed domain input caused an internal server error.

## Defect Severity and Priorities

The report identified 11 defects:

| Severity | Number of Defects |
|---|---:|
| High | 2 |
| Medium | 5 |
| Low | 4 |

The highest-priority issues are:

1. **Unmasked Aadhaar numbers:** Sensitive personal information may remain exposed.
2. **Incorrect legal status:** A critical-risk clause may be incorrectly labelled as statutorily compliant.

Other recommended improvements include better file validation, robust exception handling, improved PII detection patterns, and more reliable clause segmentation.

## Conclusion

A total of 85 functional test cases were executed, of which 72 passed and 13 failed, resulting in an overall pass rate of 84.7%.

The core risk detection, health scoring, legal search, and analysis history modules passed all their executed test cases.

The identified failures were primarily concentrated in input validation, document processing, PII masking, clause extraction, and legal status consistency.

The report provides a structured record of the application's current testing results and highlights areas requiring correction and further validation.

## Testing Scope Limitation

This execution round focused on backend API-level functional testing. Frontend React UI testing was not executed and is documented separately as a manual UI test checklist.

## Project Structure

```text
ContractLens/
│
├── Test_Case_Report.pdf
└── README.md
```

---

**Project:** ContractLens – AI-Powered Legal Contract Analysis System  
**Document:** Functional Test Case Report  
**Testing Type:** Black-Box Functional Testing  
