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

The saved reports of this run are in [`evidence/`](evidence/).

## Documentation and evidence

| What | Where |
|---|---|
| Test plan (version 0.9) | [`docs/Team 2 - Swag Labs Test plan.docx`](docs/) |
| Test reports: Robot Framework logs and Playwright HTML reports | [`evidence/`](evidence/) – files named by date and test cases, for example `2026-11-29_full-run_robot_log.html` |
| Exploratory session notes and screenshots | [`evidence/EX-01 session/`](evidence/EX-01%20session/), [`evidence/EX-02 session/`](evidence/EX-02%20session/) |
| Lisa's test reports and confirmation sessions | [`evidence/Lisa Test Reports/`](evidence/Lisa%20Test%20Reports/) |
| Test completion report, execution log, defect log and tool comparison | Returned in Canvas (Team 2 Test completion report and Team 2 Test documentation.xlsx) |

GitHub shows the HTML reports as source code. To view one as a report, download the file (or the whole repository) and open it in a browser.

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
- Test run output (`robot/results/`, `playwright/playwright-report/`) is not committed (see `.gitignore`). Reports kept as evidence are copied to `evidence/` with a date and test case name, and linked in the execution log.
- During the project, the team used a shared Microsoft Teams folder for working files and communication.
- Locators use the `data-test` attributes of Swag Labs, for example `[data-test="username"]`.
