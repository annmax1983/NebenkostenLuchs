# NebenkostenLuchs — Check utility bill

**Check your German utility bill in minutes — objection letter included.**

[English](README.md) | [中文](languages/README_zh.md) | [Deutsch](languages/README_de.md) | [Español](languages/README_es.md) | [日本語](languages/README_ja.md) | [Français](languages/README_fr.md)

NebenkostenLuchs is a Chrome / Edge extension (Manifest V3) that checks your German utility cost statement (Nebenkostenabrechnung) directly in the browser: 31 rule checks with legal references, cost shares recalculated live, your objection deadline tracked from the day the bill arrives, benchmark and year-over-year comparison, and an editable objection letter as PDF. Flats, bills, letters and reports stay on your device. No account, no upload, no telemetry.

## What it does

- **Three-step check** — bill header, cost items, heating & CO₂. Your share and the result are recalculated live; a PDF import (Pro) can prefill header values and cost lines from a text-based bill.
- **Bill header** — flat, billing period, the day the bill reached you, living area and building area, prepayments credited (or monthly prepayment), back payment or credit, printed total costs, bill date and a note.
- **Cost items** — one row per line on the bill: cost type from the BetrKV catalogue (or matched from the wording), original label, total costs, allocation key (area, consumption, persons, units, other, not stated), your share, and whether the cost was agreed in your lease.
- **Heating & hot water** — separate or combined lines, consumption share stated on the bill, whether heating was billed by consumption, whether the monthly consumption information arrived, whether meters are remotely readable.
- **CO₂** — heating energy, building emissions (kg CO₂/m²/year), total CO₂ costs and the landlord’s CO₂ share stated on the bill.

## The 31 rule checks

Every finding points to a rule and a legal reference, states what it means and what you can do about it.

- **Formal and arithmetic (F01–F09)** — period longer or shorter than 12 months, bill delivered after the 12-month deadline of § 556 Abs. 3 BGB, prepayments that do not match the monthly amount, line totals that do not add up to the printed total, your share off the area quota, result that does not follow from its own figures, missing details, receipt date missing or only approximate.
- **Cost types (K01–K07)** — non-allocable costs such as property management, maintenance, bank fees and lost rent (§ 1 Abs. 2 BetrKV), “other operating costs” that your lease does not cover (§ 2 Nr. 17 BetrKV), unrecognised cost types, cable TV / broadband fee for days after 30 June 2024 (§ 2 Nr. 15 BetrKV), caretaker line containing repair work, the same item listed twice, no heating line found.
- **Allocation (V01–V04)** — metered costs allocated by living area only (§ 556a Abs. 1 BGB), building area changed by more than 10 % since last year, living area on the bill differs from the lease, allocation key changed since last year.
- **Heating (H01–H04)** — consumption share outside the 50–70 % range of § 7 Abs. 1 HeizkostenV, heating not billed by consumption (15 % reduction under § 12 Abs. 1 HeizkostenV), no monthly consumption information (3 % reduction), meters not remotely readable (3 % reduction for periods reaching into 2027).
- **CO₂ (C01–C03)** — CO₂ split for your building under the CO2KostAufG, landlord’s CO₂ share that looks too low, or a split that cannot be checked because the emission value is missing.
- **Benchmark and year-over-year (B01–B04, Pro)** — a cost type or the total above the nationwide DMB Betriebskostenspiegel average, cost changes compared with last year, or no previous-year bill to compare with.

## Findings and amounts

- **Fixed amounts** are charged too much or no longer payable (for example a non-allocable cost, cable TV after 30 June 2024, a wrongly calculated area share or a too-low landlord CO₂ share).
- **Possible reductions (estimate)** are percentage reductions under the HeizkostenV and are labelled as estimates, not promises.
- **Notes** explain the CO₂ split and other background without claiming money back.
- Each finding says **what it means** and **what you can do**. Findings marked as an issue with an amount are ticked for the objection letter by default; every other eligible finding can be ticked individually, and internal hints stay out of the letter.
- **How the figures were calculated** — the area share, prepayments and result formulas are shown beneath the findings.

## Objection deadline

- Counted from the day the bill reached you: 12 months (§ 556 Abs. 3 BGB), with public holidays of the federal state you select taken into account.
- The overview shows a countdown per bill; expired, due-today, provisional (approximate receipt date) and missing receipt date are distinguished.
- **Browser reminders 30, 7 and 1 day before the deadline** (a local daily check; no network). Pro additionally exports the deadline as a calendar file (`.ics`) with a reminder.
- Bills move through **Draft → Checked → Objection saved → Done**; a note can be added when a bill is marked as done.

