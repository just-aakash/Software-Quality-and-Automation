# Experiment 03: Test Execution Lifecycle

## Title
Execute test cases in a lifecycle: plan a release, execute test cycles, log and track defects, and generate test reports.

## Objective
To plan a release, execute test cases, track defects, and generate a final test report for a demo e-commerce application.

## Application and tools
- **Application under test:** Demo e-commerce website
- **Test management:** Jira with Zephyr Advanced, as shown in the source
- **Testing approach:** Manual testing
- **Testing types:** Smoke/sanity, functional, and regression testing

> Use an authorized test application and test accounts. Perform payment tests only in a payment sandbox with provider-approved test data.

## Modules covered
- Login
- Registration
- Product search
- Cart
- Checkout and payment

## Release plan from the source

| Planning item | Value recorded |
|---|---|
| Release name | ShopEase release 2.0 |
| Build version | v2.1.5 |
| Testing type | Smoke, functional, and regression |
| Environment | Windows 12, Microsoft Edge, and a demo-shop website |

These are values written in the source, not verified details of a new test run. Record the actual operating system, browser, URL, release, and build used in your environment.

## Roles and responsibilities

| Role | Responsibility |
|---|---|
| Tester | Execute test cases and report defects |
| Developer | Resolve reported issues |
| Test lead | Track progress and risks |
| Client | Approve or reject the release |

## Scope

### In scope
- Login page
- Registration page
- Product search
- Cart functionality
- Checkout and payment page

### Out of scope
- Admin panel
- Mobile responsiveness
- Load testing
- Penetration testing
- Third-party API testing

## Entry criteria
- Test environment is ready.
- Requirements are finalized.
- Test data is prepared.
- The build is accessible.

## Exit criteria
- All planned test cases have been run.
- No critical defects remain unresolved.
- Regression testing is complete.
- The report has been signed off.

## Test cases

The IDs and scenarios below follow the handwritten test-case list. Test data is represented by placeholders rather than personal information or credentials.

| ID | Module | Scenario | Test data | Expected result |
|---|---|---|---|---|
| TC-01 | Login | Log in with valid credentials | Registered test account | User reaches the home page |
| TC-02 | Login | Log in with an incorrect password | Registered test email and wrong password | Login is rejected with an error |
| TC-03 | Login | Log in with an invalid email | Invalid or unregistered test email | Login is rejected with an error |
| TC-04 | Registration | Sign up with an already registered email | Existing test email | Duplicate-email error is displayed |
| TC-05 | Registration | Sign up a new user | New authorized test email | New test account is created |
| TC-06 | Cart | Add an item to the cart | Test product | Product appears in the cart |
| TC-07 | Cart | Decrease quantity below zero | Product in the cart | Quantity does not become negative |
| TC-08 | Login | Check Remember Me | Test account and selected checkbox | Remember Me behaves as specified |
| TC-09 | Payment | Checkout with valid test payment data | Approved sandbox test data | Test order confirmation appears |
| TC-10 | Payment | Checkout with expired test payment data | Approved expired sandbox test data | Payment is declined or validation appears |

The source scope includes product search, but the handwritten table has no dedicated search case. Add a search test to your own plan if this module must be covered.

## Test cycles recorded in the source

| Cycle | Name | Release and build written in cycle sheet |
|---|---|---|
| Cycle 101 | Sanity testing | Release 1.0, build v1.1.5 |
| Cycle 102 | Full testing | Release 1.0, build v1.1.5 |

The release/build values in this cycle sheet differ from those in the release plan. Confirm and use the actual values for your run.

## Execution summary recorded in the source

The handwritten execution sheet records:
- Total: **10**
- Passed: **8**
- Failed: **2**
- Defect references: **DEF-10** and **DEF-11**

The source's report screenshot separately shows **16 completed executions, 12 passes, and 4 failures**. Its conclusion says three cases failed. The relationship between these counts is not explained, so they should not be combined into one result.

The execution sheet also appears to swap the TC-04 and TC-05 signup scenarios compared with the test-case list. Confirm the test scenario before linking a defect to either ID.

## Defect lifecycle

Example lifecycle shown in the source:

**New → Assigned → In Progress → Fixed → Retest → Verification Done**

Actual Jira status names depend on the project's workflow.

## Retesting and regression

### Retesting
After a fix is deployed, rerun the specific failed case using the same conditions and test data. Record the new result and evidence.

The source mentions retesting TC-02, although its execution sheet marks TC-02 as passed. Confirm the affected case and defect before retesting.

### Regression
Recheck:
- Valid login
- Registration
- Cart
- Payment flow in a sandbox
- Product search, if included in the test plan

## Release decision recorded in the source
**Not ready for release:** a critical login defect was recorded as open and regression testing was pending.

For a new run, base the decision on the actual open defects, completed regression testing, exit criteria, and required approval.

## Conclusion
The experiment demonstrates release planning, test-cycle execution, defect tracking, retesting, regression testing, and reporting for an e-commerce application.