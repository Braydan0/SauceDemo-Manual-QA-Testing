# Software QA Testing Project — SauceDemo

A personal demonstration project showcasing manual functional testing of a public e-commerce demo website. The project covers test planning, test case design and execution, comparison of expected and actual outcomes, and evidence-based reporting.

**Application under test:** [SauceDemo](https://www.saucedemo.com/)  
**Testing type:** Manual functional testing  
**Environment:** Windows PC and web browser (exact versions and original execution date were not recorded).

## Recorded test results

| Executed | Passed | Failed | Recorded defects | Pass rate |
| ---: | ---: | ---: | ---: | ---: |
| 11 | 11 | 0 | 0 | 100% |

The 11 original test cases are recorded as PASS. Negative scenarios passed because the application correctly rejected invalid or locked-out logins and missing checkout fields. This does not establish that untested parts of the application are defect-free.

## Portfolio documents

Start with the portfolio PDF for a concise overview, or browse the individual Markdown files below directly on GitHub.

| Deliverable | Open |
| --- | --- |
| Combined QA portfolio | [View PDF](SauceDemo%20QA%20Portfolio.pdf) |
| Project overview | [View MD](QA%20Project%20Overview.md) |
| QA test plan | [View MD](01%20-%20Test%20Plan/SauceDemo%20-%20QA%20Test%20Plan.md) |
| Test execution summary | [View MD](01%20-%20Test%20Plan/SauceDemo%20-%20Test%20Execution%20Summary.md) |
| Defect summary report | [View MD](03%20-%20Bug%20Reports/SauceDemo%20-%20Defect%20Summary%20Report.md) |
| Test evidence index | [View MD](04%20-%20Test%20Evidence/Evidence%20Index.md) |

## Test case and evidence matrix

| ID | Test scenario | Result | Individual test case | Evidence |
| --- | --- | --- | --- | --- |
| TC001 | Login Page Display | PASS | [View test case](02%20-%20Test%20Cases/TC001%20-%20Login%20Page%20Display.md) | [Screenshot](04%20-%20Test%20Evidence/TC001%20-%20Login%20Page%20Display.png) |
| TC002 | Valid User Login | PASS | [View test case](02%20-%20Test%20Cases/TC002%20-%20Valid%20User%20Login.md) | [Screenshot](04%20-%20Test%20Evidence/TC002%20-%20Successful%20Login.png) |
| TC003 | Invalid Password Login | PASS | [View test case](02%20-%20Test%20Cases/TC003%20-%20Invalid%20Password%20Login.md) | [Screenshot](04%20-%20Test%20Evidence/TC003%20-%20Invalid%20Password%20Error.png) |
| TC004 | Locked User Account | PASS | [View test case](02%20-%20Test%20Cases/TC004%20-%20Locked%20User%20Account.md) | [Screenshot](04%20-%20Test%20Evidence/TC004%20-%20Locked%20User%20Error.png) |
| TC005 | Products Page Display | PASS | [View test case](02%20-%20Test%20Cases/TC005%20-%20Products%20Page%20Display.md) | [Shared product-page evidence (TC002)](04%20-%20Test%20Evidence/TC002%20-%20Successful%20Login.png); no dedicated capture |
| TC006 | Add Product to Cart | PASS | [View test case](02%20-%20Test%20Cases/TC006%20-%20Add%20Product%20to%20Cart.md) | [Screenshot](04%20-%20Test%20Evidence/TC006%20-%20Add%20Product%20to%20Cart.png) |
| TC007 | Remove Product from Cart | PASS | [View test case](02%20-%20Test%20Cases/TC007%20-%20Remove%20Product%20from%20Cart.md) | Recorded observation; no dedicated capture |
| TC008 | Empty Shopping Cart | PASS | [View test case](02%20-%20Test%20Cases/TC008%20-%20Empty%20Shopping%20Cart.md) | [Screenshot](04%20-%20Test%20Evidence/TC008%20-%20Empty%20Shopping%20Cart.png) |
| TC009 | Checkout Required Field Validation | PASS | [View test case](02%20-%20Test%20Cases/TC009%20-%20Checkout%20Required%20Field%20Validation.md) | Recorded observation; no dedicated capture |
| TC010 | Successful Checkout | PASS | [View test case](02%20-%20Test%20Cases/TC010%20-%20Successful%20Checkout.md) | [Overview](04%20-%20Test%20Evidence/TC010%20-%20Checkout%20Overview.png) · [Order confirmation](04%20-%20Test%20Evidence/TC010%20-%20Order%20Confirmation.png) |
| TC011 | Cart Empty After Checkout | PASS | [View test case](02%20-%20Test%20Cases/TC011%20-%20Cart%20Empty%20After%20Checkout.md) | Recorded observation; no dedicated capture |

Eight original screenshots are available across seven test cases. TC005 has shared supporting evidence from TC002; TC007, TC009 and TC011 rely on their documented actual results. No additional screenshots or test outcomes have been fabricated.

## Test evidence preview

**TC010 - recorded successful demo checkout**

![Order confirmation](04%20-%20Test%20Evidence/TC010%20-%20Order%20Confirmation.png)

[Browse all original screenshots](04%20-%20Test%20Evidence/Evidence%20Index.md)

## Skills demonstrated

- Manual functional testing and test planning
- Positive and negative test-case design
- Test setup, test execution, and expected vs. actual result comparison
- Authentication, cart and checkout validation
- Defect summary reporting and test evidence organisation

## Scope and approach

The manual tests used the public standard and locked demo accounts and fictional checkout details. The tester compared the site's observed behaviour against predefined expected results. Real purchases, payment processing, backend database testing and production security testing were outside the scope. No real financial transaction was made.

## Repository structure

```text
README.md
SauceDemo QA Portfolio.pdf
QA Project Overview.md
01 - Test Plan/
02 - Test Cases/
03 - Bug Reports/
04 - Test Evidence/
```

The original recorded results and screenshots are retained. The portfolio review standardised the documentation layout, reconciled the product-count inconsistency in TC005, clarified test setup, added an evidence matrix and converted the documents to Markdown for GitHub, with a single combined portfolio PDF. It was a documentation review, not a new execution of the website tests.
