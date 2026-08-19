# Experiment 1: Login Page Testing Using SQA Techniques

## Aim
To test an e-commerce login page by designing test scenarios and test cases, and applying Equivalence Partitioning (EP) and Boundary Value Analysis (BVA).

## Application and tools
- Application under test: EduShop login page
- Bug-reporting tool: Jira
- Testing approach: Manual black-box testing

## Requirements
1. A user must log in using a registered email address and password.
2. The email address must be in a valid email format.
3. The password length must be between 8 and 16 characters.
4. Blank email and password fields must display validation messages.
5. Incorrect credentials must not log the user in.
6. The account must be temporarily locked after 5 failed login attempts.
7. A successful login must open the dashboard.

> The source notes also say “8–16 digits only” in one test scenario. Confirm whether the requirement is about characters or digits before testing.

## Test scenarios
1. Verify login with valid credentials.
2. Verify login with a wrong or unregistered email.
3. Verify login with blank credentials.
4. Verify handling of an invalid email format.
5. Verify account lockout after 5 failed attempts.
6. Verify login with a wrong password.
7. Verify password masking.
8. Verify the Forgot Password link.
9. Verify Remember Me functionality.
10. Verify the password length range of 8–16 characters.

## Equivalence Partitioning (EP)

| Input field | Valid class | Invalid classes | Representative test data |
|---|---|---|---|
| Email | Registered email in a valid format | Blank, malformed, or unregistered email | `<registered-test-email>`, `not-an-email`, blank |
| Password | Correct password with 8–16 characters | Blank, fewer than 8 characters, more than 16 characters, or incorrect password | `<valid-test-password>`, `12345`, `<wrong-password>` |
| Failed attempts | 0–4 failed attempts | 5 or more failed attempts | 4 attempts, 5 attempts |

## Boundary Value Analysis (BVA)

The password-length boundaries are 8 and 16 characters. “Accept” below refers to passing the **length check**, not successfully logging in.

| Length | Boundary condition | Synthetic input | Expected length result |
|---:|---|---|---|
| 7 | Minimum − 1 | `A123456` | Reject |
| 8 | Minimum | `A1234567` | Accept |
| 9 | Minimum + 1 | `A12345678` | Accept |
| 15 | Maximum − 1 | `A12345678901234` | Accept |
| 16 | Maximum | `A123456789012345` | Accept |
| 17 | Maximum + 1 | `A1234567890123456` | Reject |

## Detailed test cases

The results below are transcribed from the notebook. Recheck them during a new test run before publishing them as current results.

| Test case ID | Test scenario | Main test data | Expected result | Result recorded in the source | Status recorded |
|---|---|---|---|---|---|
| TC_LOGIN_001 | Login with valid credentials | `<registered-test-email>`, `<valid-test-password>` | Dashboard opens | Dashboard open in the test table; Jira report says the dashboard did not open | **Conflict—retest** |
| TC_LOGIN_002 | Login with a wrong password | Registered test email, `<wrong-password>` | Error message; no dashboard access | Error message displayed | Pass |
| TC_LOGIN_003 | Login with blank email | Blank email, test password | Required-field validation message | Blank email accepted | Fail |
| TC_LOGIN_004 | Login with blank password | Test email, blank password | Required-field validation message | Blank password accepted | Fail |
| TC_LOGIN_005 | Enter an invalid email format | `not-an-email`, test password | Invalid-email-format message | Invalid email accepted | Fail |
| TC_LOGIN_006 | Verify password masking | Test password | Password characters are masked | Characters were masked | Pass |
| TC_LOGIN_007 | Verify account lockout | Wrong password submitted 5 times | Account-locked message after the fifth failed attempt | No lock after 5 attempts | Fail |
| TC_LOGIN_008 | Verify Remember Me | Checkbox selected with test account | Remember Me works as specified | Credentials recorded as remembered | Pass |

## Retesting checklist
- Retest TC_LOGIN_003 and TC_LOGIN_004 to verify required-field messages.
- Retest TC_LOGIN_005 to verify invalid email formats are rejected.
- Retest TC_LOGIN_007 to verify the account is locked after 5 failed attempts.

## Regression checklist
- Verify valid credentials still open the dashboard.
- Verify password masking still works.
- Verify the Forgot Password link and Remember Me function work.
- Verify the user can log out safely.

## Jira defect recorded in the source
**Summary:** Login button does not redirect the user to the dashboard after entering valid credentials.

- **Expected result:** The user is authenticated and redirected to the dashboard or home page.
- **Actual result:** The user remains on the login page and the dashboard does not open.
- **Environment shown:** Windows 11, Google Chrome, EduShop Login Page, build v1.0.3.
- **Impact:** The user cannot access the dashboard.

This Jira report conflicts with the Pass result recorded for TC_LOGIN_001. Retest the login and update the test case and Jira issue with the verified result.

## Conclusion
Black-box testing was used to check the login page through its user interface without examining its source code. Equivalence Partitioning helped group input types, while Boundary Value Analysis checked password-length edge cases. Jira was used to record defects by comparing expected and actual results.