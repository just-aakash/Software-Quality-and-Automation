# Experiment 02: E-commerce Cart and Checkout Testing

## Title
Design and document a test plan and test cases for a sample e-commerce application using Equivalence Partitioning (EP) and Boundary Value Analysis (BVA).

## Objective
To analyze software requirements, design test scenarios, document test cases, apply EP and BVA, and record defects in Jira.

## Application and tools
- **Application under test:** Sample e-commerce cart and checkout application
- **Test approach:** Manual testing
- **Test techniques:** Equivalence Partitioning and Boundary Value Analysis
- **Bug-tracking tool:** Jira

> Use an authorized demo or sandbox. Do not place a real order or enter payment details on a live store.

## Requirements
1. A user can order a minimum of 1 and a maximum of 10 units of one product per transaction.
2. A quantity below 1 or above 10 should display an invalid-quantity message.
3. A registered, active promo code, such as `SAVE20`, should apply a discount.
4. An unregistered, invalid, or expired promo code should display an invalid-promo-code message.
5. The source notes also say a blank promo code should display an error. Confirm this expected behavior with your instructor, since another scenario asks to test checkout with the promo-code field left blank.

## Test plan

| Test plan item | Details |
|---|---|
| What to test | Product quantity, promo codes, cart, and checkout |
| Who will test | Tester |
| How to test | Manual testing |
| Techniques | EP and BVA |
| Expected result | Valid input is accepted; invalid input is rejected with validation |
| Bug-tracking tool | Jira |

## Equivalence Partitioning

| Input field | Valid class | Invalid classes | Representative test data |
|---|---|---|---|
| Quantity | Whole-number values from 1 to 10 | Below 1, above 10, blank, alphabetic or non-numeric input | Valid: `5`; Invalid: `0`, `15`, blank, `abc` |
| Promo code | Registered and active code | Unregistered, expired, or blank code | Valid: `SAVE20`; Invalid: `WRONG`, `XYZ99`, blank |

## Boundary Value Analysis: Quantity

| Quantity | Boundary condition | Expected result |
|---:|---|---|
| 0 | Minimum − 1 | Reject |
| 1 | Minimum | Accept |
| 2 | Minimum + 1 | Accept |
| 9 | Maximum − 1 | Accept |
| 10 | Maximum | Accept |
| 11 | Maximum + 1 | Reject |

## Test scenarios
1. Verify cart update with a valid quantity from 1 to 10.
2. Verify behavior when quantity is below the minimum.
3. Verify behavior when quantity is above the maximum.
4. Verify behavior when the quantity field is blank.
5. Verify behavior when letters or special characters are entered as quantity.
6. Verify discount application with a valid, active promo code.
7. Verify the error message for an invalid promo code.
8. Verify the error message for an expired promo code.
9. Verify checkout behavior when no promo code is entered.
10. Verify checkout using a valid quantity and valid promo code.

## Detailed test cases

The actual results and statuses below are transcribed from the source experiment. Retest them in your own environment before treating them as current results.

| Test case ID | Test objective | Test data | Expected result | Result recorded in source | Status recorded |
|---|---|---|---|---|---|
| TC-CART-001 | Verify a valid order quantity | Quantity: `5` | Cart updates successfully | Cart updated successfully | Pass |
| TC-CART-002 | Verify quantity below minimum | Quantity: `0` | Invalid-quantity message appears | “Invalid Qty” error appeared | Pass |
| TC-CART-003 | Verify quantity above maximum | Quantity: `11` | Invalid-quantity message appears | Quantity 11 was accepted and the cart updated | Fail |
| TC-CART-004 | Verify a valid promo code | Code: `SAVE20` | Discount is applied to the total | Discount was applied | Pass |
| TC-CART-005 | Verify an invalid promo code | Code: `WRONG` | Invalid-promo-code message appears | Invalid-promo-code message appeared | Pass |

## Additional tests to perform
- Leave the quantity field blank and update the cart.
- Try entering `abc` and an appropriate special character as the quantity.
- Test an expired code provided for the test environment.
- Test a blank promo field after confirming the expected behavior.
- Test checkout only in an authorized sandbox; do not submit a real order.

Record the actual result, pass/fail status, and evidence for each test.

## Retesting checklist
- Retest TC-CART-003 with quantity `11` after a fix. It should be rejected.
- Retest alphabetic input in the quantity field and confirm it is blocked or rejected.

## Regression checklist
- Verify quantities from 1 to 10 still update the cart correctly.
- Verify promo-code functionality still works after a quantity-validation fix.

## Jira defect recorded in the source

**Summary:** System accepts order quantity greater than the maximum limit of 10.

**Steps to reproduce:**
1. Open the test application.
2. Add a product to the cart.
3. Enter quantity `11`.
4. Select **Update Cart**.

**Expected result:** The system rejects the quantity and displays an invalid-quantity message.

**Actual result recorded in source:** The system accepted quantity 11 and updated the cart total.

**Impact:** The user may be able to order more units than the specified maximum.

## Conclusion
The cart and checkout inputs were tested using Equivalence Partitioning and Boundary Value Analysis. The source experiment records a defect because quantity 11 was accepted instead of being rejected. The defect was reported in Jira.