## Documents

All three documents are generated locally with pdf-lib, use formal German, carry no branding, and can be edited in the preview before export.

- **Objection letter (PDF)** — lists the selected findings with a request to remove, correct or explain each position, your details and the landlord address, and a deadline for correction (14 days by default). For a back payment, a **payment under reservation (unter Vorbehalt)** paragraph is included by default and can be switched off; a receipt inspection (Belegeinsicht) request can be added. Exporting marks the bill as “Objection saved”.
- **Request for receipt inspection (Belegeinsicht, PDF)** — asks for the original invoices and contracts for the selected cost types.
- **Check report (PDF)** — your check result with every finding, its significance and a suggested action.

## Benchmark and year-over-year (Pro)

- Cost per m² and month compared with the nationwide average of the **DMB Betriebskostenspiegel 2024** — a statistical average, not a legal limit.
- Line-by-line comparison with the previous year's bill for the same flat: increases per m² and month, new items and items that disappeared.
- To compare, add last year's statement for the same flat.

## PDF import (Pro)

- Reads **text-based PDF bills** in the extension tab with the bundled pdf.js; scanned images without a text layer are not processed and you enter the figures manually.
- Shows the header values and cost lines it found, each with a confidence level. **Nothing is applied until you confirm**; existing values are flagged before they are replaced.
- The receipt date is deliberately **not** taken from the PDF — you enter the day the letter was in your mailbox.

## Flats, settings and data

- **Flats** — name, address, landlord / property management address, federal state, monthly prepayment; history is grouped by flat.
- **Settings** — interface language (automatic or one of six), deadline reminders on/off, federal state, your name and address for letters, flats, and data management.
- **History** — all bills by flat with status, period and result, plus the year-over-year table.
- **Backup** — export all data as JSON and import it again on another device or after a reinstall; “Delete all data” removes everything except your licence.
- **Six interface languages** — English (default), German, Spanish, French, Japanese and Chinese. Letters and reports remain German.

## Privacy & permissions

| Permission | Purpose |
|---|---|
| `storage` | Save flats, bills, settings, your letter details, reminder state and licence state locally |
| `unlimitedStorage` | Larger local bill records, cost lines and saved text |
| `alarms` | Local daily check of upcoming objection deadlines for browser reminders |
| `notifications` | Local browser notification 30, 7 and 1 day before an objection deadline |
| `https://api.annmax1983.com/*` | Licence activation and validation only |

- No content scripts, no access to the pages you visit, no `tabs`, `scripting` or `downloads` permission.
- No analytics, no telemetry, no account. Free features make no network request at all.
- No remote code: all scripts, `pdf-lib` and `pdf.js` are bundled in the package (CSP `script-src 'self'`).

## Free vs Pro

- **Free** — 1 flat and 1 bill, with every rule check, legal reference, amount, deadline, browser reminder and JSON backup export and import.
- **Pro** — unlimited flats and bills, PDF import for text-based bills, benchmark and year-over-year comparison, objection letter, receipt inspection request and check report as PDF, and calendar export (`.ics`). One-time licence, no subscription.

The licence is checked at most every two hours. Without a licence key no network request is made; if the licence server cannot be reached, an unexpired cached licence keeps working.

## Build and test

```bash
npm install
npm test                  # node --test tests/*.test.mjs
npm run locales           # verify the six locales (keys, placeholders, lengths)
npm run pages             # rebuild index.html and privacy-policy.html from tools/templates/
npm run build             # minify, verify and write the publish zip
node tools/shoot.js       # store screenshots and promo.png from the real workspace page
```

`npm run build` refuses to produce a package if versions differ, if a file referenced by the manifest or a packaged page is missing, if a locale lacks a key or if a `data-i18n` key used in HTML/JS has no message.

## Known limits

- The documents (objection letter, Belegeinsicht request, check report) are German regardless of the interface language.
- PDF import handles text-based PDFs only; there is no OCR for scans.
- Percentage reductions (15 % and 3 %) are estimates, and the benchmark is a statistical average, not a legal limit.
- Desktop Chrome and Microsoft Edge (Manifest V3, Chrome 116+). Not affiliated with Google or Microsoft.
- NebenkostenLuchs helps you check a utility bill and prepare a letter; it is not legal advice and does not replace a review by a tenants’ association (Mieterverein) or a lawyer. Check your lease and seek advice before withholding payments.

More tools and support: https://annmax1983.com/extensions/nebenkostenluchs
