# TC007 – Remove Product from Cart

[Return to project README](../README.md) | [Execution summary](../01%20-%20Test%20Plan/SauceDemo%20-%20Test%20Execution%20Summary.md)

| Field | Details |
| --- | --- |
| Test Case ID | TC007 |
| Test Case Name | Remove Product from Cart |
| Module | Shopping Cart |
| Test Type | Functional Testing |

## Objective

To verify that a user can successfully remove a product from the shopping cart.

## Preconditions

- The SauceDemo website is accessible.
- The user has successfully logged in.
- A product has been added to the shopping cart.

## Test data

- Product: Sauce Labs Backpack

## Test steps

1. Log in using valid demo credentials if not already logged in.
2. Ensure the Sauce Labs Backpack is in the shopping cart (add it if needed).
3. Click the shopping cart icon.
4. Locate the Sauce Labs Backpack in the cart.
5. Click the Remove button next to the product.
6. Observe the shopping cart.

## Expected result

The selected product should be removed from the shopping cart, and the cart should no longer display that item.

## Actual result

The Sauce Labs Backpack was successfully removed from the cart page. The product disappeared from the cart listing.

## Test status

**PASS**

## Evidence

No separate screenshot was recorded for this test case.

[Full evidence index](../04%20-%20Test%20Evidence/Evidence%20Index.md)

## Notes

The removal action was verified from the shopping cart page.
