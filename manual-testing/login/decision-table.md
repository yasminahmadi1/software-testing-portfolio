# Decision Table – Login Function

## Test Object
SauceDemo (https://www.saucedemo.com/)

## Objective
Verify the login functionality using different
combinations of username and password inputs.

## Test Design Techniques
- Equivalence Partitioning
- Decision Table Testing

## Decision Table

| Test ID | Username | Password | Expected Login |
|---|---|---|---|
| TC-001 | Valid | Valid | Allowed |
| TC-002 | Invalid | Valid | Denied |
| TC-003 | Valid | Invalid | Denied |
| TC-004 | Valid | Empty | Denied |
| TC-005 | Empty | Valid | Denied |
| TC-006 | Invalid | Invalid | Denied |
| TC-007 | Empty | Empty | Denied |
| TC-008 | Invalid | Empty | Denied |
| TC-009 | Empty | Invalid | Denied |

## Coverage
- Total test cases: 9
- Positive test cases: 1
- Negative test cases: 8
- Defined input combination coverage: 100%

## Execution Status
Not executed yet.
