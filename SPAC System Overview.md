# SPAC — Social Protection Assistance Card

**City of San Pedro, Laguna · Barangay Laram Pilot**

SPAC is a student capstone prototype of a social-protection and aid-distribution system. It shows how a barangay can register households, verify eligibility, issue RFID assistance cards with a QR backup, scan and release aid, and block duplicate claims — while City Hall monitors coverage and the superadmin handles approvals.

> SPAC runs entirely in the browser: every name, FIN, figure and record in it is sample data, and nothing is sent to a server.

---

## 1. At a glance

| Item | Detail |
|---|---|
| Type | Single-file web prototype (one `.html` file) |
| Users | Barangay staff, City Hall staff, Superadmin, Resident |
| Pilot site | Barangay Laram (Zones 1–10) |
| Card identity | RFID UID + QR backup encoding `SPAC:FIN:<id>` |
| Tech | Plain HTML/CSS/JavaScript, no backend, no build step |
| Libraries (CDN) | `qrcode-generator` (renders QR), `jsQR` (camera decoding) |
| Data | Seeded in-memory sample data; resets on reload |
| Login | Demo accounts in the page source, plus a bypass option |
| Theme | Light and dark, follows the OS preference on first load |

**Run it:** open `SPAC Capstone Prototype 3.html` in a modern browser. Sign in with a demo account, or use **Skip credentials and enter**.

---

## 2. The problem it models

Aid distribution at the barangay level usually means paper lists, manual ID checks, and no shared record of who already claimed what. That creates three recurring problems:

1. **Duplicate claims** — the same household collects the same program twice.
2. **Unverifiable eligibility** — staff cannot quickly confirm who qualifies.
3. **No accountability trail** — residents who miss aid have no easy way to report it, and staff have no audit history.

SPAC addresses each with a family registry, a program catalogue, a scan-and-release flow, and an audit log.

---

## 3. Roles and permissions

The sidebar changes with the role, so each user only sees the tools they need.

| Role | Demo login | What they do | Workspace views |
|---|---|---|---|
| **Barangay Staff** | `barangay` / `laram123` | Register families, issue IDs, scan and release aid | Dashboard, Map, Families, Scanner, Applications, Missing reports, Eligibility, RFID ID, Alerts, Reports |
| **City Hall Staff** | `cityhall` / `pedro123` | Monitor barangays, verify claims, review documents | Same views, but read-only on family records; Dashboard has a barangay filter |
| **Superadmin** | `superadmin` / `admin123` | Approve accounts, scanners and programs | Dashboard, Approvals, Barangays, Alerts, Reports |
| **Resident** | `resident` / `fin1001` | Apply for assistance and follow up | My record, Apply, My applications, Report missing aid |

### Capability differences

- **Barangay** can add/edit a family, assign or replace an RFID card, deactivate/reactivate, and release aid.
- **City Hall** can view and flag a family for an eligibility discrepancy, but cannot edit or release.
- **Superadmin** sees approvals and city-wide onboarding, not the day-to-day registry.
- **Resident** is scoped to household **FIN 1001** only.

---

## 4. Signing in

The entry screen is a login page with a role selector, username/employee ID, password, and a "Keep me signed in" checkbox. Wrong credentials show an inline error and keep what you typed.

### Demo accounts

| Role | Username | Password |
|---|---|---|
| Barangay Staff | `barangay` | `laram123` |
| City Hall Staff | `cityhall` | `pedro123` |
| Superadmin | `superadmin` | `admin123` |
| Resident | `resident` | `fin1001` |

### Bypassing login

Three ways, useful for demos and walkthroughs:

1. **Skip credentials and enter** button — enters as whichever role is selected in the dropdown.
2. **URL parameter** — open the file with `?bypass=1`, optionally `&role=city` (values: `barangay`, `city`, `super`, `resident`).
3. **Remembered session** — signing in or bypassing stores the session, so a reload keeps you inside until you sign out or close the tab.

### Session behaviour

- Default storage is `sessionStorage` (per tab).
- Ticking **Keep me signed in** moves it to `localStorage`.
- The key is `spac.session` and holds `{ role, user, bypass }`.
- **Sign out** clears both stores and returns to the login page.

---

## 5. Feature walkthrough

### 5.1 Dashboard

A live snapshot for the signed-in role:

- **Stat cards** — active families, residents covered, claims released, pending applications (or pending approvals for the superadmin), unresolved alerts.
- **Recent releases** — the last five `CLAIMED` records.
- **Coverage by zone** — a bar for Zones 1–10.
- For **City Hall**, a barangay selector. Non-pilot barangays show an empty state ("no records yet").

### 5.2 Map

