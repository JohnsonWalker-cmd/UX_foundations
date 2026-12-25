# WAEC Ghana: client audit report

Two problems take priority on the results journey: the checker voucher link stops before checkout, and the WASSCE form shrinks on a phone. Six findings can wait; two are polish.

Scope: ten findings from five public journeys, 23 December 2026, with a targeted recheck on 24 December. The first verification portal explains institutional account requests in its FAQ; missing account guidance is not counted. We tested on a phone and a laptop. Recorded mobile measurements used an emulated viewport. Stage calls identify where an issue could have been caught; support calls and missed deadlines are risks, not measured outcomes. See [evaluation and screenshots](evaluation.md).

## Must resolve before build work proceeds

### H10-01 — Voucher purchase link ends at a 404

| | |
|---|---|
| **Where / task** | waecgh.org (menu, FAQ, search) and the waecdirect "buy voucher" banner, which returns a 404. "I want to buy a checker PIN." |
| **Heuristic** | 10, Help and Documentation |
| **Stage** | Build |
| **Why this stage** | The purchase action is present, but its destination returns a server error before checkout. |
| **Cost** | An end-to-end link check could catch this before release. It now takes a check across the live checker and vendor endpoint, also linked by the MoMo advert. |
| **Severity** | High: the tested purchase route stops before checkout. Not evidence that all sellers are unavailable. |
| **User impact** | A candidate cannot purchase the required voucher through this link. Other sellers were not ruled out. |
| **Reach** | Candidates without a PIN who follow this purchase link. |
| **Business consequence** | Candidates unable to buy here may need help from their school or WAEC, particularly during a results release. |
| **Tier** | Must resolve first |
| **Tier reasoning** | Improving the results form does not help a candidate stopped at the purchase step that precedes it. |


### H4-01 — WASSCE result checker displays at about one-third size on a phone

| | |
|---|---|
| **Where / task** | ghana.waecdirect.org, reached from RESULTS → RESULT CHECKER → "WASSCE (School and Private)". "I want to check my results." |
| **Heuristic** | 4, Consistency and Standards |
| **Stage** | Build |
| **Why this stage** | Sending WASSCE candidates to a dedicated checker is a sound decision; the page was simply built as a fixed 1069 px desktop layout with no mobile viewport, so on a phone it renders at 0.37× with a 21×7 px Submit button. That is the right page implemented wrongly for the device. |
| **Cost** | At build, a viewport setting and one look at the page on a phone. Now the page has to be reworked into a phone layout, and the ad blocks placed around the fixed desktop grid have to be re-placed with it. |
| **Severity** | High. At initial phone scale, the Submit button measured about 21 × 7 px. The scale issue persisted on 24 December; the earlier load delay did not recur and is not part of this judgement. |
| **User impact** | A candidate on a phone has to zoom and pan to fill in each field and hit a 7 px button on the page that shows their WASSCE result. |
| **Reach** | Every WASSCE candidate checking on a phone, which the brief says is most candidates, all arriving in the same hour on results day. |
| **Business consequence** | Failed or abandoned checks on results day become calls to schools and offices, and candidates who give up risk missing admission deadlines. |
| **Tier** | Must resolve first |
| **Tier reasoning** | This is the screen that delivers the WASSCE result. Any other improvement to the results journey ends on a page most candidates cannot comfortably use. Placement depends on condition: on a laptop the page is readable. |

## Should address in a later iteration

### H10-02 — Correction steps exist only inside a collapsed panel on a separate portal

