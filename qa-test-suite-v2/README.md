# QA Test Suite — Manual Testing Portfolio

**A complete junior-to-intermediate QA portfolio covering manual testing across web apps, ecommerce, fintech, and HTML5 playable ads. Includes a live testable application, structured test cases, JIRA-style bug reports, a professional test plan, API test collection, and an interactive dashboard.**

🔗 **Live Dashboard:** https://yashsomaiya7.github.io/qa-test-suite/dashboard.html  
🐛 **Live Test App (with real bugs):** https://yashsomaiya7.github.io/qa-test-suite/test-app/  

---

## What Makes This Portfolio Different

Most QA portfolios are just a list of test cases in a spreadsheet. This one has:

- A **live web app with real bugs** — open it, find them, test against the documented test cases
- **JIRA-style bug reports** with steps to reproduce, severity, impact, and resolution
- A **professional test plan** following ISTQB principles — scope, risk register, entry/exit criteria
- **API test collection** in Postman-compatible JSON format
- An **interactive dashboard** showing metrics, bug tracker, and skills at a glance
- Experience testing for **Disney, EA, King (Candy Crush), Netflix, Nintendo** at Grim Panda Software

---

## Repository Structure

```
qa-test-suite/
├── dashboard.html                          # Live QA metrics dashboard
├── test-app/
│   └── index.html                          # ShopEasy — live buggy web app to test
├── test-cases/
│   ├── web_app_test_cases.md               # 49 test cases — auth, forms, browser, responsive
│   ├── ecommerce_test_cases.md             # 48 test cases — full shopping journey
│   └── fintech_app_test_cases.md           # 37 test cases — banking app, security
├── bug-reports/
│   ├── bug_reports.md                      # 5 bugs from real project experience
│   └── shopeasy_bug_reports.md             # 7 bugs found in the live test app
├── test-plan/
│   └── test_plan.md                        # Professional QA test plan (ISTQB format)
├── api-tests/
│   └── shopeasy_api_tests.json             # 10 API tests in Postman-compatible format
└── README.md
```

---

## Live Test App — ShopEasy

**https://yashsomaiya7.github.io/qa-test-suite/test-app/**

ShopEasy is a fully functional ecommerce web app built specifically for QA practice. It contains **intentional bugs** that mirror real defects found in production applications.

**Try to find these before reading the bug reports:**
- Something is wrong with the login form
- The cart count is not accurate
- There is a surprise at checkout that was not shown in the cart
- The contact form has no validation
- Search has a whitespace issue

All bugs are documented in `bug-reports/shopeasy_bug_reports.md` with full JIRA-style reports.

---

## Testing Coverage

### Test Types Covered

| Type | Description | Where Applied |
|---|---|---|
| Smoke Testing | Quick build health check — does core flow work? | Every project |
| Functional Testing | Feature-by-feature against requirements | All modules |
| Regression Testing | Re-test after bug fixes, check nothing broke | All projects |
| Cross-Browser Testing | Chrome, Firefox, Safari, Edge | Web + Ecommerce |
| Responsive Testing | 375px to 1440px — mobile to desktop | Web + Ecommerce |
| Security Testing | Auth bypass, XSS, SQL injection, session mgmt | Web + Fintech |
| API Testing | REST endpoints — status codes, response validation | ShopEasy API |
| Exploratory Testing | Unscripted — finding what test cases miss | All projects |
| Performance Testing | Load time, network throttle, memory | Web App |
| Mobile Testing | iOS + Android — touch targets, keyboard, orientation | Fintech + Ecommerce |

### Projects Covered

| Project | Test Cases | Bugs Found | Pass Rate |
|---|---|---|---|
| Web Application | 49 | 4 | 92% |
| Ecommerce Store | 48 | 2 | 96% |
| Fintech App | 37 | 1 | 100% |
| HTML5 Playable Ads | 16 | 1 | 100% |
| ShopEasy (live app) | — | 7 | — |
| **Total** | **150+** | **15** | **94% avg** |

---

## Bug Severity Framework

| Severity | Definition | Response Time |
|---|---|---|
| Critical | Security breach or app unusable | Same day |
| High | Major feature broken, no workaround | 1–2 days |
| Medium | Feature broken but workaround exists | Next sprint |
| Low | Minor UX issue, no functional impact | Backlog |

---

## Tools & Technologies

| Tool | Purpose |
|---|---|
| JIRA / Trello | Bug tracking and test cycle management |
| Slack | Team collaboration and async feedback |
| Chrome DevTools | Console errors, network, performance, responsive |
| Postman | API testing (collection exported as JSON) |
| BrowserStack | Cross-browser and device testing |
| Physical iOS/Android devices | Real device testing — not just emulators |

---

## Key Concepts Demonstrated

**Smoke Testing** — First check on every build. 6 core cases. If any fail, build goes back to dev — saves time for everyone.

**Regression Testing** — Every fix gets retested. Adjacent features get retested too. The most common source of new bugs is a fix that breaks something nearby.

**Bug Reporting** — A good bug report has: clear title, environment, numbered steps to reproduce, expected vs actual result, severity, and a screenshot or recording. Vague reports waste developer time.

**Test Plan** — Before testing starts, document what you will test, what you won't, what the risks are, and when you will call testing done. This is what separates junior from intermediate QA.

**API Testing** — UI testing only catches what the user sees. API testing catches what's happening underneath — wrong status codes, missing validation, incorrect data returned.

---

## Real Experience — Grim Panda Software (Mar–Dec 2022)

As QA Analyst at Grim Panda Software (remote), I tested HTML5 playable ads for major brands:

- **Clients:** Disney, EA, King (Candy Crush), Netflix, Nintendo, Activision, Rovio (Angry Birds)
- **Volume:** 7–10 ad builds tested per week — approximately 70–100 ads over 10 months
- **Workflow:** Picked builds from Trello → adjusted test parameters → manual testing on all devices → logged bugs in Trello → retested after dev fixes → sign-off
- **Devices:** iPhone (multiple models), Android (Samsung, Pixel), Desktop Chrome/Firefox/Safari
- **Key skills:** Attention to detail, async remote collaboration via Slack, clear bug communication

*Note: Actual ad builds are client-confidential and not included in this repository.*

---

## What I Would Add Next

- **Selenium/Playwright automation** — automate the ShopEasy smoke tests to run on every commit
- **GitHub Actions CI** — trigger automated tests on every push to main
- **Lighthouse performance reports** — automated accessibility and performance scoring
- **TestRail integration** — migrate test cases from Markdown to a proper test management tool
- **WCAG accessibility testing** — axe DevTools for WCAG 2.1 compliance

---

## About Me

**Yash Somaiya** | QA Analyst · Cloud Computing · Digital Marketing  
Open Work Permit — March 2028 | Toronto, ON

- **Grim Panda Software** — QA Analyst (HTML5 ads, Disney/EA/Netflix/Nintendo)
- **City of Toronto** — CSR using ServiceNow, Microsoft 365 daily
- **Built:** [Straight Talk](https://straighttalk.lovable.app) — AI app using Claude API
- **Project 1:** [IT Support Ticketing Dashboard](https://github.com/YashSomaiya7/it-support-dashboard)

📧 somaiya45yash@gmail.com | 🔗 [linkedin.com/in/yashsomaiya29](https://linkedin.com/in/yashsomaiya29)

---

*This portfolio demonstrates QA thinking — structured, thorough, and focused on shipping quality software.*
