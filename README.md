# QA Test Suite — Manual Testing Portfolio

**A professional manual QA test suite covering web applications, ecommerce stores, fintech apps, and HTML5 playable ads — built from real testing experience across multiple industries and device types.**

---

## Why I Built This

During my time as a **QA Analyst at Grim Panda Software**, I tested HTML5 playable ads for brands including Disney, EA, King (Candy Crush), Netflix, and Nintendo — across iOS, Android, and every major browser. Every week I pulled 7–10 ad builds from Trello, ran full manual test cycles, logged detailed bug reports, and retested after developer fixes until each build was production-ready.

Beyond Grim Panda, I applied the same structured approach to fintech apps and ecommerce stores — testing complete user journeys across real devices.

This repository documents that testing process using professional QA standards: structured test cases, JIRA-style bug reports, and execution reports with pass/fail metrics.

---

## What's In This Repository

```
qa-test-suite/
├── test-cases/
│   ├── web_app_test_cases.md       # 49 test cases — auth, forms, browser, responsive
│   ├── ecommerce_test_cases.md     # 48 test cases — browse, cart, checkout, payment
│   └── fintech_app_test_cases.md   # 37 test cases — login, transfers, security
├── bug-reports/
│   └── bug_reports.md              # 5 detailed bug reports — Critical to Low severity
├── test-results/
│   └── execution_reports.md        # 4 full execution reports with pass/fail metrics
└── README.md
```

---

## Coverage by Project Type

### Web Application Testing
- Smoke testing on every new build
- Authentication — login, logout, session management, SQL injection
- Form validation — required fields, formats, character limits, XSS
- Cross-browser — Chrome, Firefox, Safari, Edge
- Responsive — iPhone SE to Desktop HD (375px to 1440px)
- Performance — load time, network throttling, memory

### Ecommerce Store Testing
- Full user journey: Browse → Search → Cart → Checkout → Payment → Confirmation
- Payment testing using standard test card numbers
- Promo codes, shipping options, tax calculation
- Mobile-specific: touch targets, keyboard behaviour, slow 3G

### Fintech App Testing
- Biometric and PIN authentication
- Money transfer — valid, invalid, edge cases, daily limits
- Security — SSL, sensitive data in logs, clipboard clearing, session timeout
- Multi-device: iPhone SE, iPhone 14, Samsung Galaxy, Pixel

### HTML5 Playable Ad Testing *(Grim Panda Software)*
- Load performance across iOS Safari and Android Chrome
- Interactive element response — touch, tap, animation
- CTA button tracking and redirect verification
- Orientation change, rapid tap stress testing, network interruption

---

## Sample Bug Report

```
BUG-001 | CRITICAL | Login form accepts empty password

Environment: Chrome 122, Firefox 123 — Desktop
Steps to Reproduce:
  1. Navigate to /login
  2. Enter valid email
  3. Leave password blank
  4. Click Login

Expected: Validation error — "Password is required"
Actual:   User bypassed auth and landed on dashboard

Severity: Critical — Authentication bypass
Status:   Fixed in build v1.2.1
```

---

## Testing Approach

**Smoke Testing** — First 5-minute check on every new build. Does it load? Does the core flow work? Before going deeper.

**Functional Testing** — Every feature tested against requirements. Login, forms, cart, payments — does it do what it's supposed to do?

**Regression Testing** — After a developer fixes a bug, retest the fix AND surrounding features to make sure nothing else broke.

**Cross-Browser/Device Testing** — Same test on Chrome, Firefox, Safari, Edge. Same test on iPhone, Android, iPad, Desktop. A feature that works on one must work on all.

**Exploratory Testing** — Go off-script. Try things real users would do — fast taps, wrong inputs, bad network, rotating the device mid-flow. This is where the real bugs hide.

---

## Tools & Technologies

- **Bug tracking:** JIRA, Trello
- **Team communication:** Slack
- **Browser testing:** Chrome DevTools, BrowserStack (simulated)
- **Mobile testing:** Physical iOS and Android devices
- **Test documentation:** Markdown, structured test case format
- **Methodologies:** Agile/Scrum, sprint-based QA cycles

---

## Key Metrics (This Portfolio)

| Metric | Value |
|---|---|
| Total test cases documented | 134 |
| Total execution reports | 4 |
| Bugs documented | 5 (Critical to Low) |
| Average pass rate | 94% |
| Platforms covered | Web, iOS, Android, Desktop |
| Browsers covered | Chrome, Firefox, Safari, Edge |

---

## What I Would Do Next

- **Automate smoke tests** using Selenium or Playwright for faster regression cycles
- **API testing** using Postman — validate backend responses, not just UI
- **Performance benchmarking** using Lighthouse CI in a GitHub Actions pipeline
- **Accessibility testing** using axe DevTools — WCAG 2.1 compliance checks
- **Test management tool** — migrate from Markdown to TestRail or Zephyr

---

## About Me

**Yash Somaiya** — QA Analyst | Cloud Computing | Digital Marketing | Open Work Permit (March 2028)

- **Grim Panda Software** — QA Analyst, tested HTML5 playable ads for Disney, EA, King, Netflix, Nintendo
- **City of Toronto** — CSR using ServiceNow, Microsoft 365 daily
- **Built:** [Straight Talk](https://straighttalk.lovable.app) — AI-powered app using Claude API
- **GitHub:** [github.com/YashSomaiya7](https://github.com/YashSomaiya7)

📧 somaiya45yash@gmail.com | 🔗 [linkedin.com/in/yashsomaiya29](https://linkedin.com/in/yashsomaiya29)

---

*This repository demonstrates structured QA thinking — not just finding bugs, but documenting them clearly so developers can fix them fast.*
