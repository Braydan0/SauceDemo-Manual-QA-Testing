# TC002 – Valid User Login

[Return to project README](../README.md) | [Execution summary](../01%20-%20Test%20Plan/SauceDemo%20-%20Test%20Execution%20Summary.md)

| Field | Details |
| --- | --- |
| Test Case ID | TC002 |
| Test Case Name | Valid User Login |
| Module | Login |
| Test Type | Functional Testing |

## Objective

To verify that a registered user can successfully log in using valid login credentials.

## Preconditions

- The SauceDemo website is accessible.
- The login page is displayed.
- A valid user account is available.

## Test data

- Username: standard_user
- Password: secret_sauce

## Test steps

1. Navigate to https://www.saucedemo.com/.
2. Enter standard_user in the Username field.
3. Enter secret_sauce in the Password field.
4. Click the Login button.

## Expected result

The user should log in successfully and be redirected to the Products page.

## Actual result

The login was successful. The Products page opened and the available products were displayed.

## Test status

**PASS**

## Evidence

[TC002 - Successful Login.png](../04%20-%20Test%20Evidence/TC002%20-%20Successful%20Login.png)

![TC002 - Successful Login](../04%20-%20Test%20Evidence/TC002%20-%20Successful%20Login.png)

[Full evidence index](../04%20-%20Test%20Evidence/Evidence%20Index.md)
