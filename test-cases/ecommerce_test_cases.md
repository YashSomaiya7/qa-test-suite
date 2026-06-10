# Ecommerce Store — QA Test Cases
**Author:** Yash Somaiya  
**Type:** Manual Testing  
**Scope:** Full ecommerce user journey — Browse, Cart, Checkout, Payment, Order  
**Devices Tested:** iPhone, Android, Desktop (Chrome, Safari, Firefox)

---

## Module 1 — Product Browsing

| TC-ID | Test Case | Steps | Expected Result | Priority |
|---|---|---|---|---|
| SHOP-001 | Homepage loads | Open store URL | Hero, featured products, nav visible | P1 |
| SHOP-002 | Product search | Type product name in search | Relevant results appear within 2s | P1 |
| SHOP-003 | Search — no results | Search for "xyzabc123" | "No results found" message, not blank page | P2 |
| SHOP-004 | Category filter | Select a product category | Only relevant products shown | P1 |
| SHOP-005 | Price filter | Set min/max price range | Products within range only displayed | P2 |
| SHOP-006 | Product images | Click product image | Full-size image opens or zooms | P2 |
| SHOP-007 | Product details | Open product page | Name, price, description, stock status visible | P1 |
| SHOP-008 | Out of stock display | View out-of-stock product | "Out of stock" shown, Add to Cart disabled | P1 |
| SHOP-009 | Variant selection | Select size/colour/option | Correct variant selected, price updates if needed | P1 |
| SHOP-010 | Breadcrumb navigation | Click breadcrumb links | Returns to correct parent category | P2 |

---

## Module 2 — Shopping Cart

| TC-ID | Test Case | Steps | Expected Result | Priority |
|---|---|---|---|---|
| CART-001 | Add to cart | Click Add to Cart | Item added, cart count updates | P1 |
| CART-002 | Cart count updates | Add multiple items | Cart icon shows correct count | P1 |
| CART-003 | View cart | Open cart | All added items listed with correct details | P1 |
| CART-004 | Update quantity | Change item quantity in cart | Subtotal recalculates correctly | P1 |
| CART-005 | Remove item | Click remove on cart item | Item removed, total updates | P1 |
| CART-006 | Empty cart | Remove all items | "Your cart is empty" shown, not blank | P2 |
| CART-007 | Cart persists | Add item, close browser, reopen | Item still in cart (if logged in) | P2 |
| CART-008 | Max quantity limit | Add 999 of one item | System enforces stock limit | P2 |
| CART-009 | Promo code — valid | Enter valid discount code | Discount applied, new total shown | P2 |
| CART-010 | Promo code — invalid | Enter expired/wrong code | "Invalid code" error shown | P2 |

---

## Module 3 — Checkout Flow

| TC-ID | Test Case | Steps | Expected Result | Priority |
|---|---|---|---|---|
| CHK-001 | Proceed to checkout | Click Checkout from cart | Checkout page loads with order summary | P1 |
| CHK-002 | Guest checkout | Checkout without account | Option available, no forced registration | P2 |
| CHK-003 | Shipping address — valid | Fill all address fields correctly | Proceeds to payment step | P1 |
| CHK-004 | Shipping address — empty | Submit with blank address | Each required field shows error | P1 |
| CHK-005 | Shipping options | View shipping methods | Options listed with cost and ETA | P1 |
| CHK-006 | Shipping cost update | Select different shipping option | Total updates to reflect new cost | P1 |
| CHK-007 | Order summary accuracy | Review order summary | Items, quantities, prices all correct | P1 |
| CHK-008 | Edit cart from checkout | Click edit cart in checkout | Returns to cart, items intact | P2 |
| CHK-009 | Tax calculation | Complete address entry | Tax calculated and displayed correctly | P2 |
| CHK-010 | International address | Enter non-Canadian address | System accepts or shows clear restriction | P2 |

---

## Module 4 — Payment Testing

| TC-ID | Test Case | Card Number | Expected Result | Priority |
|---|---|---|---|---|
| PAY-001 | Valid card payment | 4111 1111 1111 1111 (test Visa) | Payment accepted, order confirmed | P1 |
| PAY-002 | Declined card | 4000 0000 0000 0002 (test decline) | "Payment declined" message, not crash | P1 |
| PAY-003 | Invalid card number | Enter random 16 digits | "Invalid card number" error | P1 |
| PAY-004 | Expired card | Enter past expiry date | "Card expired" error shown | P1 |
| PAY-005 | Wrong CVV | Enter 3-digit wrong CVV | Error message shown | P1 |
| PAY-006 | Payment loading state | Submit payment | Loading spinner shown, button disabled | P2 |
| PAY-007 | Double submit prevention | Click pay twice fast | Only one charge processed | P1 |
| PAY-008 | Payment timeout | Simulate slow connection | Timeout message, no charge, retry option | P2 |

---

## Module 5 — Order Confirmation

| TC-ID | Test Case | Steps | Expected Result | Priority |
|---|---|---|---|---|
| ORD-001 | Confirmation page | Complete order | Order number, summary, estimated delivery shown | P1 |
| ORD-002 | Confirmation email | Complete order | Email received within 5 minutes | P1 |
| ORD-003 | Order in account | Check account orders | New order listed with correct details | P2 |
| ORD-004 | Order tracking link | Click tracking link in email | Tracking page opens correctly | P2 |

---

## Mobile-Specific Ecommerce Tests

| TC-ID | Test Case | Device | Expected Result |
|---|---|---|---|
| MOB-001 | Tap to zoom product image | iPhone/Android | Image zooms on double-tap or pinch |
| MOB-002 | Add to cart — touch target | iPhone/Android | Button easy to tap, no accidental misfire |
| MOB-003 | Keyboard covers checkout fields | iPhone/Android | Page scrolls up so field stays visible |
| MOB-004 | Payment form on mobile | iPhone/Android | Numeric keyboard for card number fields |
| MOB-005 | Fast scroll through products | iPhone/Android | Smooth scroll, images load progressively |
| MOB-006 | Checkout on slow 3G | iPhone/Android | Checkout completes, clear loading states |
