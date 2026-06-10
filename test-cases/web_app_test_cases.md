# Web Application — QA Test Cases
**Author:** Yash Somaiya  
**Type:** Manual Testing  
**Scope:** Functional, UI/UX, Cross-Browser, Responsive, Performance  
**Tools:** Chrome DevTools, BrowserStack (simulated), JIRA/Trello

---

## Module 1 — Smoke Tests (Run First on Every New Build)

| TC-ID | Test Case | Steps | Expected Result | Priority |
|---|---|---|---|---|
| SMK-001 | Page loads successfully | Open URL in browser | Page renders within 3 seconds, no console errors | P1 |
| SMK-002 | Main navigation works | Click each nav link | Correct page loads, no 404 errors | P1 |
| SMK-003 | Core CTA buttons respond | Click primary buttons | Action triggers, no broken links | P1 |
| SMK-004 | Images load correctly | Scroll full page | No broken image icons, alt text present | P2 |
| SMK-005 | Console error check | Open DevTools > Console | Zero red errors on page load | P1 |
| SMK-006 | Mobile layout renders | Resize to 375px width | No horizontal scroll, content fits screen | P1 |

---

## Module 2 — User Authentication Testing

| TC-ID | Test Case | Steps | Expected Result | Priority |
|---|---|---|---|---|
| AUTH-001 | Valid login | Enter correct email + password, click Login | User lands on dashboard, session created | P1 |
| AUTH-002 | Invalid password | Enter correct email, wrong password | Error message shown, user not logged in | P1 |
| AUTH-003 | Empty fields | Click Login with blank fields | Validation message shown for each empty field | P1 |
| AUTH-004 | Invalid email format | Enter "notanemail", click Login | "Invalid email format" error shown | P2 |
| AUTH-005 | Password max length | Enter 200+ character password | System handles gracefully, no crash | P2 |
| AUTH-006 | SQL injection attempt | Enter `' OR 1=1 --` in email field | Input rejected or sanitized, no DB error | P1 |
| AUTH-007 | Session timeout | Leave logged in for 30 mins | User redirected to login, session expired message | P2 |
| AUTH-008 | Logout functionality | Click Logout | Session destroyed, redirected to login page | P1 |
| AUTH-009 | Back button after logout | Log out, press browser back | User not re-authenticated, stays on login | P1 |
| AUTH-010 | Forgot password flow | Click Forgot Password, enter email | Reset email received within 2 minutes | P2 |

---

## Module 3 — Form Validation Testing

| TC-ID | Test Case | Steps | Expected Result | Priority |
|---|---|---|---|---|
| FORM-001 | Required field validation | Submit form with empty required fields | Each empty field highlighted with error message | P1 |
| FORM-002 | Email field validation | Enter "test@" in email field | "Please enter a valid email" message shown | P1 |
| FORM-003 | Phone number format | Enter letters in phone field | Only numeric input accepted | P2 |
| FORM-004 | Character limit — text field | Enter 1000 chars in 255-char field | Input stops at limit or error shown | P2 |
| FORM-005 | Special characters | Enter <script>alert(1)</script> in text field | Input sanitized, no script executes | P1 |
| FORM-006 | Dropdown — all options | Click dropdown, check all options | All options load, each selectable | P2 |
| FORM-007 | Date picker — past dates | Try selecting past date if future required | Past dates greyed out / blocked | P2 |
| FORM-008 | File upload — valid type | Upload allowed file type (PDF, PNG) | File uploads successfully, confirmation shown | P2 |
| FORM-009 | File upload — invalid type | Upload .exe or .js file | Error: "File type not supported" | P1 |
| FORM-010 | Form resubmission | Submit form, press back, resubmit | Duplicate submission prevented | P2 |
| FORM-011 | Success confirmation | Submit valid form | Clear success message, data saved | P1 |

---

## Module 4 — Cross-Browser Testing

