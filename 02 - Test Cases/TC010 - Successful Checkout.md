# TC010 – Successful Checkout

[Return to project README](../README.md) | [Execution summary](../01%20-%20Test%20Plan/SauceDemo%20-%20Test%20Execution%20Summary.md)

| Field | Details |
| --- | --- |
| Test Case ID | TC010 |
| Test Case Name | Successful Checkout |
| Module | Checkout |
| Test Type | Functional Testing |

## Objective

To verify that a user can successfully complete the checkout process after providing the required information.

## Preconditions

- The SauceDemo website is accessible.
- The user has successfully logged in.
- At least one product has been added to the shopping cart.

## Test data

- First Name: John
- Last Name: Smith
- Postal Code: 4001
- Product: Sauce Labs Backpack

## Test steps

1. Log in using valid demo credentials if not already logged in.
2. Ensure the Sauce Labs Backpack is in the shopping cart (add it if needed).
3. Open the shopping cart.
4. Click the Checkout button.
5. Enter John in the First Name field.
6. Enter Smith in the Last Name field.
7. Enter 4001 in the Postal Code field.
8. Click Continue.
9. Review the Checkout Overview page.
10. Click Finish.
11. Observe the order confirmation page.

## Expected result

The system should accept the checkout information, display the order overview, and successfully complete the checkout process with an order confirmation message.

## Actual result

- The checkout process completed successfully.

The Checkout Overview displayed:

- Item: Sauce Labs Backpack
- Quantity: 1
- Item Total: \$29.99
- Payment Information: SauceCard #31337
- Shipping Information: Free Pony Express Delivery
- Tax: \$2.40
- Total: \$32.39

After clicking Finish, the system displayed:

- Checkout: Complete!
- Thank you for your order!
- The Back Home button was also displayed.

## Test status

**PASS**

## Evidence

[TC010 - Checkout Overview.png](../04%20-%20Test%20Evidence/TC010%20-%20Checkout%20Overview.png)

![TC010 - Checkout Overview](../04%20-%20Test%20Evidence/TC010%20-%20Checkout%20Overview.png)

[TC010 - Order Confirmation.png](../04%20-%20Test%20Evidence/TC010%20-%20Order%20Confirmation.png)

![TC010 - Order Confirmation](../04%20-%20Test%20Evidence/TC010%20-%20Order%20Confirmation.png)

[Full evidence index](../04%20-%20Test%20Evidence/Evidence%20Index.md)

## Notes

This was a demonstration checkout on the SauceDemo test website. No real payment or purchase was made.
