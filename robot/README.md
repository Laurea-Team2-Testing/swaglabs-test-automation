# Robot Framework Testing Project – Swag Labs (Team 2)

Automated functional tests for the Swag Labs demo web shop (https://www.saucedemo.com), written with Robot Framework and the Browser library.

## Group

| | |
|---|---|
| Course | Fundamentals of Functional Testing, TO00CD53-3002, Laurea University of Applied Sciences |
| Team | Team 2 |
| Members | Johnny Kuoppala, Lisa Shakya |
| Teachers | Kalpana Rathod, Matti Oosi |

Both members implemented their own test cases in both Robot Framework and Playwright:

| Member | Test cases | Workflows |
|---|---|---|
| Lisa Shakya | TC-01 – TC-07 | Login, sorting, product details |
| Johnny Kuoppala | TC-08 – TC-15 | Logout and protected pages, Reset App State, cart, checkout, end-to-end purchase |

The same test cases are also implemented in the [Playwright project](../playwright/). The repository's [main README](../README.md) has an overview of both projects.

## Getting the code

```
git clone https://github.com/Laurea-Team2-Testing/swaglabs-test-automation.git
cd swaglabs-test-automation/robot
```

## Test strategy

Summary of the test strategy in the Team 2 Test plan (the strategy sections of the plan were written by Lisa Shakya).

**Application under test.** Swag Labs (https://www.saucedemo.com) is a demo web shop for practising test automation. A user logs in, browses six products, sorts them, opens product details, adds products to the cart and completes a three-step checkout. There is no real payment or back end.

**Primary users.** Online shoppers who want to find and buy products quickly. The site also has test accounts with deliberately different behaviour, for example a locked-out user and users with built-in defects.

**Automation objective.** Verify that the main user workflows work correctly, automate them as repeatable regression tests, and compare Robot Framework and Playwright by implementing every automated test case in both tools.

**Important user journeys**

| Journey | What is checked |
|---|---|
| Login | Successful login, wrong password, locked-out user, empty fields |
| Product sorting | Products appear in the correct order by price and by name |
| Product details | Name and price on the details page match the product list |
| Logout | The user returns to the login page and cannot open the shop without logging in |
| Reset App State | The application returns to its initial state and the cart is emptied |
| Shopping and checkout | Products are added and removed, required fields are validated, totals are correct and the purchase completes |

**Scope.** In scope: login, sorting, product details, logout and protected pages, Reset App State, cart and checkout. Out of scope: performance and load testing, security testing, real payments, the internal database, other browsers and mobile devices, the About link (external site), and search and user settings, which Swag Labs does not have.

**Test levels and types.** System testing of the whole site from the user's point of view; functional testing with positive and negative tests; regression testing by re-running the automated suites; and manual exploratory testing of `problem_user` and `visual_user`. Test cases are prioritised High, Medium or Low by how important the feature is and how likely it is to fail.

**Test design techniques.** Equivalence partitioning (user account classes), decision table (login input combinations), boundary values / required fields (checkout fields left empty in turn), state transition (cart and checkout states), use case testing (end-to-end purchase) and error guessing.

**Justification for automation.** Login, sorting, product details, logout, cart and checkout are repeated in every regression cycle and have exact expected results (messages, item counts, totals), so they are automated. The behaviour of `problem_user` and `visual_user` is visual or unpredictable, so it is tested manually in exploratory sessions.

**Assumptions.** The public site stays available and its texts, prices, tax and test accounts do not change during the project. Tests run in Chromium on the members' Windows computers, and each test starts with a fresh browser session.

**Risks**

| Risk | Mitigation |
|---|---|
| Team reduced from three to two members | Smaller test set (15 cases) and clear ownership by workflow |
| Swag Labs site down or changed | Run tests early and often; keep locators and test data in one place |
| Tool installation problems | Install both tools early and run a setup check test first |
| Double workload from two tools | High-priority cases first in both tools |
| Flaky tests caused by timing | Use the tools' auto-waiting instead of fixed sleeps |

## Project structure

```
robot/
├── requirements.txt          Python packages and versions
├── resources/
│   ├── variables.resource    Shared variables and test data (URL, browser, users, password)
│   └── common.resource       Reusable keywords
├── tests/
│   ├── authentication.robot  TC-01 – TC-04  (Lisa)
│   ├── products.robot        TC-05 – TC-07  (Lisa)
│   ├── session.robot         TC-08 – TC-09  (Johnny)
│   ├── cart.robot            TC-10 – TC-11  (Johnny)
│   └── checkout.robot        TC-12 – TC-15  (Johnny)
└── results/                  Reports from a test run (created by the run, not committed)
```

## Test cases

| ID | Test case | Type | File |
|---|---|---|---|
| TC-01 | Valid login with standard_user | Positive | `authentication.robot` |
| TC-02 | Locked-out user cannot log in | Negative | `authentication.robot` |
| TC-03 | Login with wrong password | Negative | `authentication.robot` |
| TC-04 | Login with empty username or password | Negative | `authentication.robot` |
| TC-05 | Sort products by price, low to high | Positive | `products.robot` |
| TC-06 | Sort products by name, Z to A | Positive | `products.robot` |
| TC-07 | Product details match the product list | Positive | `products.robot` |
| TC-08 | Logout and protected page access | Positive + negative | `session.robot` |
| TC-09 | Reset App State clears the cart | Positive | `session.robot` |
| TC-10 | Add products to cart | Positive | `cart.robot` |
| TC-11 | Remove a product from the cart | Positive | `cart.robot` |
| TC-12 | Complete a purchase end to end | Positive | `checkout.robot` |
| TC-13 | Checkout required-field validation (data-driven) | Negative | `checkout.robot` |
| TC-14 | Order overview totals are correct | Positive | `checkout.robot` |
| TC-15 | Cancel checkout keeps the cart | Positive | `checkout.robot` |

Each test has a `[Documentation]` line and tags for its ID and priority, for example `[Tags]    TC-10    high`.

## How the tests are built

**Variables.** Shared values are defined once in `resources/variables.resource`: `${BASE_URL}`, `${BROWSER}`, `${HEADLESS}`, `${PASSWORD}` and the test users (`${STANDARD_USER}`, `${LOCKED_OUT_USER}`, …). Values used by one suite only are in that suite's `*** Variables ***` section, for example the customer data `${FIRST_NAME}`, `${LAST_NAME}` and `${POSTAL_CODE}` in `checkout.robot`. `${HEADLESS}` can be changed from the command line.

**Test data.** The test users and password come from `variables.resource`. TC-13 is data-driven: it uses `[Template]    Checkout Should Show Error` with three data rows (all fields empty, first name only, first and last name only), each with its own expected error message. TC-04 checks three empty-credential combinations.

**Reusable keywords.** `resources/common.resource` holds the keywords every suite uses:

| Keyword | What it does |
|---|---|
| `Open Swag Labs` | Opens a new browser on the login page (used as `Test Setup`) |
| `Log In As` | Logs in with the given user; the password defaults to `${PASSWORD}` |
| `Product List Should Be Shown` | Checks that the product list page is open |

`checkout.robot` adds its own keywords: `Open Checkout Information Page` (used as the setup of TC-13 and TC-15) and `Checkout Should Show Error` (the TC-13 template).

**Assertions.** Every test checks the actual result against the expected one with Browser library assertions, for example:

```
Get Url              contains    /checkout-complete.html
Get Text             [data-test="complete-header"]    ==    Thank you for your order!
Get Text             [data-test="error"]    ==    Epic sadface: Sorry, this user has been locked out.
Get Element Count    [data-test="shopping-cart-badge"]    ==    0
```

**Positive and negative tests.** Positive tests check that a workflow succeeds with valid input (login, sorting, cart, purchase). Negative tests check that invalid input is rejected with the correct error message: a locked-out user (TC-02), a wrong password (TC-03), empty credentials (TC-04), empty checkout fields (TC-13) and opening the shop after logging out (TC-08).

## Setup (Windows)

Requirements: Python 3.14 (tested with 3.14.7) and Node.js (tested with 26.13.0; the Browser library runs on Playwright). Package versions are pinned in `requirements.txt`: Robot Framework 7.5.1 and Browser library 21.0.0. In VS Code, install the RobotCode extension and select Python 3.14 as the interpreter (Ctrl+Shift+P → Python: Select Interpreter).

In the `robot` folder:

```
py -3.14 -m pip install -r requirements.txt
py -3.14 -m Browser.entry init
```

The last command is the same as `rfbrowser init`. It downloads the browsers for the Browser library and takes a few minutes.

## Running the tests

In the `robot` folder:

```
py -3.14 -m robot --outputdir results tests
```

| To do this | Run |
|---|---|
| Watch the browser while the tests run | `py -3.14 -m robot --outputdir results --variable HEADLESS:False tests` |
| Run one suite | `py -3.14 -m robot --outputdir results tests/cart.robot` |
| Run high-priority tests only | `py -3.14 -m robot --outputdir results --include high tests` |
| Run one test case | `py -3.14 -m robot --outputdir results --include TC-13 tests` |

The report is saved to `results/report.html` and the step-by-step log to `results/log.html`.

## Latest result

Full run from `main` on 29.11.2026: **15 / 15 passed in 15.7 s** (Chromium, Windows 11, Robot Framework 7.5.1, Browser library 21.0.0).
