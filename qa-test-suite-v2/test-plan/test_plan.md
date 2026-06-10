# QA Test Plan
**Project:** ShopEasy Web Application  
**Version:** 1.0  
**Author:** Yash Somaiya  
**Date:** June 2026  
**Status:** Approved

---

## 1. Introduction

### 1.1 Purpose
This test plan defines the scope, approach, resources, and schedule for testing the ShopEasy web application. It ensures all features are tested systematically before release and that known risks are addressed.

### 1.2 Scope — What Is Being Tested
- User authentication (login, logout, session management)
- Product browsing and search
- Shopping cart (add, remove, quantity, totals)
- Checkout and payment flow
- Contact form validation
- Newsletter subscription
- Responsive layout across devices

### 1.3 Out of Scope
- Backend API and database testing (covered separately)
- Load/stress testing (deferred to performance sprint)
- Accessibility testing (scheduled for v1.1)
- Payment gateway integration (sandbox environment only)

---

## 2. Test Objectives

| Objective | Success Criteria |
|---|---|
| All critical user flows work | 100% of P1 test cases pass |
| No authentication vulnerabilities | Zero auth bypass bugs in release build |
| Forms validate correctly | All required fields enforced |
| Cross-browser compatibility | Passes on Chrome, Firefox, Safari, Edge |
| Mobile responsive | No layout breaks on 375px–1440px |
| Performance baseline met | Page load under 3 seconds |

---

## 3. Test Approach

### 3.1 Testing Types

**Smoke Testing**  
Run on every new build before full testing begins. 6 core test cases (SMK-001 to SMK-006). If any smoke test fails, build is returned to dev immediately — no further testing.

**Functional Testing**  
Every feature tested against requirements. Test cases cover happy path (what should work) and negative path (what should be rejected).

**Regression Testing**  
After every bug fix, re-run the full module where the fix was made plus adjacent modules. Ensures the fix did not break anything else.

**Cross-Browser Testing**  
Run core test cases on Chrome, Firefox, Safari, Edge — desktop and mobile versions.

**Responsive Testing**  
Test on these breakpoints: 375px (iPhone SE), 393px (iPhone 14), 768px (iPad), 1024px (iPad Pro), 1440px (Desktop HD).

**Exploratory Testing**  
Unscripted testing after all formal test cases pass. Tester uses the app freely — trying unexpected inputs, fast interactions, edge cases. Typically 1 hour per release cycle.

### 3.2 Testing Levels

```
Level 1 — Smoke        → Does the build load? Core flow working?
Level 2 — Functional   → Does every feature work as specified?
Level 3 — Regression   → Did fixes break anything?
Level 4 — Exploratory  → What did we miss?
Level 5 — Sign-off     → Approved for release?
```

---

## 4. Entry and Exit Criteria

### Entry Criteria (When to Start Testing)
- Build deployed to test environment
- Smoke tests pass (all 6)
- Test cases reviewed and approved
- Test data prepared (test accounts, test card numbers)
- Previous build's critical bugs confirmed fixed

### Exit Criteria (When Testing is Complete)
- 100% of P1 test cases executed and passed
- Zero open Critical or High severity bugs
- All Medium bugs triaged — either fixed or deferred with sign-off
- Regression pass after final bug fixes
- Test execution report completed and signed off

---

## 5. Test Environment

| Environment | Details |
|---|---|
| Browsers | Chrome 125, Firefox 126, Safari 17, Edge 125 |
| Mobile — iOS | iPhone SE (375px), iPhone 14 Pro (393px) — iOS 16/17 |
| Mobile — Android | Samsung Galaxy A53, Pixel 6 — Android 13/14 |
| Tablet | iPad Mini (768px) — iPadOS 16 |
| Desktop | Windows 11 (1440px), macOS Ventura (1440px) |
| Network | Standard WiFi + Chrome DevTools 3G throttle simulation |
| Test Data | Test accounts: qa_tester@shopeasy.com / Test@1234 |

---

## 6. Risk Register

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Authentication bypass in login | High | Critical | Priority testing — AUTH module first |
| Payment total mismatch at checkout | Medium | High | Dedicated payment test cases PAY-001–008 |
| Mobile layout breaks on small screens | Medium | Medium | Test on iPhone SE (375px) specifically |
| Cross-browser CSS inconsistencies | Low | Medium | Safari tested last — known quirks |
| Form data accepted without validation | High | Medium | Negative test cases for all forms |

---

## 7. Test Schedule

| Phase | Activity | Duration |
|---|---|---|
| Day 1 | Smoke testing — all browsers | 1 hour |
| Day 1 | Authentication module — full test | 2 hours |
| Day 2 | Product, search, cart testing | 3 hours |
| Day 2 | Checkout and payment testing | 2 hours |
| Day 3 | Form validation testing | 1.5 hours |
| Day 3 | Cross-browser and responsive testing | 2.5 hours |
| Day 4 | Regression after bug fixes | 2 hours |
| Day 4 | Exploratory testing + sign-off | 1.5 hours |
| **Total** | | **~15.5 hours** |

---

## 8. Bug Severity Definitions

| Severity | Definition | Example | SLA to Fix |
|---|---|---|---|
| Critical | App unusable or security breach | Auth bypass, data loss | Same day |
| High | Major feature broken, no workaround | Cart total wrong, payment fails | 1–2 days |
| Medium | Feature broken but workaround exists | Tax not shown until checkout | Next sprint |
| Low | Minor UX issue, no functional impact | Trailing space in search | Backlog |

---

## 9. Bug Reporting Process

1. Tester finds defect during test execution
2. Check if already logged — avoid duplicates
3. Log bug with: ID, severity, module, environment, steps to reproduce, expected vs actual, screenshot/recording
4. Assign to relevant developer via JIRA/Trello
5. Developer fixes and marks "Ready for Retest"
6. Tester retests — verifies fix AND runs regression on adjacent features
7. If verified: mark Closed. If not fixed: reopen with comments.

---

## 10. Sign-off

| Role | Name | Sign-off |
|---|---|---|
| QA Analyst | Yash Somaiya | Approved |
| Dev Lead | TBD | Pending |
| Product Owner | TBD | Pending |

---

*This test plan was written following ISTQB Foundation Level testing principles.*
