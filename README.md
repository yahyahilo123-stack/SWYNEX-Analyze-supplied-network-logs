SWYNEX Technologies – Network Log Analysis

1. Project Overview

This project was completed as part of the SWYNEX Technologies Cyber Security Internship.

The objective was to analyze supplied network logs from an authorized fictional practice environment, group sample events by asset, and identify potential false-positive candidates or inconsistent records for further investigation.

2. Input Dataset

The analysis uses the supplied "practice-data.csv" file.

- Total records: 24
- Total fields: 6
- Fictional assets: LAB-01, LAB-02, LAB-03

3. Tools Used

- GitHub for project organization and documentation.
- CSV files for input data and analysis outputs.
- Manual review for grouping and preliminary analysis.

4. Project Files

File| Description
practice-data.csv| Original supplied dataset
data-dictionary.csv| Descriptions of dataset fields
asset_summary.csv| Event counts grouped by asset
log_analysis.csv| Event-level analysis
false_positive_review.csv| Potential inconsistencies requiring investigation
validation-template.csv| Validation test cases
validation_evidence.md| Validation results and evidence
assumptions_and_decisions.md| Project assumptions and limitations

5. Key Findings

- 24 records were reviewed.
- Three fictional assets were identified.
- LAB-01 contains 8 events.
- LAB-02 contains 10 events.
- LAB-03 contains 6 events.
- Potentially inconsistent decisions were identified for further investigation.

6. Validation

Three validation cases were prepared:

- Normal input.
- Missing or empty input.
- Constraint violation.

The normal-input check is marked as passed only after verifying that all 24 event IDs are present exactly once in the analysis output. The other two tests remain untested until performed.

7. Limitations

The dataset does not contain confirmed false-positive labels or official security rules. Therefore, potential false positives are documented as investigation candidates rather than confirmed findings.

8. Security

All work is restricted to the supplied fictional practice dataset. No real client systems, accounts, or production environments were accessed.
