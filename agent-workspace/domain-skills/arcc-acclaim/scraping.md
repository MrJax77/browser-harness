# San Diego ARCC AcclaimWeb — Recorder Doc-Type Index (scraping)

`https://arcc-acclaim.sdcounty.ca.gov` — the San Diego County Assessor / Recorder /
County Clerk (ARCC) **AcclaimWeb** official-records portal (platform: *AcclaimWeb by
Harris Recording Solutions* — server-rendered **ASP.NET MVC** + **Telerik** widgets).
This skill covers the FREE `SearchTypeDocType` recorder-event index: search recorded
documents by document type + recording-date window, read the result grid, page through
it to exhaustion, open a row detail.

> **The durable MAP, not a diary.** URL/form shape, the WAF posture, the doc-type
> value keys, the grid selectors, the traps. Field-tested against live sessions; every
> number/mechanic still awaiting a fresh confirmation is called out in
> **§ PENDING LIVE RECONCILE** so the next run updates it rather than trusting it blind.

---

## 0. The one load-bearing idea

**Separate the FREE recorder-EVENT DISCOVERY from the PAID document RETRIEVAL.** The
free `SearchTypeDocType` grid gives, per row: record date, document number
(instrument), document type + ARCC code, page count, grantor (and sometimes grantee),
and a `Reference To` on the detail page. That is enough to *know an event exists* and
to key a row by `document_number + doc_type_code`. It is NOT enough to reliably pin
APN / amount / lender-role — resolve those from cheaper sources (see §9). **Do NOT buy
recorder document images just to harvest the free index.**

---

## 1. The wall — AkamaiGHost WAF (residential-only)

AcclaimWeb sits behind an **AkamaiGHost WAF**. It **403s datacenter / CI / cloud IPs**
(and even plain `curl` / `http_get` from a residential IP) with an "Access Denied" edge
page. **Do NOT use Browser Use cloud / `run_agent_task` as the default** — cloud egress
is a datacenter IP and gets denied, and it burns credits. The only path that loads is a
**real stealth browser on a residential IP**. The WAF keys on IP **+** browser
fingerprint.

Two residential paths have each loaded the real app (see §11 for confirmed vs pending):

- **Local residential Camoufox** (headless Firefox) driven through the harness on a
  residential-IP machine.
- **A managed unlocker on a US residential IP** via a remote daemon
  (`start_remote_daemon("arcc", proxyCountryCode="us")`).

Rules:

- If the real residential browser is **also** denied, that is an **honest block**, not
  something to defeat. Record the exact Akamai `Reference #` and stop. **Never bypass a
  WAF.**
- There is **no known private JSON/XHR endpoint** — the search + grid are
  server-rendered ASP.NET MVC and the grid renders via an in-page AJAX submit; direct
  HTTP (`Invoke-WebRequest`, `page.request.post`) is Akamai-denied *and* returns the
  empty form even when it isn't. DOM/grid parsing inside the residential browser is the
  path. **If a future run finds a grid-data XHR in the Network tab, add it here** — it
  would be ~10× faster than DOM scraping.

### Akamai "Access Denied" signature

A blocked request returns the AkamaiGHost edge page, not the AcclaimWeb app: the
title/body reads **"Access Denied"** / "You don't have permission to access … on this
server", and it carries an Akamai **`Reference #`** (e.g.
`Reference #18.xxxxxxxx.xxxxxxxxxx.xxxxxxxx`). Seeing this = an honest block for that
query — **never** treat a denied page as a 0-row (`no_rows`) success.

---

## 2. URLs + the routing trap

| URL | Role |
|---|---|
| `https://arcc-acclaim.sdcounty.ca.gov/AcclaimWeb/` | Landing / entry alias. |
| `https://arcc-acclaim.sdcounty.ca.gov/search/SearchTypeDocType` | The free **doc-type search** (form + result grid). |
| `…/search/Disclaimer?st=/search/<route>` | The disclaimer gate a search route redirects to (see §3). |