| | |
|---|---|
| **Where / task** | FAQ "Can I effect corrections to my entries?" and unified.ghanawaec.org → "BIODATA MODIFICATION AND ADDITION OF SUBJECTS" panel. "I want to fix a problem with my registration." |
| **Heuristic** | 10, Help and Documentation |
| **Stage** | Design |
| **Why this stage** | Someone decided that the correction process would be described only inside the private-candidate registration portal, behind a collapsed panel, and named it "Penalty module" without saying where it is. The FAQ on the main site was written to point back to "www.waecgh.org". The placement and naming are decisions, not rendering faults. |
| **Cost** | At design, one decision on where correction help lives and what it is called. Now it means revisiting with the registration owner how corrections are explained across waecgh.org, the FAQ and the portal, and the bank-invoice step has been built into the process the text describes. |
| **Severity** | High. A candidate with a wrong entry may not find out how to fix it at all, and the one set of steps cannot be followed without knowing where the module is. |
| **User impact** | A candidate with a wrong entry is sent in a circle by the FAQ, and the real steps refer to a module they cannot locate, with a bank visit at the end. |
| **Reach** | Private candidates with a registration error. Conditional on timing: BECE private registration for 2027 is open from 20 November 2026 to 20 January 2027, so this is live now. |
| **Business consequence** | Uncorrected entries reach the exam, and candidates queue at offices or call staff to ask how to correct; the deadline does not move. |
| **Tier** | Later iteration |
| **Tier reasoning** | Private candidates can find instructions on the registration portal, but waiting leaves FAQ readers to locate that route themselves before the deadline. |


### H6-02 — 2027 BECE private timetable missing from the public list

| | |
|---|---|
| **Where / task** | unified.ghanawaec.org → Download → "2027 BECE (PC) TIMETABLE". "I want to find my exam timetable." |
| **Heuristic** | 6, Recognition Rather than Recall |
| **Stage** | Design |
| **Why this stage** | Publishing the 2027 timetable only as a download inside the registration portal is a decision about where content lives; the page built for timetables was not part of it. |
| **Cost** | At design, a rule that every timetable appears on /timetable/. Now two publishing places exist, run by different systems, and candidates may already have bookmarked either. |
| **Severity** | Medium. The timetable exists, but only those who know to look find it. |
| **User impact** | A 2027 private candidate looking on the Timetables page does not find their timetable unless they already know to look inside the registration portal. |
| **Reach** | 2027 BECE private candidates; conditional on the current registration window. |
| **Business consequence** | Calls asking for the timetable that WAEC has in fact published. |
| **Tier** | Later iteration |
| **Tier reasoning** | The timetable is listed on the registration portal. Waiting costs private candidates a second search rather than making the document unavailable. |


### H7-03 — Landscape timetable PDF cannot be read at phone width; download is in an overflow menu

[After one zoom: cropped timetable columns](evidence/H7-03-2.png)

| | |
|---|---|
| **Where / task** | /timetable/ → WASSCE PC cover → DearFlip viewer. "I want to find my exam timetable." |
| **Heuristic** | 7, Flexibility and Efficiency of Use |
| **Stage** | Prototype |
| **Why this stage** | Showing an 11-page landscape table inside a flipbook was a reasonable desk decision; one candidate trying to read a single exam date on a phone would have shown the zoom-and-pan problem and the hidden download. The portrait BECE PDF is readable, so the decision only fails for the format was not shown to work on a phone. |
| **Cost** | At prototype, one phone check per PDF format. Now every landscape timetable has been published into the viewer the same way. |
| **Severity** | Medium. Readable with effort, or downloadable once the menu is found. |
| **User impact** | A WASSCE candidate has to zoom and pan sideways to read one row of their timetable. |
| **Reach** | WASSCE candidates on phones; landscape PDF only (1/1). |
| **Business consequence** | Misread dates risk missed papers; some candidates ask schools instead. |
| **Tier** | Later iteration |
| **Tier reasoning** | Survivable with zoom, and the content problem comes first. Waiting costs effort and some misreading risk for WASSCE candidates. |


### H8-01 — Fixed header takes 53% of the phone screen on the private registration portal

| | |
|---|---|
| **Where / task** | unified.ghanawaec.org BECE page. "I want to fix a problem with my registration." |
| **Heuristic** | 8, Aesthetic and Minimalist Design |
| **Stage** | Build |
| **Why this stage** | The same header is 9% of a laptop screen; at phone width the fixed header grows to 451 of 844 px and the logo overlaps the panels. The design is fine on desktop and the phone implementation missed it. |
| **Cost** | At build, a phone-width check of a fixed element. Now it is a defect fix on a portal mid-registration window. |
| **Severity** | High. The correction instructions are read through less than half the screen with text covered. |
| **User impact** | The candidate reads the correction instructions through less than half a screen, with the logo over the words. |
| **Reach** | Private candidates on phones, during registration windows only. |
| **Business consequence** | Harder reading of instructions that already do not say where to go (H10-02). |
| **Tier** | Later iteration |
| **Tier reasoning** | High severity but placed below H10-02 deliberately: the text it obscures is the problem to fix first. A candidate can still scroll and read; waiting costs difficulty, not a blocked task. Placement is conditional on the registration window. |


