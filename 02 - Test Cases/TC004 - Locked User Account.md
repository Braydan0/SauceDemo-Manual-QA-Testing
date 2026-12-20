# TC004 – Locked User Account

[Return to project README](../README.md) | [Execution summary](../01%20-%20Test%20Plan/SauceDemo%20-%20Test%20Execution%20Summary.md)

| Field | Details |
| --- | --- |
| Test Case ID | TC004 |
| Test Case Name | Locked User Account |
| Module | Login |
| Test Type | Functional Testing |

## Objective

To verify that the system prevents a locked user account from logging in.

## Preconditions

- The SauceDemo website is accessible.
- The login page is displayed.
- The locked user account credentials are available.

## Test data

- Username: locked_out_user
- Password: secret_sauce

## Test steps

1. Navigate to https://www.saucedemo.com/.
2. Enter locked_out_user in the Username field.
3. Enter secret_sauce in the Password field.
4. Click the Login button.

## Expected result

The system should prevent the locked user from logging in and display an appropriate error message.

## Actual result

The login attempt was rejected, and an error message indicating that the user had been locked out was displayed.

## Test status

**PASS**

## Evidence

[TC004 - Locked User Error.png](../04%20-%20Test%20Evidence/TC004%20-%20Locked%20User%20Error.png)

![TC004 - Locked User Error](../04%20-%20Test%20Evidence/TC004%20-%20Locked%20User%20Error.png)

[Full evidence index](../04%20-%20Test%20Evidence/Evidence%20Index.md)
