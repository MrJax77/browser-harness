# sdcounty-arcc-acclaim — San Diego County Official Records (AcclaimWeb)

Site: `https://arcc-acclaim.sdcounty.ca.gov` — San Diego County Assessor/Recorder/County Clerk (ARCC) "Official Records" grantor-grantee index. Platform: **AcclaimWeb by Harris Recording Solutions** (server-rendered ASP.NET MVC + **Telerik** widgets). Public recorded documents.

## The wall: Akamai

Behind an **AkamaiGHost WAF** that 403s datacenter/CI IPs (and plain HTTP). A **managed unlocker on a US residential IP passes it cleanly** — `start_remote_daemon("arcc", proxyCountryCode="us")`. Verified: you land on the real `San Diego County Public Records` page, not an `Access Denied` edge. If you instead see `<title>Access Denied` or `AkamaiGHost`, you were walled — honest-block, don't fake.

**2026-07-01 — bare local residential (no proxy) also passes, via camoufox.** Tested from a Mac mini on a residential ISP connection (no unlocker, no proxy, no Browser Use cloud) using `camoufox.sync_api.Camoufox(headless=True)`. Note: camoufox's PyPI package has an unpinned `playwright` dependency — a fresh install can resolve a too-new playwright whose CDP client trips an `Error: Browser.new_page: Protocol error (Browser.setDefaultViewport)` against the camoufox browser's older CDP schema; pinning `playwright==1.49.1` (era-matched to camoufox 0.4.11) fixed this. With that pin, 3 independent headless runs against `/search/SearchTypeDocType` (disclaimer accept → date range → doctype picker → submit) showed zero bot-wall signatures ("access denied", "akamaighost", "captcha", "are you a human", "reference #") at 6+ checkpoints per run, landed on the real `San Diego County Public Records` title with a live current-dated "Released through" banner, and one run's executed query (an unintentionally-broad All-doctypes x Last7Days search, due to the doctype checkbox commit not fully landing) got back a genuine application-level business-rule response from the live backend ("This search would select 9129 records, but is not allowed to exceed more than 5000 records...") — only obtainable if the request actually reached the real ARCC application through Akamai. So: bare residential without any managed unlocker is viable for this site too, as long as the camoufox/playwright version pin is respected.

## URL patterns (the trap)

- Landing/entry alias: `/AcclaimWeb/` (works).
- **The app is mounted at ROOT, not under `/AcclaimWeb`.** Nav hrefs are root-relative: the DocType search is `/search/SearchTypeDocType` (lowercase `/search/`). **`/AcclaimWeb/search/SearchTypeDocType` 404s** — drop the `/AcclaimWeb` prefix for every search route.
- Resolve the real href from the live DOM rather than guessing: the `By DocType` link's `.href` is `https://arcc-acclaim.sdcounty.ca.gov/search/SearchTypeDocType`.
- Search routes: `/search/SearchTypeName`, `/search/SearchTypeInstrumentNumber`, `/search/SearchTypeBookPage`, `/search/SearchTypeRecordDate`, `/search/SearchTypeDocType`.

## Disclaimer gate

Hitting a search route first redirects to `/search/Disclaimer?st=/search/<route>` (carries the AB 1785 "NO APN SEARCHES ALLOWED ONLINE" notice). Accept it: `document.getElementById('btnButton').click()` — then you land on the search form. The acceptance is session-cookie-scoped, so do it once per session.

## DocType search form (Telerik) — THE WORKING RECIPE (verified 2026-06-18)

The 2012 Telerik form fights normal automation in three specific ways. Each trap + its fix:

1. **The doctype checkboxes are hidden** (collapsed Telerik panel), so Playwright `.click()`/`.check()`
   throws "element is not visible" and kills the script. Don't fight the `.t-select` autocomplete
   (it appends to the default "All" token and never commits). **Fix:** set `checkbox.checked` via
   `evaluate` (works on hidden inputs) then **JS-click the form's own commit button**:
   `document.querySelector("input[onclick='GetDocTypeString();']").click()`. That button's onclick
   is the site's own function that writes the codes into hidden `#DocTypes` — and a JS `.click()`
   fires it regardless of visibility (a Playwright `.click()` times out; the function is NOT on
   `window`, so `evaluate("GetDocTypeString()")` is a ReferenceError — you must click the element).
   You can select **multiple doc types in one search** this way.
2. **`$` (jQuery) is not in `evaluate` scope** (`jQuery.noConflict()`). Set the date with **plain
   DOM**, not `$('#DateRangeList').data('tDropDownList')`.
