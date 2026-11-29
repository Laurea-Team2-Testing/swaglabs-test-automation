# Swag Labs test automation – Team 2

Functional test automation for the Swag Labs demo web shop (https://www.saucedemo.com), written in **Robot Framework** and in **Playwright with TypeScript**. Every test case is implemented in both tools so that the two approaches can be compared on the same tests.

## Group

| | |
|---|---|
| Course | Fundamentals of Functional Testing, TO00CD53-3002, Laurea University of Applied Sciences |
| Team | Team 2 |
| Members | Johnny Kuoppala, Lisa Shakya |
| Teachers | Kalpana Rathod, Matti Oosi |

The team originally had three members and continued with two. Both members used both tools; the work was divided by workflow:

| Member | Test cases | Workflows |
|---|---|---|
| Lisa Shakya | TC-01 – TC-07 | Login, sorting, product details |
| Johnny Kuoppala | TC-08 – TC-15 | Logout and protected pages, Reset App State, cart, checkout, end-to-end purchase |

## The two projects

| Project | Folder | Instructions |
|---|---|---|
| Robot Framework Testing Project | [`robot/`](robot/) | [robot/README.md](robot/README.md) |
| Playwright Testing Project | [`playwright/`](playwright/) | [playwright/README.md](playwright/README.md) |

<!-- TEST STRATEGY: Lisa adds the "Test strategy" section here (from the Team 2 Test plan). -->

## Test cases

The same 15 test cases are automated in both projects. TC-02 uses `locked_out_user`; all other tests use `standard_user`.

| ID | Test case | Type | Priority | Owner |
|---|---|---|---|---|
| TC-01 | Valid login with standard_user | Positive | High | Lisa |
| TC-02 | Locked-out user cannot log in | Negative | High | Lisa |
| TC-03 | Login with wrong password | Negative | High | Lisa |
| TC-04 | Login with empty username or password | Negative | Medium | Lisa |
| TC-05 | Sort products by price, low to high | Positive | Medium | Lisa |
| TC-06 | Sort products by name, Z to A | Positive | Low | Lisa |
| TC-07 | Product details match the product list | Positive | Medium | Lisa |
| TC-08 | Logout and protected page access | Positive + negative | High | Johnny |
| TC-09 | Reset App State clears the cart | Positive | Low | Johnny |
| TC-10 | Add products to cart | Positive | High | Johnny |
| TC-11 | Remove a product from the cart | Positive | Medium | Johnny |
| TC-12 | Complete a purchase end to end | Positive | High | Johnny |
| TC-13 | Checkout required-field validation (data-driven) | Negative | High | Johnny |
| TC-14 | Order overview totals are correct | Positive | Medium | Johnny |
| TC-15 | Cancel checkout keeps the cart | Positive | Low | Johnny |

Two exploratory sessions (EX-01 with `problem_user`, EX-02 with `visual_user`) were done manually and are not part of the automated suites.

## Results

Final regression run from `main` on 29.11.2026 (Chromium, Windows 11):

| Project | Result | Run time |
|---|---|---|
| Robot Framework | 15 / 15 passed | 15.7 s |
| Playwright | 17 / 17 passed (TC-13 runs as three tests) | 4.0 s |

The test plan, execution log, defect log, exploratory session notes and saved test reports are stored in Microsoft Teams: Functional Testing Team 2 → General channel → Shared files.

## Tool versions

| Tool | Version |
|---|---|
| Python | 3.14.7 |
| Robot Framework | 7.5.1 |
| Robot Framework Browser library | 21.0.0 |
| Node.js | 26.13.0 |
| Playwright (@playwright/test) | 1.65.1 |
| Browser | Chromium |

## Getting started

```
git clone https://github.com/Laurea-Team2-Testing/swaglabs-test-automation.git
```

Requirements: Python 3.14, Node.js, Git and Visual Studio Code. When the folder is opened in VS Code, it suggests the Playwright and RobotCode extensions. Setup and run commands for each tool are in [robot/README.md](robot/README.md) and [playwright/README.md](playwright/README.md).

## Way of working

- Each member works on their own branch, for example `lisa/products-authentication` or `johnny/checkout`, and in their own test files to avoid merge conflicts.
- Changes go to `main` through pull requests.
- Generated reports are not committed (see `.gitignore`). Reports used as evidence are copied to the evidence folder in Teams and linked in the execution log.
- Locators use the `data-test` attributes of Swag Labs, for example `[data-test="username"]`.