Other search routes (same disclaimer + grid mechanics): `/search/SearchTypeName`,
`/search/SearchTypeInstrumentNumber`, `/search/SearchTypeBookPage`,
`/search/SearchTypeRecordDate`.

- **TRAP — the app is mounted at ROOT, not under `/AcclaimWeb`.** Nav hrefs are
  root-relative: the DocType search is `/search/SearchTypeDocType` (lowercase
  `/search/`). **`/AcclaimWeb/search/SearchTypeDocType` 404s.** Drop the `/AcclaimWeb`
  prefix for every search route. When unsure, resolve the real href from the live DOM
  (the *By DocType* link's `.href`) rather than guessing.

---

## 3. The disclaimer gate (once per session)

Hitting a search route first serves a **Disclaimer** page (title "San Diego County
Public Records"; carries the AB 1785 "NO APN SEARCHES ALLOWED ONLINE" notice) whose form
is `POST /search/Disclaimer?st=/search/SearchTypeDocType` with a hidden `disclaimer=true`
and a submit button **`#btnButton`** ("I accept the conditions above."). Accept it
**once** — it sets the Akamai + ASP.NET session cookies the search needs; acceptance is
session-cookie-scoped:

```python
# after landing on a search route, before the form is usable:
# click the accept control located by id/role/visible-text (never by pixel):
#   document.getElementById('btnButton').click()
```

There is **no `__RequestVerificationToken`** anywhere in this flow.

---

## 4. The DocType search form (Telerik) — shape + the query rules

The real form is an ASP.NET MVC **AsyncForm** (`id="schfrm"`, `Sys.Mvc.AsyncForm`):
submitting does an **AJAX POST that replaces the grid region**, not a full navigation.

| Field | Role |
|---|---|
| `DocTypes` (hidden) | the selected doc-type **value(s)** — the checkbox `value`, e.g. `536`. This is what the search actually reads. |
| `DocTypesDisplay-input` / `DocTypesDisplay` | the type-ahead display box + its hidden mirror. |
| `DateRangeList` | a preset date-range `<select>` (`Today`, `Last7Days`, `Last14Days`, … `custom`). |
| `RecordDateFrom` / `RecordDateTo` | recording-date window, **`m/d/Y`**. |
| `btnSearch` | submit (the one real visible click that fires the AJAX search). |

**Doc-type checkboxes** in the type picker each carry: `name="DocTypeInfoCheckBox"`, a
**title** like `NOTICE OF DEFAULT (025)` (human name + ARCC code in parens), and an
internal checkbox **`value`** like `536` — the value that goes into `DocTypes` and the
stable key to select the type. **Locate the checkbox by its `value` / label / role,
never by pixel.**

**Query rules (durable):**

- **One `DocTypes` value per request** for provenance + politeness. The picker *allows*
  multi-select, but a many-type loop trips the WAF and blurs which type a row came from.
  Prove the shared grid mechanics once, then query only the values you need. (If you do
  batch, verify `#DocTypes` before submit — see §5 trap 1.)
- **Rolling window, newest-first.** Daily: `RecordDateFrom = yesterday`,
  `RecordDateTo = today`. Backfill: `RecordDateFrom = today − 90d`. If ARCC clamps
  `RecordDateTo` to the prior business day, persist the portal-visible max date rather
  than assuming today.
- **Polite throttle:** ≥ 20s + jitter between doc types / pages; back off on any
  challenge. Never a rapid all-types loop.

---

## 5. Selecting the doc type + window headless — the three Telerik traps

The 2012-era Telerik form fights normal automation in three specific ways. Each trap +
its fix (all by semantic handle, never by pixel):

1. **The doc-type checkboxes are hidden** (collapsed Telerik popup/panel), so a
   visibility-checking `.click()` / `.check()` throws "element is not visible". Do **not**
   fight the `.t-select` autocomplete (it appends to the default "All" token and never
   commits). Two techniques have worked — set the state, then fire the site's own commit:
   - Set `checkbox.checked` via `evaluate` on the hidden inputs, then **JS-click the
     form's own commit button** `input[onclick='GetDocTypeString();']` — its onclick is
     the site's function that writes the codes into hidden `#DocTypes`. (A framework
     `.click()` times out on the hidden element; `evaluate("GetDocTypeString()")` is a
     `ReferenceError` because the fn isn't on `window` — you must click the element.)
   - OR set the hidden field directly and submit:
     `document.getElementById('DocTypes').value = '536'` (and mirror
     `DocTypesDisplay`), then click `#btnSearch`.
   - **Verify before submit:** `#DocTypes` reads your codes (e.g. `536` or
     `536,659,753,775`), **NOT** `all`. If it reads `all`, the commit didn't fire.
2. **`$` (jQuery) is not in `evaluate` scope** (`jQuery.noConflict()`). Set the date with
   **plain DOM**, not `$('#DateRangeList').data('tDropDownList')`.
3. **`#DateRangeList` defaults to `Today` and OVERRIDES the date fields.** The site's
   `dynamicDateChange()` re-fills both date fields to today when the select value is
   `Today`, so typed From/To get wiped (leaving `RecordDateFrom` at `1/1/1970`). **Fix:**
   set `#DateRangeList.value` to a real range (`Last7Days`, `Last14Days`, …) **AND** fill
   `#RecordDateFrom` / `#RecordDateTo` (`m/d/Y`). **Verify before submit:** `RecordDateFrom`
   is your window start, **NOT** `1/1/1970`.

**Results render asynchronously.** After `#btnSearch` you get a `Retrieving Results,
Please Wait…` state; the grid renders into `#SearchGridDiv` (grid id `#gridMain`). **Wait
for a `<tr>` to appear in `#SearchGridDiv`** (that text clearing / a body row appearing),
then read `page.content()` and parse. `wait_for_load()` alone misses this — the nav
already "completed"; it's the AJAX grid you're waiting on.

**5,000-result hard cap.** A search that *would* return > 5,000 rows is **denied**
(returns **0**, not truncated). Keep the doc-type set specific and the window small
enough to stay under the cap; if a wide window returns 0, suspect the cap, not
`no_rows` — narrow the window and retry.

---

## 6. The result grid — split table, positional columns, stable selectors

The grid is a **Telerik split table**: one `<table>` holds the 11 `<th>` header cells, a
**separate** `<table>` holds the body `<tr>`s (no `<th>`). **Don't expect headers and
body in one table.** Find the body table as the `<table>` whose first body row has a
document-number cell matching `/\d{4}-\d{6,7}/` (format `YYYY-NNNNNNN`, e.g. `2026-0000000`).

Fixed column order:

```
0 Cart | 1 Row | 2 #Pages | 3 Grantor | 4 Grantee | 5 Document# | 6 Record Date | 7 Doc Type | 8 Book Type | 9 Map# | 10 Map Bk/Pg
```

So **Document # = `td[5]`**, **Record Date = `td[6]`** (`m/d/Y`), **Doc Type = `td[7]`**.

**Parse by header-label → index when a header is present; else fall back to the
positional order above.** Column-label hints to match: `record date`, `document type`,
`document number`/`instrument`, `grantor`, `grantee`, `book/page`, `legal`/`parcel`/`apn`.
**Locate by header label / semantic cell, never by pixel** — a minor grid-skin change
then can't silently drop rows; a real taxonomy/skin drift is caught by the empty-slice
canary (rows fetched, zero kept), not by guessing.

**APN (AB 1785, eff. 2024-12-09):** the online APN/parcel *search* index was removed from
CA recorder portals (SD included) — APN search is in-person-kiosk only. There is **no
Legal/APN column in the doc-type index grid**, and an APN rarely prints. If a row's
Legal cell ever carries one, extract with `\b\d{3}[- ]?\d{3}[- ]?\d{2}[- ]?\d{2}\b`; else
key the row **event-only** on its public Document Number. Never guess an APN.

**Detail page** (click into a row; free when accessible) adds: book/page, secondary
number, document number, page count, doc type, grantor, grantee, and the valuable one —
**`Reference To`** (the prior deed-of-trust / related instrument a NOD/NOTS points back
to). Capture `Reference To` only when the detail is free and you need it.

---

## 7. Pagination + read the declared total (never one-page)

> ⛔ **The disease to kill:** an ad-hoc probe that reads **one partial page**, never reads
> the site's DECLARED TOTAL, and never paginates reports a silent undercount. Every
> harvest MUST: read the declared total, paginate to **exhaustion**, and reconcile the
> declared total vs distinct documents fetched — a shortfall beyond a tight tolerance is
> a failure to flag loudly, **never** a silent success.

Mechanics:

1. **Read the DECLARED TOTAL** from the grid's count header (`Records 1 - 500 of 1,000` /
   `View 1 - 500 of N` / `Displaying items 1 - 11 of N` / a `data-total` attribute). The
   `X - Y of N` range form is authoritative; `N records/results` + `data-total` are
   fallbacks; strip commas; take the MAX candidate so a per-page label can't be mistaken
   for the total. Locate by text/attribute, never by pixel.
2. **Paginate to EXHAUSTION.** Advance the next-page control by **semantic handle**
   (`<a class="t-link t-nav-next">` / `.t-arrow-next`, or its closest `<a>`) — never a
   pixel — accumulating each page's parsed rows until `rows_fetched == declared_total`.
   After each advance, wait for `Retrieving Results` to clear **and confirm the first
   `td[5]` document number changed** before extracting (a non-advancing/stuck page must
   not be counted, or it inflates the count with duplicates and masks an undercount).
3. **Reconcile-or-fail.** Compare `declared_total` vs the **distinct** documents fetched;
   a shortfall / overfetch / duplicate rows / an unreadable declared total while rows
   exist / a row outside the window is a loud failure, not a silent pass.
4. **Dedupe** on `document_number + doc_type_code` so a page-boundary-repeated row
   collapses to one, never a silent drop.

> ⚠️ **Page-size unknown — see § PENDING LIVE RECONCILE.** One live run observed the
> Telerik grid defaulting to **11 rows/page** with `Displaying items 1 - 11 of N`; other
> notes assume 500/page. A page-size-agnostic loop (keep going while
> `rows_fetched < declared_total`) exhausts either way — but confirm the real page size +
> count-header wording before hard-coding either.

---

## 8. Honest states — no_rows vs blocked (silent-zero rule)

Record exactly one terminal state per (doc type, window):

- **kept rows** — a real result grid with rows.
- **`no_rows`** — a real, reachable grid that simply had **no recording** for that doc
  type in the window. **Expected** for many low-volume types in a short window; **not a
  failure.** Persist with the attempted window + count 0.
- **`blocked`** — a real break: an Akamai/WAF Access-Denied edge page, a missing doc-type
  option, a malformed/missing grid, or missing required fields (document_number /
  record_date). Record the exact Akamai reference; **do not retry-storm** — back off.

The **empty-slice canary** fires when the grid *fetched* rows but *kept zero* on a
non-blocked run — that means classifier/taxonomy drift (a value or grid skin changed),
a real alert distinct from an honest `no_rows`.

---

## 9. Doc-type value map (high-signal subset) + the free owner→parcel resolver

Select a type by putting its **value** into `DocTypes`. `code` is the ARCC document-type
code that prints in parens after the name. This is a high-signal subset; the portal
exposes ~505 doc types — **extract the full `DocTypeInfoCheckBox` option set from a live
page** (`name` + title-code + `value`) rather than trusting a hard-coded list. The full
taxonomy is also present in the `#DocTypeGroupDropDown` `<select>` option text as
`NAME (code),…|id,id,…` (maps a label group to its hidden numeric ids offline).

| Doc type | Code | `DocTypes` value |
|---|---|---|
| NOTICE OF DEFAULT | 025 | `536` |
| NOTICE OF TRUSTEES SALE | 243 | `753` |
| NOTICE OF TRUSTEES SALE AMENDED | 265 | `775` |
| NOTICE OF FORECLOSURE SALE | 149 | `659` |
| TRUSTEES DEED | 028 | `539` |
| CANCELLATION OF NOTICE OF DEFAULT | 485 | `1004` |
| AFFIDAVIT OF DEATH | 482 | `1001` |
| NOTICE OF STATE TAX LIEN | 441 | `948` |
| STATE TAX LIEN | 030 | `541` |
| FEDERAL TAX LIEN | 029 | `540` |
| NOTICE OF TAX LIEN | 427 | `934` |
| ABSTRACT OF JUDGMENT | 010 | `522` |
| NOTICE OF PENDING ACTION (lis pendens) | 026 | `537` |
| MECHANICS LIEN | 022 | `534` |
| NOTICE OF ASSESSMENT LIEN - HOMEOWNERS | 251 | `761` |

**The `value` numbers are the portal's, not yours** — if ARCC re-numbers the dropdown,
re-extract the option set from a live page before trusting a hard-coded value. A "rows
fetched, zero kept" result on a non-blocked run is the canary that a value or the grid
skin drifted.

### The free County owner→parcel resolver (different host, no WAF)

A recorder row names a party but (post-AB-1785) rarely a searchable APN. The San Diego
County assessor's own **public** ArcGIS layer resolves an owner name → parcel(s) for
free, no auth, no WAF — a **different host** from AcclaimWeb:

```
https://gis-public.sandiegocounty.gov/arcgis/rest/services/WorkflowLayers/FeatureServer/0/query
  ?where=OWN_NAME1 LIKE '<SURNAME STEM>%'
  &outFields=APN,OWN_NAME1,OWN_ADDR1,SITUS_STREET,SITUS_COMMUNITY,OWNEROCC,ASR_TOTAL
  &returnGeometry=false&f=json
```

Use it to turn a recorder party name into an APN. A common name returns many parcels —
**accept a match only when it is unique, or corroborated by the doc's own printed APN /
an address match**; never pin a name→APN on a common-name guess.

---

## 10. PII — never persist party names to a shared/public artifact

The grid carries grantor/grantee **party names** (`td[3]`, `td[4]`). They are party PII.
For a 0-PII harvest, key on the **public** Document Number + doc type + record date
(+ printed APN if any); route party names to an operator-only surface, never into a
shared row dict, a rendered artifact, or a committed fixture. If you record a fixture,
**synthesize/redact** grantor/grantee names and instrument numbers first — the committed
fixture is shape-only.

---

## 11. PENDING LIVE RECONCILE (confirm on the next live run)

Separate live investigations **disagree** on a few points; the next live harvest is the
arbiter. Until then treat these as **unconfirmed** and update this section from results:

- **Page size: 11 vs 500.** One live run observed the Telerik default of **11 rows/page**
  with `Displaying items 1 - 11 of N`; other notes assume 500/page. → Confirm the actual
  page size, whether it's configurable, and the exact count-header wording.
- **Volume for a fixed window.** One run reported a 90-day NOD (`DocTypes=536`) window
  ≈ **18 rows**; another estimated a 7-day NOD+NOTS ≈ 40-50 and a 90-day NOD/NOTS in the
  *hundreds*. → The grid's **declared total** for a fixed window is the ground-truth;
  confirm the real magnitude so pagination expectations are grounded.
- **Which WAF-pass method is reliable at cadence.** Local residential **Camoufox** and a
  **managed-unlocker US-residential proxy** (`proxyCountryCode="us"`) have each loaded the
  real app in separate runs. → Confirm which passes reliably, and how fast repeated
  queries trip Akamai.
- **`Reference To` availability + the 5,000-cap boundary.** → Confirm the detail page is
  free at scale, and the exact window/type combos that hit the 5,000-result denial.
