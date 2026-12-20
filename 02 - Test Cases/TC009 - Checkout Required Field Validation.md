# TC009 – Checkout Required Field Validation

[Return to project README](../README.md) | [Execution summary](../01%20-%20Test%20Plan/SauceDemo%20-%20Test%20Execution%20Summary.md)

| Field | Details |
| --- | --- |
| Test Case ID | TC009 |
| Test Case Name | Checkout Required Field Validation |
| Module | Checkout |
| Test Type | Functional Testing |

## Objective

To verify that the checkout process requires the user to complete all mandatory information fields before proceeding.

## Preconditions

- The SauceDemo website is accessible.
- The user has successfully logged in.
- At least one product is available in the shopping cart.

## Test data

- First Name: John
- Last Name: Smith
- Postal Code: 4001

## Test steps

1. Log in using valid demo credentials if not already logged in.
2. Ensure at least one product is in the shopping cart (add one if needed).
3. Open the shopping cart.
4. Click the Checkout button.
5. Leave all required fields empty and click Continue.
6. Observe the error message.
7. Enter John in the First Name field and click Continue again.
8. Observe the next error message.
9. Enter Smith in the Last Name field and click Continue again.
10. Observe the next error message indicating that the Postal Code is required.

## Expected result

The system should prevent the user from proceeding when mandatory fields are empty and should display an appropriate validation message for each missing field.

## Actual result

The system displayed the following validation messages in sequence:

- Error: First Name is required
- Error: Last Name is required
- Error: Postal Code is required
- The required-field validation worked as expected.

## Test status

**PASS**

## Evidence

No separate screenshot was recorded for this test case.

[Full evidence index](../04%20-%20Test%20Evidence/Evidence%20Index.md)

## Notes

Each required field was validated in sequence. The test confirmed that the checkout process identifies missing information before allowing the user to continue.
