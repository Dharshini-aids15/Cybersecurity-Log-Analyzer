# Testing Report

Project: CyberLog Analyzer
Test type: Functional testing with synthetic sample log entries

| Test ID | Test case | Expected result | Status |
|---|---|---|---|
| T01 | Load sample logs and analyze | Events and summary counts appear | To be verified by student |
| T02 | Three failed-login events from same IP | One HIGH review alert appears | To be verified by student |
| T03 | Fewer than three failed-login events from an IP | No repeated-login threshold alert | To be verified by student |
| T04 | Five ERROR/CRITICAL events | One MEDIUM error-volume alert appears | To be verified by student |
| T05 | Search for an IP or keyword | Matching rows only appear | To be verified by student |
| T06 | Select ERROR filter | Only ERROR rows appear | To be verified by student |
| T07 | Download CSV after analysis | CSV report downloads | To be verified by student |
| T08 | Include a malformed line | Line is skipped and counted in summary | To be verified by student |
| T09 | Clear input | Input, counts and table reset | To be verified by student |

## How to complete this report
Run each test on your own phone. Change the status to PASS only after observing the expected result. Add your device, browser, date and screenshots before submitting.

## Known limitations
The rules are simple thresholds and may produce false positives or miss suspicious activity. Alerts require human review.