| TC-ID | Browser | Version | Test | Expected Result | Status |
|---|---|---|---|---|---|
| XBROW-001 | Chrome | Latest | Full page render + forms | All elements display correctly | Pass |
| XBROW-002 | Firefox | Latest | Full page render + forms | All elements display correctly | Pass |
| XBROW-003 | Safari | Latest | Full page render + forms | All elements display correctly | Pass |
| XBROW-004 | Edge | Latest | Full page render + forms | All elements display correctly | Pass |
| XBROW-005 | Chrome | Mobile (Android) | Touch interactions | Tap targets min 44px, no zoom issues | Pass |
| XBROW-006 | Safari | Mobile (iOS) | Touch interactions | Tap targets min 44px, no zoom issues | Pass |
| XBROW-007 | Chrome | Incognito | Login + session | No cached data interference | Pass |
| XBROW-008 | Firefox | Private | Login + session | No cached data interference | Pass |

---

## Module 5 — Responsive / Device Testing

| TC-ID | Device | Screen Width | Test | Expected Result |
|---|---|---|---|---|
| RES-001 | iPhone SE | 375px | Layout, fonts, buttons | No overflow, readable text, tappable buttons |
| RES-002 | iPhone 14 Pro | 393px | Layout, fonts, buttons | No overflow, readable text, tappable buttons |
| RES-003 | Samsung Galaxy S21 | 360px | Layout, fonts, buttons | No overflow, readable text, tappable buttons |
| RES-004 | iPad | 768px | Layout, navigation | Tablet layout renders, nav adapts |
| RES-005 | iPad Pro | 1024px | Layout, navigation | Full layout, no stretched elements |
| RES-006 | Desktop HD | 1440px | Full layout | No excessive whitespace, content centered |
| RES-007 | Landscape mode | Any mobile | Rotate device | Layout adjusts, no broken elements |
| RES-008 | Pinch to zoom | Mobile | Zoom in/out | Content scales, no horizontal scroll |

---

## Module 6 — Performance Testing

| TC-ID | Test Case | Tool | Expected Result | Priority |
|---|---|---|---|---|
| PERF-001 | Page load time | Chrome DevTools | Under 3 seconds on standard connection | P1 |
| PERF-002 | Image optimization | DevTools Network tab | Images under 200KB each, WebP preferred | P2 |
| PERF-003 | Slow network simulation | DevTools throttle to 3G | Page usable within 8 seconds | P2 |
| PERF-004 | JavaScript errors | DevTools Console | Zero uncaught errors | P1 |
| PERF-005 | Memory leaks | DevTools Performance tab | Memory stable after 5 mins of use | P2 |
| PERF-006 | API response time | DevTools Network tab | API calls resolve under 2 seconds | P2 |

---

## Module 7 — Playable Ad / Interactive Content Testing

*Based on HTML5 ad QA experience across Disney, EA, King, Netflix, Nintendo campaigns*

| TC-ID | Test Case | Steps | Expected Result | Priority |
|---|---|---|---|---|
| AD-001 | Ad loads on first visit | Open ad URL fresh | Ad renders within 2 seconds, no blank screen | P1 |
| AD-002 | Interactive elements respond | Tap/click all buttons | Each interaction triggers correct animation/action | P1 |
| AD-003 | Ad completes full cycle | Play through to end | End screen / CTA appears correctly | P1 |
| AD-004 | iOS Safari rendering | Open on iPhone Safari | No layout breaks, touch works correctly | P1 |
| AD-005 | Android Chrome rendering | Open on Android Chrome | No layout breaks, touch works correctly | P1 |
| AD-006 | Animation frame rate | Play on mid-range device | Smooth animation, no stuttering | P2 |
| AD-007 | Audio on/off | Toggle sound if present | Audio plays/mutes correctly | P2 |
| AD-008 | Replay functionality | Click replay/restart | Ad resets cleanly to start | P2 |
| AD-009 | CTA button tracking | Click CTA | Redirect to correct URL, tracking fires | P1 |
| AD-010 | Orientation change | Rotate device mid-ad | Ad adapts or locks orientation cleanly | P2 |
| AD-011 | Network interruption | Cut wifi mid-load | Graceful error or cached playback | P2 |
| AD-012 | Multiple rapid taps | Tap same element 10x fast | No duplicate triggers, no crash | P2 |

---

## Test Execution Summary Template

```
Project:          [Project Name]
Build Version:    [v1.0.0]
Test Date:        [YYYY-MM-DD]
Tester:           Yash Somaiya
Environment:      [Browser/Device]

Total Test Cases: 
Passed:           
Failed:           
Blocked:          
Not Executed:     

Pass Rate:        %
Sign-off:         [ ] Ready for release  [ ] Requires fixes
```
