# TC003 – Invalid Password Login

[Return to project README](../README.md) | [Execution summary](../01%20-%20Test%20Plan/SauceDemo%20-%20Test%20Execution%20Summary.md)

| Field | Details |
| --- | --- |
| Test Case ID | TC003 |
| Test Case Name | Invalid Password Login |
| Module | Login |
| Test Type | Functional Testing |

## Objective

To verify that the system prevents users from logging in when an incorrect password is entered.

## Preconditions

- The SauceDemo website is accessible.
- The login page is displayed.
- A valid username is available.

## Test data

- Username: standard_user
- Password: incorrect_password

## Test steps

1. Navigate to https://www.saucedemo.com/.
2. Enter standard_user in the Username field.
3. Enter an incorrect password.
4. Click the Login button.

## Expected result

The system should reject the login attempt and display an appropriate error message.

## Actual result

The login attempt was rejected, and an error message was displayed indicating that the username or password did not match.

## Test status

**PASS**

## Evidence

[TC003 - Invalid Password Error.png](../04%20-%20Test%20Evidence/TC003%20-%20Invalid%20Password%20Error.png)

![TC003 - Invalid Password Error](../04%20-%20Test%20Evidence/TC003%20-%20Invalid%20Password%20Error.png)

[Full evidence index](../04%20-%20Test%20Evidence/Evidence%20Index.md)
