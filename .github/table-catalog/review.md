# Microsoft Sentinel table catalog review

Observed: 2027-01-01
Source: https://api.loganalytics.io/v1/metadata
Previous tables: 948
Current tables: 950
Added: 2
Removed from catalog: 0

A table disappearing from this catalog does not prove that the service or table was removed. Confirm every change against public documentation before editing the baseline.

## Added tables

### NeuroShieldFindings

- Type: Microsoft
- API state: Any
- Description: Finding creation and material update events emitted by NeuroShield. Use these logs to investigate vulnerability findings on protected virtual machines. These events are not a complete inventory or a complete finding lifecycle history.

### SyntheticMediaDetectionEvents

- Type: Microsoft
- API state: Any
- Description: Synthetic media detection events from Microsoft Defender for Office 365.

## Removed from catalog

None.

## Classification review

- Verify each table against Microsoft Learn and its connector or solution source.
- Separate documented facts from classification judgment.
- Use the baseline curator automatic proposal or human review flow before changing canonical data.