### H2-02 — Certificate verification is under RESULTS, split into two unexplained options

| | |
|---|---|
| **Where / task** | Phone menu, CERTIFICATES and RESULTS → CORPORATE RESULT VERIFICATION 1 / 2. "I want to check that a candidate's certificate is real." |
| **Heuristic** | 2, Match Between the System and the Real World |
| **Stage** | Design |
| **Why this stage** | Filing verification under RESULTS, numbering two portals "1" and "2", and adding a third (Result Confirmation) without explanation follow WAEC's internal split of services, not an employer's task. That is grouping and naming, decided wrongly. |
| **Cost** | At design, deciding the employer's single entry point. Now three portals on three domains exist, each with its own sign-in or payment, and the menu has been built around them. |
| **Severity** | High. An employer may not find verification at all, or pick the wrong portal. |
| **User impact** | An employer looking under "Certificates" finds nothing, and once under Results has three portals to choose from with no basis for choosing. |
| **Reach** | Universities and employers, a far smaller and less time-pressured group than candidates. |
| **Business consequence** | Lost trust in verification and letters or calls to WAEC asking how to verify. |
| **Tier** | Later iteration |
| **Tier reasoning** | High severity, but reach is low and this group has no results-day spike or fixed deadline; candidate journeys come first. Waiting costs verification requests by phone and letter. |


### H4-07 — E-Verifier labels one sign-in field both “Email” and “Username”

- **Stage: Build.** The label and hint on one deployed control disagree. Checking their wording against the accepted sign-in identifier would reveal the mismatch; the audit did not establish which identifier the portal accepts.
- **Cost:** One field check before release; now the live copy must be checked against the portal’s actual sign-in behaviour.
- **Severity and user impact: Low.** An institution with different email and username values must decide which to try. No login failure was observed.
- **Reach:** Signed-out institutions using Corporate Result Verification 2, especially first-time users.
- **Business consequence:** Uncertainty at sign-in could delay a verification or generate a support enquiry; neither was measured.
- **Tier: Later iteration.** The sign-in form remains reachable, but the ambiguity concerns a required credential, not cosmetic wording. Waiting leaves users to resolve that ambiguity themselves.

## Lower-priority polish

### H3-01 — Full-screen notice popup returns on every home-page load

| | |
|---|---|
| **Where / task** | Home page on load. Any task. |
| **Heuristic** | 3, User Control and Freedom |
| **Stage** | Prototype |
| **Why this stage** | Showing notices in a popup is a defensible decision; watching one candidate go back to the home page twice would have shown that the dismissal, even "I Understand", is not remembered. The repeat only shows up in use, not on a design board. |
| **Cost** | At prototype, one session with a return to the home page. Now it is a change on the most-visited page. |
| **Severity** | Medium. One tap each time, but it covers the whole phone screen. |
| **User impact** | Every return to the home page costs a dismissal before the user can continue, and on a phone the whole screen is covered until they do. |
| **Reach** | Every visitor on every home-page load. |
| **Business consequence** | Minor friction; no calls expected from this alone. |
| **Tier** | Polish |
| **Tier reasoning** | It reaches everyone but costs one tap and blocks nothing. Honestly polish. |


### H8-04 — reCAPTCHA badge covers the end of buttons

| | |
|---|---|
| **Where / task** | Every waecgh.org page, bottom-right; seen on the registration page. "I want to fix a problem with my registration." |
| **Heuristic** | 8, Aesthetic and Minimalist Design |
| **Stage** | Build |
| **Why this stage** | The badge's default fixed position was left on top of content; a placement defect, not a design choice. |
| **Cost** | At build, a check of the page with the badge in place. Now a site-wide styling fix. |
| **Severity** | Low. Hides part of one button label. |
| **User impact** | Part of a button label is hidden behind the badge. |
| **Reach** | Phone users on pages with content in the bottom-right. |
| **Business consequence** | Negligible. |
| **Tier** | Polish |
| **Tier reasoning** | Honestly polish. |
