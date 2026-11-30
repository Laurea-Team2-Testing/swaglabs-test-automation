# Playwright Testing Project – Swag Labs (Team 2)

Automated functional tests for the Swag Labs demo web shop (https://www.saucedemo.com), written with Playwright and TypeScript.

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

The same test cases are also implemented in the [Robot Framework project](../robot/). The repository's [main README](../README.md) has an overview of both projects.

## Getting the code

```
git clone https://github.com/Laurea-Team2-Testing/swaglabs-test-automation.git
cd swaglabs-test-automation/playwright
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
playwright/
├── package.json            Dependencies and npm scripts
├── playwright.config.ts    Base URL, browser, reporter, screenshots and traces
├── tsconfig.json
├── pages/
│   ├── LoginPage.ts        Page object for the login page
│   └── ProductsPage.ts     Page object for the products page
├── test-data/
│   └── users.ts            Shared test data (users and password)
└── tests/
    ├── auth.spec.ts        TC-01 – TC-04  (Lisa)
    ├── products.spec.ts    TC-05 – TC-07  (Lisa)
    ├── session.spec.ts     TC-08 – TC-09  (Johnny)
    ├── cart.spec.ts        TC-10 – TC-11  (Johnny)
    └── checkout.spec.ts    TC-12 – TC-15  (Johnny)
```

## Test cases

| ID | Test case | Type | File |
|---|---|---|---|
| TC-01 | Valid login with standard_user | Positive | `auth.spec.ts` |
| TC-02 | Locked-out user cannot log in | Negative | `auth.spec.ts` |
| TC-03 | Login with wrong password | Negative | `auth.spec.ts` |
| TC-04 | Login with empty username or password | Negative | `auth.spec.ts` |
| TC-05 | Sort products by price, low to high | Positive | `products.spec.ts` |
| TC-06 | Sort products by name, Z to A | Positive | `products.spec.ts` |
| TC-07 | Product details match the product list | Positive | `products.spec.ts` |
| TC-08 | Logout and protected page access | Positive + negative | `session.spec.ts` |
| TC-09 | Reset App State clears the cart | Positive | `session.spec.ts` |
| TC-10 | Add products to cart | Positive | `cart.spec.ts` |
| TC-11 | Remove a product from the cart | Positive | `cart.spec.ts` |
| TC-12 | Complete a purchase end to end | Positive | `checkout.spec.ts` |
| TC-13 | Checkout required-field validation (data-driven) | Negative | `checkout.spec.ts` |
| TC-14 | Order overview totals are correct | Positive | `checkout.spec.ts` |
| TC-15 | Cancel checkout keeps the cart | Positive | `checkout.spec.ts` |

TC-13 runs as three tests, one per data row, so the report shows 17 tests for the 15 test cases.

## How the tests are built

**Page objects.** Repeated page interactions are in reusable classes in `pages/`:

| Page object | What it provides |
|---|---|
| `LoginPage` | Locators for the login form and error message; `goto()` and `login(username, password)`, where the password defaults to the shared `PASSWORD` |
| `ProductsPage` | Locators for the sort menu, product names and prices; `sortBy()`, `getProductNames()`, `getProductPrices()`, `openBackpackDetails()`, `backToProducts()` |

**Variables and test data.** Shared test data is in `test-data/users.ts` (`PASSWORD` and `USERS.standard`, `USERS.lockedOut`, …). Data used by one file is defined at the top of that file, for example the customer data `CUSTOMER` in `checkout.spec.ts`. The base URL is set once in `playwright.config.ts`, so tests open pages with a relative path, for example `page.goto('/inventory.html')`.

**Data-driven test.** TC-13 loops over `REQUIRED_FIELD_CASES`, three data rows (all fields empty, first name only, first and last name only), each with its own expected error message. TC-04 checks three empty-credential combinations.

**Locators.** Locators use the `data-test` attributes of Swag Labs, for example `page.locator('[data-test="checkout"]')`, so they do not depend on layout or styling.

**Assertions.** Every test checks the actual result with Playwright's `expect`, for example:

```ts
await expect(page).toHaveURL(/checkout-complete\.html/);
await expect(page.locator('[data-test="complete-header"]')).toHaveText('Thank you for your order!');
await expect(loginPage.error).toHaveText('Epic sadface: Sorry, this user has been locked out.');
await expect(page.locator('[data-test="shopping-cart-badge"]')).toHaveCount(0);
```

**Positive and negative tests.** Positive tests check that a workflow succeeds with valid input (login, sorting, cart, purchase). Negative tests check that invalid input is rejected with the correct error message: a locked-out user (TC-02), a wrong password (TC-03), empty credentials (TC-04), empty checkout fields (TC-13) and opening the shop after logging out (TC-08).

**Configuration.** `playwright.config.ts` runs the tests in Chromium, in parallel, and saves a screenshot and a trace when a test fails.

## Setup (Windows)

Requirements: Node.js (tested with 26.13.0) and VS Code with the Playwright extension. The Playwright version (1.65.1) is set in `package.json`.

In the `playwright` folder:

```
npm install
npx playwright install chromium
```

## Running the tests

In the `playwright` folder:

```
npm test
```

| To do this | Run |
|---|---|
| Watch the browser while the tests run | `npm run test:headed` |
| Open Playwright UI mode | `npm run test:ui` |
| Run one file | `npx playwright test tests/cart.spec.ts` |
| Run one test case | `npx playwright test -g "TC-13"` |
| Open the HTML report | `npm run report` |

The HTML report is saved to `playwright-report/index.html`.

## Latest result

Full run from `main` on 29.11.2026: **17 / 17 passed in 4.0 s** (15 test cases; Chromium, Windows 11, Playwright 1.65.1).
