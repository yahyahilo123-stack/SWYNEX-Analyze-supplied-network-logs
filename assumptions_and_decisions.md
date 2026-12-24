Assumptions and Decisions

1. Project Scope

This project is part of the SWYNEX Technologies Cyber Security Internship. It focuses on analyzing supplied network log records from an authorized fictional practice environment.

2. Data Sources

The original "practice-data.csv" file contains 24 records and six fields:

- event_id
- asset
- service
- severity
- event_type
- decision

The supplied dataset was used as the primary input.

3. Asset Grouping

Events were grouped using their asset identifiers.

The identified assets are LAB-01, LAB-02, and LAB-03.

4. False-Positive Review

The dataset does not provide confirmed false-positive labels or expected security-policy outcomes.

Records with potentially inconsistent decisions were identified for further investigation. They were not classified as confirmed false positives.

5. Data Integrity

The original dataset was preserved. Analysis results were saved separately to avoid changing the supplied input.

6. Validation

Three validation cases were prepared:

- Normal input.
- Missing or empty input.
- Constraint violation.

The normal-input check requires verification of all 24 event IDs. Missing-input and constraint-violation tests remain pending.

7. Limitations

- Official security policies were not supplied.
- Confirmed false-positive labels were not supplied.
- Official validation constraints were not provided.
- The analysis is limited to the supplied fictional dataset.

8. Security

Only supplied fictional practice data was used. No real accounts, client systems, or production environments were accessed.
