# TC005 – Products Page Display

[Return to project README](../README.md) | [Execution summary](../01%20-%20Test%20Plan/SauceDemo%20-%20Test%20Execution%20Summary.md)

| Field | Details |
| --- | --- |
| Test Case ID | TC005 |
| Test Case Name | Products Page Display |
| Module | Products |
| Test Type | Functional Testing |

## Objective

To verify that the Products page loads correctly after a successful login and displays the available products.

## Preconditions

- The SauceDemo website is accessible.
- A valid demo user account is available.
- The login page is displayed.

## Test data

- Username: standard_user
- Password: secret_sauce

## Test steps

1. Navigate to https://www.saucedemo.com/.
2. Enter the valid login credentials.
3. Click the Login button.
4. Observe the Products page.
5. Check that the available product listings are displayed.

## Expected result

The Products page should load successfully and display the available products with their relevant information.

## Actual result

The Products page opened successfully and available product listings were displayed.

## Test status

**PASS**

## Evidence

No separate screenshot was recorded for TC005. TC002 - Successful Login.png provides shared supporting evidence of the Products page (six visible product listings).

**Shared supporting evidence from TC002 (not a dedicated TC005 capture).**

[TC002 - Successful Login.png](../04%20-%20Test%20Evidence/TC002%20-%20Successful%20Login.png)

![TC002 - Successful Login](../04%20-%20Test%20Evidence/TC002%20-%20Successful%20Login.png)

[Full evidence index](../04%20-%20Test%20Evidence/Evidence%20Index.md)

## Notes

The Products page was also used as the starting point for the cart and checkout test scenarios.
