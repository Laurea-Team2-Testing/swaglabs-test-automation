# Robot Framework Testing Project – Swag Labs (Team 2)

Automated functional tests for the Swag Labs demo web shop (https://www.saucedemo.com), written with Robot Framework and the Browser library.

**Group:** Team 2 – Johnny Kuoppala, Lisa Shakya · Fundamentals of Functional Testing, TO00CD53-3002, Laurea University of Applied Sciences · Teachers: Kalpana Rathod, Matti Oosi

The test strategy, group details and the full test case list are in the [main README](../README.md). The same test cases are also implemented in the [Playwright project](../playwright/).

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

Requirements: Python 3.14 and Node.js (the Browser library runs on Playwright). In VS Code, install the RobotCode extension and select Python 3.14 as the interpreter (Ctrl+Shift+P → Python: Select Interpreter).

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
