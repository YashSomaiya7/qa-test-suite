# Fintech App — QA Test Cases
**Author:** Yash Somaiya  
**Type:** Manual Testing  
**Scope:** Mobile banking / payment app — Login, Dashboard, Transfers, Security  
**Devices:** iOS (iPhone SE, iPhone 14), Android (Samsung Galaxy, Pixel)

---

## Module 1 — Onboarding & Login

| TC-ID | Test Case | Steps | Expected Result | Priority |
|---|---|---|---|---|
| FIN-001 | App launch | Open app fresh | Splash screen loads, no crash | P1 |
| FIN-002 | Biometric login | Use Face ID / fingerprint | Login succeeds within 2 seconds | P1 |
| FIN-003 | PIN login | Enter correct PIN | Dashboard loads | P1 |
| FIN-004 | Wrong PIN — 3 attempts | Enter wrong PIN 3 times | Account locked, recovery option shown | P1 |
| FIN-005 | Session expiry | Leave app idle 5 mins | Auto-logout, must re-authenticate | P1 |
| FIN-006 | App background/foreground | Switch apps and return | Re-authentication required | P1 |
| FIN-007 | New device login | Login on new device | Additional verification step triggered | P1 |

---

## Module 2 — Account Dashboard

| TC-ID | Test Case | Steps | Expected Result | Priority |
|---|---|---|---|---|
| FIN-008 | Balance display | View dashboard | Current balance shown, accurate | P1 |
| FIN-009 | Balance hide/show | Tap hide balance | Balance masked with asterisks | P2 |
| FIN-010 | Transaction history | Scroll transaction list | All recent transactions listed, newest first | P1 |
| FIN-011 | Transaction details | Tap a transaction | Merchant, amount, date, status visible | P1 |
| FIN-012 | Pull to refresh | Pull down on dashboard | Balance and transactions refresh | P2 |
| FIN-013 | Multiple accounts | View account list | All accounts listed with correct balances | P2 |

---

## Module 3 — Money Transfer

| TC-ID | Test Case | Steps | Expected Result | Priority |
|---|---|---|---|---|
| FIN-014 | Transfer — valid | Enter valid recipient + amount | Transfer succeeds, confirmation shown | P1 |
| FIN-015 | Transfer — insufficient funds | Transfer more than balance | "Insufficient funds" error, no transfer | P1 |
| FIN-016 | Transfer — zero amount | Enter $0.00 | Error: amount must be greater than zero | P1 |
| FIN-017 | Transfer — negative amount | Enter -$50 | Input rejected | P1 |
| FIN-018 | Transfer — invalid account | Enter wrong account number | Error shown, no transfer processed | P1 |
| FIN-019 | Transfer confirmation screen | Review before confirming | Recipient, amount, date all shown correctly | P1 |
| FIN-020 | Transfer cancel | Start transfer, tap cancel | Transfer cancelled, balance unchanged | P2 |
| FIN-021 | Transfer receipt | Complete transfer | Receipt available in transaction history | P2 |
| FIN-022 | Daily limit enforcement | Exceed daily transfer limit | Error shown with limit amount | P1 |

---

## Module 4 — Security Testing

| TC-ID | Test Case | Steps | Expected Result | Priority |
|---|---|---|---|---|
| FIN-023 | Screenshot prevention | Take screenshot of balance screen | Screenshot blocked or blurred on some devices | P2 |
| FIN-024 | Jailbroken device detection | Open app on jailbroken device | Warning shown or access blocked | P2 |
| FIN-025 | SSL certificate | Monitor network traffic | All API calls use HTTPS, no plain HTTP | P1 |
| FIN-026 | Sensitive data in logs | Check device logs after use | No account numbers or passwords visible in logs | P1 |
| FIN-027 | App data on uninstall | Uninstall and reinstall | No sensitive data persists from previous install | P1 |
| FIN-028 | Clipboard — account numbers | Copy account number | Clipboard cleared after 60 seconds | P2 |

---

## Module 5 — Notifications & Alerts

| TC-ID | Test Case | Steps | Expected Result | Priority |
|---|---|---|---|---|
| FIN-029 | Transaction notification | Complete a transaction | Push notification received within 30 seconds | P1 |
| FIN-030 | Notification content | View push notification | Shows merchant and amount, no sensitive data | P1 |
| FIN-031 | Notification tap | Tap push notification | Opens correct transaction in app | P2 |
| FIN-032 | Notifications disabled | Disable notifications, transact | In-app notification still shows | P2 |

---

## Device & OS Compatibility

| TC-ID | Device | OS | Critical Functions Tested | Result |
|---|---|---|---|---|
| COMPAT-001 | iPhone SE (2022) | iOS 16 | Login, transfer, dashboard | Pass |
| COMPAT-002 | iPhone 14 Pro | iOS 17 | Login, transfer, dashboard | Pass |
| COMPAT-003 | Samsung Galaxy A53 | Android 13 | Login, transfer, dashboard | Pass |
| COMPAT-004 | Google Pixel 6 | Android 14 | Login, transfer, dashboard | Pass |
| COMPAT-005 | iPad Mini | iPadOS 16 | Layout, login, dashboard | Pass |
