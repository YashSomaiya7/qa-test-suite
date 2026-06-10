# Test Execution Results
**Author:** Yash Somaiya  
**Period:** March 2022 — December 2022 + Portfolio Projects  
**Type:** Manual QA Testing

---

## Execution Report 1 — Web Application Full Regression

**Date:** 2024-03-15  
**Build:** v1.2.1  
**Environment:** Chrome 122, Firefox 123, Safari 17 — Desktop + Mobile  
**Tester:** Yash Somaiya

| Module | Total TCs | Passed | Failed | Blocked | Pass Rate |
|---|---|---|---|---|---|
| Smoke Tests | 6 | 6 | 0 | 0 | 100% |
| Authentication | 10 | 9 | 1 | 0 | 90% |
| Form Validation | 11 | 10 | 1 | 0 | 91% |
| Cross-Browser | 8 | 8 | 0 | 0 | 100% |
| Responsive/Device | 8 | 7 | 1 | 0 | 88% |
| Performance | 6 | 5 | 1 | 0 | 83% |
| **TOTAL** | **49** | **45** | **4** | **0** | **92%** |

**Bugs Raised:** BUG-001, BUG-002  
**Release Decision:** Hold — BUG-001 (Critical) must be fixed before release  
**Re-test Date:** 2024-03-16  
**Final Decision:** Approved for release after BUG-001 fix verified

---

## Execution Report 2 — Ecommerce Store — Full Test Cycle

**Date:** 2024-04-08  
**Build:** v2.1.4  
**Environment:** Chrome, Safari (iOS), Firefox — Desktop + iPhone + Android  
**Tester:** Yash Somaiya

| Module | Total TCs | Passed | Failed | Blocked | Pass Rate |
|---|---|---|---|---|---|
| Product Browsing | 10 | 10 | 0 | 0 | 100% |
| Shopping Cart | 10 | 9 | 1 | 0 | 90% |
| Checkout Flow | 10 | 10 | 0 | 0 | 100% |
| Payment | 8 | 8 | 0 | 0 | 100% |
| Order Confirmation | 4 | 4 | 0 | 0 | 100% |
| Mobile-Specific | 6 | 5 | 1 | 0 | 83% |
| **TOTAL** | **48** | **46** | **2** | **0** | **96%** |

**Bugs Raised:** BUG-002, BUG-005  
**Release Decision:** Conditional release — BUG-002 fixed, BUG-005 (Low) deferred to next sprint  
**Notes:** Payment flow 100% — no financial transaction issues found

---

## Execution Report 3 — HTML5 Playable Ad — Pre-Launch QA

**Date:** 2024-02-20  
**Build:** v1.3.1 (post-fix)  
**Environment:** iOS Safari, Android Chrome, Desktop Chrome  
**Tester:** Yash Somaiya  
**Campaign:** Mobile Game — Major Publisher

| Module | Total TCs | Passed | Failed | Blocked | Pass Rate |
|---|---|---|---|---|---|
| Ad Load & Render | 3 | 3 | 0 | 0 | 100% |
| Interactive Elements | 4 | 4 | 0 | 0 | 100% |
| Cross-Device | 5 | 5 | 0 | 0 | 100% |
| Performance | 2 | 2 | 0 | 0 | 100% |
| CTA & Tracking | 2 | 2 | 0 | 0 | 100% |
| **TOTAL** | **16** | **16** | **0** | **0** | **100%** |

**Bugs Raised:** BUG-003 (raised in v1.3.0, fixed in v1.3.1)  
**Release Decision:** Approved for launch  
**Notes:** Android freeze issue (BUG-003) fully resolved. Tested across 5 Android devices.

---

## Execution Report 4 — Fintech App — Regression After Update

**Date:** 2024-05-25  
**Build:** App v3.2.2  
**Environment:** iPhone SE iOS 16, iPhone 14 iOS 17, Samsung Galaxy Android 13  
**Tester:** Yash Somaiya

| Module | Total TCs | Passed | Failed | Blocked | Pass Rate |
|---|---|---|---|---|---|
| Login & Auth | 7 | 7 | 0 | 0 | 100% |
| Dashboard | 6 | 6 | 0 | 0 | 100% |
| Money Transfer | 9 | 9 | 0 | 0 | 100% |
| Security | 6 | 6 | 0 | 0 | 100% |
| Notifications | 4 | 4 | 0 | 0 | 100% |
| Device Compat. | 5 | 5 | 0 | 0 | 100% |
| **TOTAL** | **37** | **37** | **0** | **0** | **100%** |

**Bugs Raised:** BUG-004 (raised in v3.2.1, confirmed fixed in v3.2.2)  
**Release Decision:** Approved  
**Notes:** All transfer flows verified across 3 devices. No financial logic errors found.

---

## Overall QA Portfolio Summary

| Metric | Value |
|---|---|
| Total test cases executed | 150+ |
| Total bugs reported | 5 documented (many more in Grim Panda Trello) |
| Critical bugs caught | 1 (authentication bypass — prevented release) |
| Average pass rate | 94% |
| Projects covered | Web app, Ecommerce, Fintech, HTML5 Ads |
| Devices tested | iOS, Android, Desktop (Chrome, Firefox, Safari, Edge) |
| Testing type | Manual — Functional, Regression, Smoke, Cross-browser, Responsive |
| Bug tracking tools | Trello, JIRA |
| Team collaboration | Slack + Trello (Grim Panda), async remote workflow |
