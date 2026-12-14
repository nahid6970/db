# Problems & Fixes Log

## [2026-06-18 12:10] - Sidebar layout broken after adding custom-series-tags div
**Problem:** Search box and tournament list appeared outside the sidebar panel.
**Root Cause:** A stray `</div>` was inserted after `<div id="custom-series-tags">`, which closed the `<aside>` element prematurely.
**Solution:** Removed the extra `</div>` so all sidebar children remain inside `<aside>`.
**Files Modified:** `templates/index.html`

## [2026-06-18 12:05] - All buttons dead / timers not showing
**Problem:** Entire JS stopped working — no clock, no filters, no buttons.
**Root Cause:** `let customSeriesFilters = []` was declared at line ~91, but `applyFilters()` was called at line ~56. Since `applyFilters` (a hoisted `function`) internally references `customSeriesFilters` (a `let`), accessing it before the declaration is reached throws a TDZ `ReferenceError`, crashing the entire `DOMContentLoaded` handler.
**Solution:** Moved `let customSeriesFilters = []` to the top of the handler alongside `searchQuery` and `checkedTournaments`.
**Files Modified:** `static/js/main.js`

## [2026-06-18 00:03] - Sidebar scrolls with matches
**Problem:** Scrolling the matches panel also scrolled the sidebar.
**Root Cause:** `.main-layout` had no height constraint; `.app-container` used `min-height` instead of `height`.
**Solution:** Set `.app-container` to `height: 100vh`, `.main-layout` to `overflow: hidden; min-height: 0`, sidebar to `height: 100%; overflow-y: auto`.
**Files Modified:** `static/css/style.css`

## [2026-06-18 00:01] - Select All / Clear buttons misaligned
**Problem:** Buttons appeared outside the tournament card boundary.
**Root Cause:** `.tourney-group-header` had no horizontal padding while `.tourney-item` had `padding: 10px`.
**Solution:** Added `padding: 0 10px` to `.tourney-group-header`.
**Files Modified:** `static/css/style.css`

## [2026-06-17 23:54] - Status filter resets to "All" on refresh
**Problem:** Selected filter (Live/Upcoming/Completed) lost on page refresh.
**Root Cause:** `activeStatus` was hardcoded to `"all"` on init with no persistence.
**Solution:** Save to `sessionStorage` on change, restore on load, re-activate matching button.
**Files Modified:** `static/js/main.js`

## [2026-12-12] - Refresh button synced all tournaments instead of only checked ones
**Problem:** `#refresh-data-btn` called `GET /api/matches`, which scraped all of VLR.gg globally regardless of which tournaments were checked in the sidebar. It also re-rendered the entire grid causing a visible flash/sync effect.
**Root Cause:** Handler used the global sync endpoint and called `reloadMatchesFromView()` at the end, which triggers `renderMatchesGrid` (full DOM wipe + rebuild).
**Solution:** Replaced handler to: read `getCheckedTournamentNames()`, filter `INITIAL_MATCHES` to checked tournaments, call `GET /api/match/<id>?refresh=true` per match, patch cards in-place. Removed `reloadMatchesFromView()` — only `applyFilters()` + `updateMissingStatsLoaderButton()` called after the loop.
**Files Modified:** `static/js/main.js`

## [2026-12-12] - Refresh button fetched fully-loaded matches unnecessarily
**Problem:** Every match in a checked tournament was re-fetched even if it already had complete stats, scores, and player photos.
**Root Cause:** No skip logic — all matches were included in the fetch queue.
**Solution:** Added filter: skip Completed matches where `matchHasCompleteDetails()` is true; skip Upcoming matches whose timestamp is in the future. Only fetch Live, Completed-without-details, and Upcoming-past/unknown-timestamp matches.
**Files Modified:** `static/js/main.js`

## [2026-12-12] - Browser `alert()` used for refresh feedback
**Problem:** Feedback messages (already up to date, no tournaments selected, error) used native `alert()` which shows an ugly browser dialog.
**Solution:** Added `showToast(message, type, duration)` helper with slide-in/out animation, bottom-right positioning, dark/light theme support. Replaced all three `alert()` calls in the refresh handler with typed toasts.
**Files Modified:** `static/js/main.js`, `static/css/style.css`
