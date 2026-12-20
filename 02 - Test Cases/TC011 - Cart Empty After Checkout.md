# TC011 – Cart Empty After Checkout

[Return to project README](../README.md) | [Execution summary](../01%20-%20Test%20Plan/SauceDemo%20-%20Test%20Execution%20Summary.md)

| Field | Details |
| --- | --- |
| Test Case ID | TC011 |
| Test Case Name | Cart Empty After Checkout |
| Module | Checkout / Shopping Cart |
| Test Type | Functional Testing |

## Objective

To verify that the shopping cart is empty after a successful checkout.

## Preconditions

- The SauceDemo website is accessible.
- The user has successfully logged in.
- A product has been added to the shopping cart.
- The checkout process has been completed successfully.

## Test data

- Product: Sauce Labs Backpack

## Test steps

1. Complete checkout successfully using TC010, if not already completed.
2. On the Checkout Complete page, click the Back Home button.
3. Click the shopping cart icon.
4. Observe the shopping cart page.

## Expected result

After a successful checkout, the shopping cart should be empty and should not display the previously purchased product.

## Actual result

After clicking Back Home, the shopping cart was opened. The cart was empty and no products were displayed.

## Test status

**PASS**

## Evidence

No separate screenshot was recorded for this test case.

[Full evidence index](../04%20-%20Test%20Evidence/Evidence%20Index.md)

## Notes

The test confirmed that the product was no longer present in the shopping cart after checkout.
