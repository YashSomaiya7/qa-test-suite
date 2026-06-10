# Bug Reports — ShopEasy Test Application
**Author:** Yash Somaiya  
**Application:** ShopEasy (qa-test-suite/test-app/index.html)  
**Testing Type:** Manual — Functional, Form Validation, UI/UX  
**Date:** June 2026

> These bugs were found by testing the ShopEasy demo app included in this repository.  
> The app is intentionally built with defects to demonstrate a real QA workflow.  
> Live app: https://yashsomaiya7.github.io/qa-test-suite/test-app/

---

## BUG-101 | HIGH | Login accepts empty password field

**Module:** Authentication  
**Test Case:** AUTH-004  
**Status:** Open — Pending Fix

### Environment
- Browser: Chrome 125, Firefox 126, Safari 17
- Device: Desktop + Mobile (iPhone 14, Samsung Galaxy)

### Steps to Reproduce
1. Click the Login tab
2. Enter any email address (e.g. test@email.com)
3. Leave the password field completely blank
4. Click Sign In

### Expected Result
Validation error displayed: "Password is required. Please enter your password."

### Actual Result
Login succeeds. Success message shown: "Welcome back! Logged in as test@email.com"  
No password check performed.

### Impact
**Critical security gap.** Any user can log in to any account without a password. In a production environment this would be an authentication bypass vulnerability.

### Recommendation
Add client-side validation: check `password.length > 0` before submitting.  
Add server-side validation: never trust client-only checks for auth.

---

## BUG-102 | HIGH | Login accepts invalid email format

**Module:** Authentication  
**Test Case:** AUTH-003  
**Status:** Open — Pending Fix

### Environment
- Browser: All browsers tested
- Device: Desktop + Mobile

### Steps to Reproduce
1. Click the Login tab
2. Type `notanemail` in the email field (no @ symbol, no domain)
3. Enter any password
4. Click Sign In

### Expected Result
Validation error: "Please enter a valid email address."

### Actual Result
Login succeeds with message: "Welcome back! Logged in as notanemail"

### Impact
**Medium-High.** Allows garbage data into the system. In a real app, invalid emails would cause downstream failures (broken confirmation emails, undeliverable receipts).

### Recommendation
Add regex validation: `/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)`

---

## BUG-103 | MEDIUM | Cart count shows unique items, not total quantity

**Module:** Shopping Cart  
**Test Case:** CART-002  
**Status:** Open — Pending Fix

### Environment
- Browser: All browsers
- Device: Desktop + Mobile

### Steps to Reproduce
1. Click Products tab
2. Add Wireless Headphones to cart
3. Add Wireless Headphones again (same item x2)
4. Add Mechanical Keyboard to cart
5. Observe cart count in header

### Expected Result
Cart icon shows: **Cart (3)** — total quantity of items

### Actual Result
Cart icon shows: **Cart (2)** — only counts unique products, ignores quantity

### Impact
**Medium.** Misleads user about how many items are in their cart. Common source of user frustration and abandoned checkouts.

### Recommendation
Change counter logic from `cart.length` to `cart.reduce((sum, i) => sum + i.qty, 0)`

---

## BUG-104 | MEDIUM | Cart total does not show tax — checkout adds surprise 13% HST

**Module:** Shopping Cart / Checkout  
**Test Case:** CART-007, CHK-009  
**Status:** Open — Pending Fix

### Environment
- Browser: All browsers
- Device: Desktop + Mobile

### Steps to Reproduce
1. Add any item to cart (e.g. Wireless Headphones $79.99)
2. View cart — total shown: $79.99
3. Click Proceed to Checkout
4. Observe checkout popup total

### Expected Result
Cart page shows subtotal + tax breakdown before checkout.  
Checkout total should match cart total.

### Actual Result
Cart page shows: $79.99  
Checkout popup shows: $90.39 (13% HST added without warning)

### Impact
**Medium.** Surprise price increase at checkout is a major cause of cart abandonment. Users feel deceived.

### Recommendation
Show tax line in cart: "HST (13%): $10.40" and "Total: $90.39" before checkout step.

---

## BUG-105 | MEDIUM | Contact form submits with all fields empty

**Module:** Contact Form  
**Test Case:** FORM-001  
**Status:** Open — Pending Fix

### Environment
- Browser: All browsers
- Device: Desktop + Mobile

### Steps to Reproduce
1. Click the Contact tab
2. Leave Name, Email, and Message all blank
3. Click Send Message

### Expected Result
Each empty required field highlighted with error message.  
Form does not submit.

### Actual Result
Form submits successfully with message: "Message sent! We will get back to you within 24 hours."  
No data was entered.

### Impact
**Medium.** Support team receives empty tickets. Database filled with blank entries.

### Recommendation
Validate all required fields before submission. Highlight empty fields in red with inline error messages.

---

## BUG-106 | LOW | Search fails when trailing space entered

**Module:** Product Search  
**Test Case:** SHOP-002  
**Status:** Open — Pending Fix

### Environment
- Browser: Chrome, Firefox
- Device: Desktop

### Steps to Reproduce
1. Click Products tab
2. Type "keyboard " (with a trailing space) in the search box
3. Click Search

### Expected Result
Returns: Mechanical Keyboard (matching product found)

### Actual Result
Returns: "No products found for 'keyboard '"  
Search is case and space sensitive — does not trim whitespace.

### Impact
**Low.** Minor UX issue. Users who accidentally type a trailing space get confusing results.

### Recommendation
Add `.trim()` to search input before filtering: `q = input.value.trim().toLowerCase()`

---

## BUG-107 | LOW | Newsletter accepts duplicate email subscriptions

**Module:** Newsletter  
**Test Case:** FORM-010  
**Status:** Open — Pending Fix

### Steps to Reproduce
1. Enter test@email.com in the newsletter field
2. Click Subscribe — success message shown
3. Enter test@email.com again
4. Click Subscribe again

### Expected Result
Second subscription attempt shows: "This email is already subscribed."

### Actual Result
Second subscription succeeds: "Thanks! test@email.com has been subscribed."  
No duplicate check performed.

### Impact
**Low.** Results in duplicate emails sent to same address. Increases unsubscribe rate and spam complaints.

---

## Bug Summary Table

| Bug ID | Severity | Module | Status | Test Case |
|---|---|---|---|---|
| BUG-101 | High | Authentication | Open | AUTH-004 |
| BUG-102 | High | Authentication | Open | AUTH-003 |
| BUG-103 | Medium | Shopping Cart | Open | CART-002 |
| BUG-104 | Medium | Cart/Checkout | Open | CART-007 |
| BUG-105 | Medium | Contact Form | Open | FORM-001 |
| BUG-106 | Low | Search | Open | SHOP-002 |
| BUG-107 | Low | Newsletter | Open | FORM-010 |

**Total:** 7 bugs | **High:** 2 | **Medium:** 3 | **Low:** 2  
**App:** https://yashsomaiya7.github.io/qa-test-suite/test-app/