- An illustrated 27-barangay map of San Pedro City with **Laram** highlighted.
- A separate illustration of Laram's Zones 1–10.
- A table of active families by zone (FIN, head, RFID UID).
- Labelled as illustration only — not real boundaries.

### 5.3 Families (registry)

- Table of households: FIN, head of family, zone, member count, status, and a **View** action. The list shows **10 rows at a time** with a sticky header; scroll the list to reach the rest.
- Selecting a family opens its detail card, including a rendered **RFID ID card**.
- **Barangay staff** can:
  - Edit head, zone and member count.
  - Assign or replace the RFID card (generates a random `04……` UID).
  - Deactivate or reactivate the record.
  - Register a new family.
- **City Hall / other roles** can flag an eligibility discrepancy instead.

### 5.4 Scanner (the core flow)

A three-step wizard: **Read card → Verify claim → Release aid.**

1. Choose an assistance program and the card presented.
2. Verify by one of three methods:
   - **Scan QR with camera** — opens the device camera and decodes the card's QR.
   - **Simulate RFID tap** — pretends the card was tapped.
   - **Use QR backup** — same as a tap but labelled as QR.
3. On success, confirm release. A receipt is generated (reference, program, household, timestamp, staff).

**Blocking rules built into the scan:**

| Condition | Result |
|---|---|
| Family record is inactive | Claim rejected |
| RFID tap but no card assigned | Rejected — "Use the QR backup" |
| Same FIN + program already `CLAIMED` | Duplicate claim blocked; a `REJECTED` record and an alert are created |

> Try **FIN 1002** with **Pamaskong Handog** to see a duplicate claim blocked.

### 5.5 Applications

Staff review submitted applications and **Approve** or **Reject** them. Each row shows the household, program, reference, and number of attached documents.

### 5.6 Missing-aid reports

Residents report assistance that never arrived. Staff review and **Approve** or **Reject** each report.

### 5.7 Eligibility

- **Sample rule:** an *active* family with **4 or more members** is eligible.
- Shows eligible-family count, active-family count, eligibility rate, a heat-style zone grid, and a zone comparison table.
- The rule is intentionally simple and marked as replaceable with real criteria.

### 5.8 RFID ID cards

- Live card preview with the City seal, household name, FIN, zone, members, RFID UID and QR code.
- Upload a background image (PNG/JPG) — it stays in the browser and is not uploaded anywhere.
- Choose which family to preview.
- The QR is the backup when a card is lost or a reader fails.
- PDF templates and printing are **not** part of the prototype.

### 5.9 Alerts

- Lists system alerts (e.g. blocked duplicate claims).
- **Mark resolved** closes an alert.
- New alerts are created automatically when a duplicate claim is blocked.

### 5.10 Reports & audit

- **Distribution report** — copy all release records as CSV (pastes into Excel).
- **Distribution records** table — reference, FIN, program, status, when, by.
- **Audit log** — every action taken in the current session, with user and timestamp.

### 5.11 Approvals (superadmin)

Pending requests for **user accounts**, **scanner accounts** and **assistance programs**, each approvable or rejectable.

### 5.12 Barangays (superadmin)

Onboarding status across the city: Laram is the pilot site (with live family/resident counts); Cuyab, Landayan and Magsaysay are marked "not yet onboarded".

### 5.13 Resident workspace

- **My record** — household card and details (head, FIN, zone, members, RFID UID) plus assistance received.
- **Apply** — pick a program and tick off its requirements to submit.
- **My applications** — track status (Pending / Approved / Rejected).
- **Report missing aid** — describe what happened and follow the report's status.

---

## 6. Assistance programs

| Program | Per | Requirements |
|---|---|---|
| Pamaskong Handog | Family | Barangay ID, Proof of residency |
| Cash Assistance | Family | Barangay ID, Certificate of indigency |
| Solo Parent | Individual | Barangay ID, Solo Parent ID, Child's birth certificate |
| TUPAD | Individual | Barangay ID, Valid government ID |

Programs marked **individual** count per person; **family** programs count per household.

---

## 7. Data model

All state lives in one in-memory object, `S`, reshaped by `seed()`:

```js
S = {
  families:   [{ id, head, zone, members, rfid, active, flag }],
  records:    [{ ref, fam, prog, status, by, at }],   // CLAIMED / REJECTED
  apps:       [{ ref, fam, prog, docs, status }],
  missing:    [{ ref, fam, prog, note, status }],
  approvals:  [{ k, n, s }],                          // kind, name, status
  alerts:     [{ at, m, done }],
  audit:      [{ at, who, a }],
  seq:        Number                                  // reference counter
}
```

### Key fields

