# UC-QC-003 — Manage quality-control device calibration

@BABOK Related: UC-QC-003, BR-QC-003, FR-QC-003-001, FR-QC-003-002, FR-QC-003-003, FR-QC-003-004

Status: Draft — design only
Module: ksf_FA_Quality

## Summary
A quality technician registers measuring devices, schedules calibrations, records
their results and receives alerts when calibration falls due.

## Actors
- Quality technician
- Quality manager

## Preconditions
- Devices are known and calibration intervals are defined.

## Main flow
1. Register a device with its identification and interval (FR-QC-003-001).
2. Schedule the next calibration from the interval (FR-QC-003-002).
3. Record the calibration result and certificate (FR-QC-003-003).
4. Raise alerts for devices due or overdue (FR-QC-003-004).

## Alternate flows
- **3a. Failed calibration:** device is flagged out-of-service.
- **4a. No alert channel:** alert is surfaced in the module dashboard.

## Postconditions
- Every device has a current calibration status and next due date.

## Acceptance
- Registry, scheduling, recording and alerts per UAT-QC-003 and
  UT-QC-003-001-001.

## Relationships

**Parent:** `ksf_FA_Quality/ProjectDcs/BR/BR-QC-003-calibration.md`
**Children:** _none_
**Requirements covered:** BR-QC-003, FR-QC-003-001, FR-QC-003-002, FR-QC-003-003, FR-QC-003-004
**Tests:** UAT-QC-003, UT-QC-003-001-001
