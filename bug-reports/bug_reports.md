# Bug Reports — QA Test Suite
**Author:** Yash Somaiya  
**Format:** JIRA/Trello-style bug reports  
**Projects:** Web App, Ecommerce, Fintech, HTML5 Playable Ads

---

## BUG-001 | CRITICAL | Login form accepts empty password

**Project:** Web Application  
**Module:** Authentication  
**Reported by:** Yash Somaiya  
**Date:** 2024-03-12  
**Status:** Fixed  
**Related Test Case:** AUTH-001

### Environment
- Browser: Chrome 122, Firefox 123
- OS: Windows 11, macOS Ventura
- Device: Desktop

### Description
The login form submits successfully when the password field is left blank, allowing users to bypass authentication without entering credentials.

### Steps to Reproduce
1. Navigate to `/login`
2. Enter a valid registered email address
3. Leave the password field completely empty
4. Click the "Login" button

### Expected Result
Form validation triggers. Error message displayed: "Password is required."

### Actual Result
Form submits. User is redirected to the dashboard without entering a password.

### Severity
**Critical** — Authentication bypass. Any user can log in to any account without a password.

### Attachments
`screenshot_bug001_empty_password_login.png`

### Resolution
Dev added server-side validation to reject empty password field. Verified fixed in build v1.2.1.

---

## BUG-002 | HIGH | Cart total displays wrong amount after promo code

**Project:** Ecommerce Store  
**Module:** Shopping Cart  
**Reported by:** Yash Somaiya  
**Date:** 2024-04-05  
**Status:** Fixed  
**Related Test Case:** CART-009

### Environment
- Browser: Safari 17 (iOS)
- Device: iPhone 14 Pro
- OS: iOS 17.2

### Description
After applying a valid promo code, the displayed cart total does not update. The discount is applied at checkout but the cart page still shows the original full price, confusing users.

### Steps to Reproduce
1. Add any product to cart (e.g. item worth $49.99)
2. Open cart page
3. Enter promo code: SAVE10
4. Click "Apply"
5. Observe cart total

### Expected Result
Cart total updates immediately to reflect 10% discount ($44.99).

### Actual Result
Cart total remains $49.99. The discount is only visible after proceeding to checkout.

### Severity
**High** — Misleading pricing causes user distrust. Users may abandon cart thinking discount did not apply.

### Attachments
`screenshot_bug002_promo_cart_before.png`  
`screenshot_bug002_promo_cart_after.png`

### Resolution
Dev fixed cart total re-render after promo code applied. Confirmed working in build v2.1.4.

---

## BUG-003 | HIGH | Playable ad freezes on Android after second interaction

**Project:** HTML5 Playable Ad — Mobile Game Campaign  
**Module:** Interactive Ad  
**Reported by:** Yash Somaiya  
**Date:** 2024-02-18  
**Status:** Fixed  
**Related Test Case:** AD-002

### Environment
- Device: Samsung Galaxy A53
- Browser: Chrome 121 (Android)
- OS: Android 13
- Ad Build: v1.3.0

### Description
The playable ad freezes and becomes unresponsive after the user interacts with the game mechanic a second time. The animation stops at the second tap and the ad does not progress to the CTA screen.

### Steps to Reproduce
1. Open ad URL on Android Chrome
2. Wait for ad to fully load (approx 2 seconds)
3. Tap the interactive element for the first time — ad responds correctly
4. Tap the interactive element a second time
5. Observe: animation freezes, no further interaction possible

### Expected Result
Ad responds to every tap. After required interactions, CTA screen appears.

### Actual Result
Ad freezes on second tap. User cannot reach CTA. Back button required to exit.

### Severity
**High** — Directly impacts campaign conversion rate. Users on Android cannot complete the ad flow and reach the CTA button.

### Device Specific
- Reproduced on: Samsung Galaxy A53, Samsung Galaxy S21, Pixel 5
- Not reproduced on: iPhone 14 Pro (iOS Safari), iPhone SE (iOS Safari)
- Confirmed Android-specific issue

### Attachments
`screenrecord_bug003_android_freeze.mp4`  
`consolelog_bug003_android.txt`

### Resolution
Dev identified memory allocation issue specific to Android Chrome. Fixed event listener duplication. Verified across 5 Android devices in build v1.3.1.

---

## BUG-004 | MEDIUM | Transfer confirmation screen shows wrong recipient name

**Project:** Fintech App  
**Module:** Money Transfer  
**Reported by:** Yash Somaiya  
**Date:** 2024-05-22  
**Status:** Fixed  
**Related Test Case:** FIN-019

### Environment
- Device: iPhone SE (2022)
- OS: iOS 16.5
- App Version: 3.2.1

### Description
On the transfer confirmation screen, the recipient name shown is from the previously attempted transfer, not the current one. The correct account number is shown but the name label does not refresh.

### Steps to Reproduce
1. Initiate a transfer to Recipient A (e.g. John Smith)
2. Cancel before confirming
3. Initiate a new transfer to Recipient B (e.g. Sarah Lee)
4. Proceed to confirmation screen
5. Observe recipient name

### Expected Result
Confirmation screen shows "Sarah Lee" as recipient.

### Actual Result
Confirmation screen shows "John Smith" (previous recipient). Amount and account number are correct.

### Severity
**Medium** — User may confirm transfer believing it goes to the wrong person. Financial risk if overlooked.

### Attachments
`screenshot_bug004_wrong_recipient_name.png`

### Resolution
Dev fixed recipient name state reset between transfer sessions. Verified in app version 3.2.2.

---

## BUG-005 | LOW | Search returns no results for plural keywords

**Project:** Ecommerce Store  
**Module:** Product Search  
**Reported by:** Yash Somaiya  
**Date:** 2024-04-18  
**Status:** Open  
**Related Test Case:** SHOP-002

### Environment
- Browser: Chrome 123
- Device: Desktop (Windows 11)

### Description
Searching for plural forms of product names returns zero results even when matching products exist. Singular form returns correct results.

### Steps to Reproduce
1. Search for "shoe" — returns 12 products (correct)
2. Search for "shoes" — returns 0 results (incorrect)
3. Search for "jacket" — returns 8 products (correct)
4. Search for "jackets" — returns 0 results (incorrect)

### Expected Result
Both singular and plural search terms return matching products.

### Actual Result
Only exact singular match returns results. Plural search returns empty.

### Severity
**Low** — Functional workaround exists (use singular). But impacts user experience and could reduce conversions.

### Suggested Fix
Implement search stemming or fuzzy matching on the search index.

---

## Bug Report Summary

| Bug ID | Severity | Project | Module | Status |
|---|---|---|---|---|
| BUG-001 | Critical | Web App | Authentication | Fixed |
| BUG-002 | High | Ecommerce | Shopping Cart | Fixed |
| BUG-003 | High | Playable Ad | Interactive | Fixed |
| BUG-004 | Medium | Fintech App | Transfer | Fixed |
| BUG-005 | Low | Ecommerce | Search | Open |

**Total Bugs Reported:** 5  
**Fixed:** 4  
**Open:** 1  
**Fix Rate:** 80%