- **FIN** — Family Identification Number, e.g. `1001`. The primary household key.
- **RFID UID** — card identifier, e.g. `04A1B2C3`. May be blank (QR backup only).
- **zone** — 1–10 within Barangay Laram.
- **status** — families: Active / Inactive / Flagged; claims: CLAIMED / REJECTED; applications & reports: Pending / Approved / Rejected; approvals: Pending / Approved / Rejected.

### Sample data

- **24 families** across Zones 1–10 (FIN 1001–1024), including inactive and flagged examples.
- **27 barangays** in the city list; Laram is the only one with records.
- Seeded **distribution records**, **applications**, **missing-aid reports**, **approvals** and **alerts** so every screen has something to show.

---

## 8. Business rules

1. **Eligibility** — `family.active && family.members >= 4`.
2. **One claim per program per cycle** — a second claim of the same program for the same FIN is rejected.
3. **Inactive families cannot claim.**
4. **RFID taps require an assigned card**; otherwise the QR backup must be used.
5. **Release is explicit** — verification does not release aid; staff must confirm.
6. **Every action is logged** to the session audit trail.
7. **QR identity** is `SPAC:FIN:<id>`; anything else is treated as an invalid card.

---

## 9. Technical notes

### Structure

The whole app is one HTML file:

- **CSS** — design tokens (CSS custom properties), layout, components, login, camera, dark theme.
- **Logo** — the Laram *Landless Residents Amelioration Movement* seal (`logo.jpg`) is embedded in the page as a base64 data URI, so the HTML stays self-contained.
- **Two CDN scripts** — `qrcode-generator` and `jsQR`.
- **One inline script** — all behaviour:
  - `$`, `esc`, `svg`, `I` — DOM helper, HTML escaping, icon set.
  - `ROLES`, `ACCOUNTS`, `PROGRAMS`, `BRGYS` — configuration data.
  - `seed()` — builds the sample state.
  - Render helpers — `fam`, `now`, `log`, `ref`, `toast`, `pill`, `table`, `btn`, `opts`, `qrImg`, `idCard`, `picture`.
  - `META` + `V` — page titles and each screen's markup.
  - Session functions — `saveSession`, `signIn`, `signOut`, `restoreSession`.
  - `render()` — draws the login page or the app shell.
  - `A` — user actions (navigate, scan, release, approve, CSV, etc.).
  - Camera helpers — `openScanner`, `stopCam`, `finishScan`.
  - `F` — form handlers (login, register, edit, apply, report missing).
  - Event delegation for clicks, changes, submits and file uploads.
  - Init — `seed()`, URL bypass or session restore, then `render()`.

### Rendering

No framework. `render()` rebuilds `#root` via `innerHTML` from template strings, then event delegation on the document handles `data-a` (action), `data-f` (form), and `data-c` (change) attributes. This keeps the prototype simple and readable.

### Storage and security

- Login is **client-side only**; credentials sit in the page source. This is fine for a demo but is not real authentication.
- Session data is the only persisted state; all business data is in memory and resets on reload via **Reset data** or a refresh.
- The RFID background image never leaves the browser.

### Browser requirements

- A modern browser with `getUserMedia` for the camera scanner.
- Camera access generally requires a secure context (HTTPS or localhost); opening the file directly may block the camera depending on the browser. The **Simulate RFID tap** and **Use QR backup** buttons work everywhere.
- The QR decoder and QR generator load from a CDN, so camera/QR features need a connection the first time.

---

## 10. What is simulated / out of scope

- No backend, database, or real authentication.
- No real RFID hardware — taps are simulated.
- No server-side file upload, PDF generation or card printing.
- No multi-user sync — each browser tab has its own data.
- Sample eligibility rule only.
- The map is an illustration, not real geography.
- Records, approvals and alerts are seeded samples.

---

## 11. Quick demo script

1. Open the file and press **Skip credentials and enter** (or use `?bypass=1&role=barangay`).
2. **Dashboard** — note the active families, residents and claims.
3. **Families** — open FIN 1001, view the RFID card, try editing.
4. **RFID ID** — upload a background and preview the card.
5. **Scanner** — choose *Pamaskong Handog* and FIN 1002, then *Simulate RFID tap*; the duplicate-claim block appears.
6. **Alerts** — the blocked claim is listed; mark it resolved.
7. **Reports** — copy the CSV, then check the audit log.
8. **Sign out**, sign in as `superadmin` / `admin123`, and review **Approvals** and **Barangays**.
9. **Sign out**, sign in as `resident` / `fin1001`, and submit an application or a missing-aid report.

---

*SPAC Capstone Prototype 3 — Social Protection Assistance Card, City of San Pedro, Laguna.*
