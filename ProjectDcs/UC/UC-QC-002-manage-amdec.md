# UC-QC-002 — Manage AMDEC/FMEA analyses

@BABOK Related: UC-QC-002, BR-QC-002, FR-QC-002-001, FR-QC-002-002, FR-QC-002-003, FR-QC-002-004, FR-QC-002-005, FR-QC-002-006

Status: Draft — design only
Module: ksf_FA_Quality

## Summary
A quality engineer creates an AMDEC/FMEA project, enters failure modes, rates
severity/occurrence/detection, computes the RPN, tracks corrective actions and
reports on the analysis.

## Actors
- Quality engineer / manager

## Preconditions
- A product/process is selected for analysis.

## Main flow
1. Create the AMDEC project (FR-QC-002-001).
2. Enter failure modes with their effects and causes (FR-QC-002-002).
3. Rate severity, occurrence and detection per mode (FR-QC-002-003).
4. Compute RPN = severity × occurrence × detection (FR-QC-002-004).
5. Track corrective actions to closure (FR-QC-002-005).
6. Report the analysis, prioritising by RPN (FR-QC-002-006).

## Alternate flows
- **3a. Missing rating:** RPN is not computed until all three ratings exist.
- **4a. Above threshold:** high-RPN modes are flagged for action.

## Postconditions
- The analysis has ranked risks and tracked mitigations.

## Acceptance
- Creation, entry, ratings, RPN, actions and reporting per UAT-QC-002 and
  UT-QC-002-001-001.

## Relationships

**Parent:** `ksf_FA_Quality/ProjectDcs/BR/BR-QC-002-amdec-fmea.md`
**Children:** _none_
**Requirements covered:** BR-QC-002, FR-QC-002-001, FR-QC-002-002, FR-QC-002-003, FR-QC-002-004, FR-QC-002-005, FR-QC-002-006
**Tests:** UAT-QC-002, UT-QC-002-001-001
