# Test evidence index

Eight original, unaltered screenshots are included. Their filenames identify the original test cases; the images show public demonstration website data, not actual transactions. Each image was checked for readability and correspondence to its associated recorded result.

| Test case | Screenshot | What the image shows |
| --- | --- | --- |
| [TC001](../02%20-%20Test%20Cases/TC001%20-%20Login%20Page%20Display.md) | [Login Page Display](TC001%20-%20Login%20Page%20Display.png) | Login interface with Swag Labs branding, both input fields and the login button. |
| [TC002](../02%20-%20Test%20Cases/TC002%20-%20Valid%20User%20Login.md) | [Successful Login](TC002%20-%20Successful%20Login.png) | Products page with six visible product listings; also provides shared supporting context for TC005. |
| [TC003](../02%20-%20Test%20Cases/TC003%20-%20Invalid%20Password%20Login.md) | [Invalid Password Error](TC003%20-%20Invalid%20Password%20Error.png) | Rejected standard-user login with a username/password mismatch message. |
| [TC004](../02%20-%20Test%20Cases/TC004%20-%20Locked%20User%20Account.md) | [Locked User Error](TC004%20-%20Locked%20User%20Error.png) | Locked demo user rejected with the locked-out message. |
| [TC006](../02%20-%20Test%20Cases/TC006%20-%20Add%20Product%20to%20Cart.md) | [Add Product to Cart](TC006%20-%20Add%20Product%20to%20Cart.png) | Backpack appears in the cart with quantity 1 and cart badge 1. |
| [TC008](../02%20-%20Test%20Cases/TC008%20-%20Empty%20Shopping%20Cart.md) | [Empty Shopping Cart](TC008%20-%20Empty%20Shopping%20Cart.png) | Cart interface with no product listings. |
| [TC010](../02%20-%20Test%20Cases/TC010%20-%20Successful%20Checkout.md) | [Checkout Overview](TC010%20-%20Checkout%20Overview.png) | Demo order overview: quantity 1, item \$29.99, tax \$2.40, total \$32.39. |
| [TC010](../02%20-%20Test%20Cases/TC010%20-%20Successful%20Checkout.md) | [Order Confirmation](TC010%20-%20Order%20Confirmation.png) | Checkout completion message and Back Home button. |

## Cases without dedicated screenshots

| Test case | Available documentation |
| --- | --- |
| TC005 — Products Page Display | Recorded actual result; shared supporting evidence in [TC002](TC002%20-%20Successful%20Login.png), which shows six visible product listings. |
| TC007 — Remove Product from Cart | Recorded removal result; TC008 shows an empty cart but does not independently establish the removal action. |
| TC009 — Checkout Required Field Validation | Recorded observations of first name, last name and postal code validation messages. |
| TC011 — Cart Empty After Checkout | Recorded post-checkout cart observation; no dedicated image verifies this sequence. |

A screenshot captures a state, not necessarily the entire sequence of actions. All pass results reflect the original recorded execution, not a fresh retest.

[Return to main README](../README.md)