3. **`#DateRangeList` defaults to `Today` and OVERRIDES the date fields** (the site's
   `dynamicDateChange()` re-fills both to today when value=="Today" — so typed From/To get wiped,
   leaving From at `1/1/1970`). **Fix:** set `#DateRangeList.value` to a real range value
   (`Last7Days`, `Last14Days`, …) AND fill `#RecordDateFrom`/`#RecordDateTo` (`m/d/Y`). Then submit.

```js
// inside page.evaluate, AFTER the disclaimer (#btnButton) is accepted:
try { document.querySelector("button[onclick*='ShowDocTypes']").click(); } catch(e){}   // open picker
document.querySelectorAll("input[name='DocTypeInfoCheckBox']").forEach(
  c => { c.checked = ['536','753','775','659'].includes(c.value); });                    // foreclosure set
try { document.querySelector("input[onclick='GetDocTypeString();']").click(); } catch(e){}  // commit -> #DocTypes
const d = document.querySelector('#DateRangeList'); if (d) d.value = 'Last7Days';
const f = document.querySelector('#RecordDateFrom'), t = document.querySelector('#RecordDateTo');
if (f) f.value = '6/11/2026'; if (t) t.value = '6/18/2026';
// then: document.querySelector('#btnSearch') — the ONE real visible click
```

**Verify before submit:** `#DocTypes` must read e.g. `536,659,753,775` (NOT `all`), and From Record
Date must be your window (NOT `1/1/1970`). If `#DocTypes`=="all" the commit didn't fire; if
From=="1/1/1970" the date didn't take.

**Foreclosure doc-type codes** (the `DocTypeInfoCheckBox` `value`):
- `NOTICE OF DEFAULT (025)` → **536** (NOD)
- `NOTICE OF TRUSTEES SALE (243)` → **753** (NOTS; no apostrophe in the site's label)
- `NOTICE OF TRUSTEES SALE AMENDED (265)` → **775**
- `NOTICE OF FORECLOSURE SALE (149)` → **659**

The full taxonomy (grouped: DEEDS / LIENS / LOANS / UCCS / …) is in the `#DocTypeGroupDropDown`
`<select>` option text as `NAME (code),...|id,id,...` — maps a label to its hidden numeric id offline.

**5,000-result hard cap:** a search that would return >5,000 rows is **denied** (returns 0, not
truncated). Keep the doctype set specific and the window small — a 7-day NOD+NOTS county search ≈
40-50 rows. `page.request.post` to replicate the search does NOT work (returns the empty form);
the grid only renders via the live in-browser `#btnSearch` AJAX submit.

## Results grid (Telerik split grid — the parsing trap)

After submit you get `Retrieving Results, Please Wait....` (AJAX). Poll until that text clears.

The grid is a **split table**: one `<table>` holds the 11 `<th>` header cells, a **separate** `<table>` holds the body `<tr>`s (no `<th>`). Don't expect headers and body in one table. Body column order (positional):

```
0 Cart | 1 Row | 2 #Pages | 3 Grantor | 4 Grantee | 5 Document# | 6 Record Date | 7 Doc Type | 8 Book Type | 9 Map# | 10 Map Bk/Pg
```

So **Document# = td[5]** (`2026-0074992` form), **Record Date = td[6]** (`m/d/Y`), **Doc Type = td[7]**. There is **no Legal/APN column** in the index grid (AB 1785 removed online APN; APN does not print here) — resolve event-only on the public Document Number.

Find the body table: the `<table>` whose first body `<tr>` has `td[5]` matching `/\d{4}-\d{6}/`.

## Pagination

Default page size is **11 rows/page**. Pager: an `<a class="t-link t-nav-next">` and a `<span class="t-arrow-next">` inside it — click `.t-arrow-next` (or its closest `<a>`) to advance. After click, wait for `Retrieving Results` to clear AND confirm the first `td[5]` document number changed before extracting the next page. The "Page X of Y" / "Displaying items 1-11 of N" labels are unreliable as loop bounds (the "of N" can be a transient cap) — cap by page count and stop when the next-arrow no longer advances.

## PII

The grid carries grantor/grantee **names** (td[3], td[4]). For a 0-PII harvest, **only read td[5]/td[6]/td[7]** (Document#, Record Date, Doc Type) — never read the name cells into your row dicts.

## Speed note

Released-through banner ("Released through date: …") shows the data is current to ~yesterday. A 90-day NOD or NOTS window is ~hundreds of recorded instruments (multiple dozen pages); plan the page cap accordingly.
