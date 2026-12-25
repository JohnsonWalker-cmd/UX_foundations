# WAEC Ghana: heuristic evaluation

Ten distinct findings across the five tasks in the brief. First pass 23 December 2026; selected observations rechecked on 24 December, signed out. We tested on a phone and a laptop. Recorded mobile measurements used a 390 x 844 emulated viewport. Start at https://waecgh.org/ and dismiss the Public Notice where shown. No real candidate data or transactions.

## 2. Match Between the System and the Real World

### H2-02 — Certificate verification is under RESULTS, split into two unexplained options

| Field | |
|---|---|
| **Where** | Phone menu. `waecgh.org → close popup → ☰ → CERTIFICATES` and `☰ → RESULTS → CORPORATE RESULT VERIFICATION` (URL: https://waecgh.org/) |
| **Task** | "I want to check that a candidate's certificate is real." |
| **What happened** | CERTIFICATES lists Overview, Collection Form, Certificate Request and Result Attestation; verification is not mentioned. Under RESULTS, CORPORATE RESULT VERIFICATION expands to "…VERIFICATION 1" (rvs.waecdirect.org) and "…VERIFICATION 2" (verify.waecgh.org) with no text on the difference. A third route, RESULT CONFIRMATION, leads to resultconfirmation.waecgh.org. RESULTS OVERVIEW says verification "can also be done online … at www.waecgh.org" and links to the home page. |
| **User impact** | An employer looking under "Certificates" finds nothing, and once under Results has three portals to choose from with no basis for choosing. |
| **Heuristic, and the breach** | 2, Match Between the System and the Real World. An employer's word for the job is "verify a certificate", but the site files it as a result service with numbered labels, so the menu follows WAEC's internal split, not the visitor's task. |
| **Conditions** | Phone, 1/1 (menu labels are static). |
| **Evidence** | [H2-02.png](evidence/H2-02.png) |

## 3. User Control and Freedom

### H3-01 — Full-screen notice popup returns on every home-page load

| Field | |
|---|---|
| **Where** | Home page on load (URL: https://waecgh.org/) |
| **Task** | Any task; the popup appears before the menu can be used. |
| **What happened** | A full-screen "Public Notice" popup covers the page on every load. Notice 1/2 "Discontinuation of GBCE & ABCE" shows "Next notice in 25s"; notice 2/2 "WASSCE for Private Candidates, 2026 – Second Series" shows "Closes in 24s". "I Understand" and "×" both close it. On the next home load it appears again; this happened once after "I Understand" and on the other loads after "×". |
| **User impact** | Every return to the home page costs a dismissal before the user can continue, and on a phone the whole screen is covered until they do. |
| **Heuristic, and the breach** | 3, User Control and Freedom. The user's choice to dismiss the notice, including pressing "I Understand", is not kept, so the user cannot leave the interruption behind. |
| **Conditions** | Phone (3) and laptop (1), 4/4 home loads in the same browser session. On 24 December the notice read “Notice 1 of 4” and appeared on both home loads. Persistence after “I Understand” was not retested. |
| **Evidence** | [H3-01.png](evidence/H3-01.png) |

## 4. Consistency and Standards

### H4-01 — WASSCE result checker displays at about one-third size on a phone

| Field | |
|---|---|
| **Where** | `waecgh.org → close popup → ☰ → RESULTS → RESULT CHECKER (first tap opens a third level, second tap opens the page) → "WASSCE (School and Private)"` (URL: https://ghana.waecdirect.org/) |
| **Task** | "I want to check my results." |
| **What happened** | The page has no mobile viewport setting. It lays out at 1069 px and is scaled to about 0.37×: 13 px text shows at about 5 px, inputs are about 8 px tall and "Submit" is about 21×7 px. On 24 December the WASSCE checker again rendered at 0.365× on the emulated phone. |
| **User impact** | A candidate on a phone has to zoom and pan to fill in each field and hit a 7 px button on the page that shows their WASSCE result. |
| **Heuristic, and the breach** | 4, Consistency and Standards. Phone web pages are expected to fit the screen width; this one renders as a shrunken desktop page, so none of the platform's touch-size or text-size conventions apply. |
| **Conditions** | Phone, 2/2. The laptop renders it readably. Not tested on results day. |
| **Evidence** | [H4-01.png](evidence/H4-01.png) |

### H4-07 — E-Verifier labels one sign-in field both “Email” and “Username”

- **Where:** Home → RESULTS → CORPORATE RESULT VERIFICATION → CORPORATE RESULT VERIFICATION 2 → https://verify.waecgh.org/.
- **Task:** Sign in as an institution to verify a candidate’s result.
- **What happened:** The field label reads “Email”; the hint inside the same field reads “Username”.
- **Heuristic and breach:** 4, Consistency and Standards. The same control gives two names for the identifier it requests, without saying whether they are interchangeable.
- **User impact:** An institution whose username differs from its email cannot tell which to enter from this field alone. Neither value was submitted; no failed login is claimed.
- **Conditions:** Signed out, phone emulation; seen on 23 December and again on 24 December 2026.
- **Evidence:** [E-Verifier login, 23 December](evidence/H10-03-2.png).

## 6. Recognition Rather than Recall

### H6-02 — 2027 BECE private timetable missing from the public list

| Field | |
|---|---|
| **Where** | `waecgh.org → ☰ → EXAMINATIONS → REGISTER FOR EXAMINATIONS → "BECE PRIVATE REGISTRATION" → "Download" panel` (URL: https://unified.ghanawaec.org/Home/GeneralInformation/BECE) |
| **Task** | "I want to find my exam timetable." |
| **What happened** | The Download list includes "2027 BECE (PC) TIMETABLE". It is not on https://waecgh.org/timetable/. The same page shows the registration period "From 20-11-2026 … To 20-01-2027". |
| **User impact** | A 2027 private candidate looking on the Timetables page does not find their timetable unless they already know to look inside the registration portal. |
| **Heuristic, and the breach** | 6, Recognition Rather than Recall. The timetable is only reachable by someone who remembers that it lives in a separate registration site; the page built for timetables does not show it. |
| **Conditions** | Laptop 1/1; Timetables page checked on phone and laptop 2/2. |
| **Evidence** | [H6-02.png](evidence/H6-02.png) |

## 7. Flexibility and Efficiency of Use

### H7-03 — Landscape timetable PDF cannot be read at phone width; download is in an overflow menu

| Field | |
|---|---|
| **Where** | `/timetable/ → tap "2026 WASSCE PC (Second Series)"` → DearFlip viewer, then "+" and the "…" menu (URL: https://waecgh.org/timetable/) |
| **Task** | "I want to find my exam timetable." |
| **What happened** | The 11-page landscape table fits the screen width with text too small to read. After one "+", the DATE column is cut off on the left and TIME on the right, and a WAEC-logo watermark sits behind the text. "Download PDF File" is only in the "…" menu, next to "Turn on/off Sound". The portrait "2026 BECE SC & PC" PDF fitted the width with small but readable text. |
| **User impact** | A WASSCE candidate has to zoom and pan sideways to read one row of their timetable. |
| **Heuristic, and the breach** | 7, Flexibility and Efficiency of Use. Reading one exam date takes repeated zooming and panning, and the faster path (downloading the file) is hidden behind an unlabelled menu. |
| **Conditions** | Phone, 1/1 for the landscape PDF; the portrait PDF did not show the problem. Download menu seen on laptop 1/1. |
| **Evidence** | [H7-03.png](evidence/H7-03.png), [H7-03-2.png](evidence/H7-03-2.png) (zoomed, cropped), [H7-03-3.png](evidence/H7-03-3.png) (download menu) |

## 8. Aesthetic and Minimalist Design

### H8-01 — Fixed header takes 53% of the phone screen on the private registration portal

| Field | |
|---|---|
| **Where** | `waecgh.org → ☰ → EXAMINATIONS → REGISTER FOR EXAMINATIONS → "BECE PRIVATE REGISTRATION"` (URL: https://unified.ghanawaec.org/Home/GeneralInformation/BECE) |
| **Task** | "I want to fix a problem with my registration." |
| **What happened** | The fixed header is 451 of 844 px tall. While scrolling, the logo covers the panel headings and the start of the text, including the "BIODATA MODIFICATION AND ADDITION OF SUBJECTS" panel. On the laptop the header is 94 of 1080 px. |
| **User impact** | The candidate reads the correction instructions through less than half a screen, with the logo over the words. |
| **Heuristic, and the breach** | 8, Aesthetic and Minimalist Design. A logo and title occupy more of the screen than the instructions the page exists to deliver. |
| **Conditions** | Phone, 2/2. |
| **Evidence** | [H8-01.png](evidence/H8-01.png), [H8-01-2.png](evidence/H8-01-2.png) |


### H8-04 — reCAPTCHA badge covers the end of buttons

| Field | |
|---|---|
| **Where** | Every waecgh.org page, bottom-right; seen on `☰ → EXAMINATIONS → REGISTER FOR EXAMINATIONS` (https://waecgh.org/register-for-examinations/) |
| **Task** | "I want to fix a problem with my registration." |
| **What happened** | The badge is fixed bottom-right and covers "(SECOND SERIES)" on the second registration button. |
| **User impact** | Part of a button label is hidden behind the badge. |
| **Heuristic, and the breach** | 8, Aesthetic and Minimalist Design. A fixed element with no task value sits on top of task content. |
| **Conditions** | Phone, 3/3. |
| **Evidence** | [H8-04.png](evidence/H8-04.png) |

## 10. Help and Documentation

### H10-01 — Voucher purchase link ends at a 404

| Field | |
|---|---|
| **Where** | waecgh.org (menu, tiles, FAQ, search), then `RESULT CHECKER → "WASSCE (School and Private)" → yellow "You can buy your Result Checker voucher [Here]" banner` (URL: https://waecghmomo.vatebra.com/services/purchase/RCK). Also waecdirect "Scratchcard Outlets" (/outlets.htm). |
| **Task** | "I want to buy a checker PIN." |
| **What happened** | The FAQ says "Buy a scratch card and log on to www.waecgh.org." with no place to buy. The waecdirect banner (an image about 6 px tall on the phone, no alt text) leads to "Server Error / 404 - File or directory not found." (3/3 on 23 December; the banner and MoMo advert both returned 404 again on 24 December). "Scratchcard Outlets" lists 10 WAEC branch offices, with "Copyright WAEC(Ghana), 2013". Stopped here; nothing bought. |
| **User impact** | A candidate cannot purchase the required voucher through this link. Other sellers were not ruled out. |
| **Heuristic, and the breach** | 10, Help and Documentation. The only instruction says "buy a scratch card" without saying where, and the one link that would show where returns a 404. |
| **Conditions** | Banner: 3/3 on 23 December. Neither tested advert reached checkout on 24 December. |
| **Evidence** | [H10-01.png](evidence/H10-01.png) (404), [H10-01-2.png](evidence/H10-01-2.png) (outlets, 2013), [H10-01-3.png](evidence/H10-01-3.png) (FAQ) |


### H10-02 — Correction steps exist only inside a collapsed panel on a separate portal

| Field | |
|---|---|
| **Where** | (a) FAQ "Can I effect corrections to my entries?" (https://waecgh.org/faq/). (b) `REGISTER FOR EXAMINATIONS → "BECE PRIVATE REGISTRATION" → tap "BIODATA MODIFICATION AND ADDITION OF SUBJECTS"` (https://unified.ghanawaec.org/Home/GeneralInformation/BECE) |
| **Task** | "I want to fix a problem with my registration." |
| **What happened** | (a) The answer says corrections are "allowed subject to the payment of a penalty. Full details are available at www.waecgh.org." with no link. (b) The panel says to "use the Penalty module… Login with email and password, select Penalty Type… An invoice… take to the bank for payment… modifications will not be effected… unless payment is made at the bank." The page does not say where the Penalty module is. |
| **User impact** | A candidate with a wrong entry is sent in a circle by the FAQ, and the real steps refer to a module they cannot locate, with a bank visit at the end. |
| **Heuristic, and the breach** | 10, Help and Documentation. The FAQ points back to the site it is on, and the one set of steps names a "Penalty module" without saying where to find it. |
| **Conditions** | Phone. (a) 1/1, (b) 1/1 (static text). Candidate login not used. |
| **Evidence** | [H10-02.png](evidence/H10-02.png) (FAQ), [H10-02-2.png](evidence/H10-02-2.png) (panel) |
