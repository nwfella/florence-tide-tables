# Changelog

All notable changes to the Siuslaw Tide Tracker. Live site: https://nwfella.github.io/florence-tide-tables/

## v1.4.0 — 20 Dec 2026

**A new tab icon, and a rising-water graphic to go with it.**

- **New favicon + brand mark: a lighthouse casting beams over a rising tide.** Replaces the two squiggly cyan lines with a dark-tile badge (white/red striped lighthouse, amber beams, two-tone teal swell) that stays legible at 16 px on both light and dark tab bars. Shipped as an inline data-URI SVG (no `/favicon.ico` 404), an `apple-touch-icon` at 180 px, and the same mark in the header logo box. Source in `docs/icon.svg`.
- **New companion page — [Rising water](https://nwfella.github.io/florence-tide-tables/tide-rise.html)** (`tide-rise.html`, single file, zero deps): an illustrated night scene of the Siuslaw tide rising against the **8.25 ft flooding mark** on a white tide staff. Three parallax swell layers, caustic ribbons and light shafts, moon reflection, a headland with a lighthouse sweeping its beams, a bobbing buoy. Live HUD readout, RISING/FALLING/**OVER THE MARK** pill, a mini spring-tide curve, and a "flooding mark" tag pinned to the dashed line. Drag or click the water to send ripples; Pause/Play and Make a wave buttons; starts paused under `prefers-reduced-motion`. Explicitly labelled *illustration only, not live data*, linked from the dashboard header and footer, and the page returns to the tracker via the brand mark, a **← Tide table** button in its controls row, and the fine-print line. Verified with a `?probe=1` self-check (24 frames, zero errors, pixel motion) plus `?level=…&freeze=1` screenshots at low / over-mark states.
- Docs: preview image at `docs/tide-rise.png`; README links the graphic.

## v1.3.0 — 20 Dec 2026

**A calibrated, river-adjusted mark, a 7-day forecast outlook, and a roadside report log.**

- **The flooding mark now slides with the river.** Replaced the fixed 8.0 ft step plus an "elevated river" test — which under-called the November 2026 flooding (water over the road at 8.99–9.15 ft with the river at a third of normal) and would have called Christmas Eve borderline — with `mark = 8.9 − 0.4·clamp(log10(ratio)/log10(3), 0, 1)`: **8.9 ft** at normal-or-lower flow, easing to **8.5 ft** at ≥3× normal. Fitted to five reported events (Dec 2015, Jan 2021, Jan 2022, Nov 2026) and backtested — every known flood reads *overflow*, and the two known-dry days (Nov 23 & 27 2026, 8.62 / 8.65 ft) read *Borderline*, never *clear*. The wet end stops at 8.5 because 8.75 ft is the lowest tide on record that flooded the road.
- **7-day outlook** — every upcoming high tide (NOAA, one 168 h `hilo` request) against the **NWS/NWRFC river forecast** at that moment (`api.water.noaa.gov/nwps/v1/gauges/MPLO3/stageflow/forecast`, 6 KB, 6-hourly, memoised 1 h), with that day's mark and call. NWPS flood *categories* are deliberately not shown — they're riverine thresholds 15–28 ft at Mapleton, unrelated to the road.
- **"How the mark is set"** — a collapsible table of the calibration events (tide peak, river, ratio, reported outcome) and the note that the 2026 flooding post-dates the levee restoration next door and no gauge measures its effect.
- **"Water is over the road now"** — one-tap log of the current tide peak + flow + ratio into `localStorage` (`cushmanReports`), showing the lowest flooding tide recorded. Nothing leaves the device; this is how the mark gets re-fitted with no gauge at Cushman.
- **Flooding mark selector** gains `Auto (river-adjusted)` as the default; the manual 7.5–9.0 ft override still works and persists. The computed mark, the river ratio and any advisory trim are shown in the card and the headline (`Mark 8.25 ft — river 3.01× normal, −0.25 for the advisory`).
- **Effective mark computed once** — NWS advisories trim it 0.25 ft (0.5 ft for warnings), and the trimmed value is used for the windows and every sentence, so the headline can no longer say "7.99 ft is at or above the 8.00 ft mark".
- **Resilience** — `Promise.allSettled` plus one retry per feed for the outlook and the NWPS fetch (both 502/429 intermittently); each feed has its own failure text instead of a generic "no highs in 7 days".
- Docs: README calibration table, feed notes and refresh table; regenerated `docs/cushman.png`.

## v1.2.0 — 19 Nov 2026

**Default-tab setting, self-refresh, and the roadside camera.**

- **Choose the tab that opens first.** New “Remember this tab” checkbox in the header stores the visitor's choice in `localStorage` (`defaultStation`). Precedence is **URL → remembered → Florence**, and the choice is read before the first render, so a pinned tab never flashes the other one (or pays for its fetch). Added `?station=florence` / `?station=cushman` for shareable links; a link sets the view for that visit without overwriting the recipient's saved default. Unrecognised values are ignored.
- **ODOT camera** in the Cushman panel — the TripCheck still from **OR 126 at Cushman, MP 3.05, looking east** at the trestle underpass, re-fetched every 60 s while visible with a cache-buster, and a graceful fallback to a TripCheck link if ODOT re-publishes the file.
- **Self-refresh** — tide/river/alerts every 10 minutes while the tab is visible, plus on tab focus when the last render is over 60 s old. Nothing polls while the tab is hidden. A `· updated 3:14 PM` stamp in the header makes a stale tab obvious. No server, no cron, no API key, no LLM.
- **Cheaper polls** — tomorrow's NOAA predictions and the USGS p50 median are memoised for the session, so a refresh cycle is 4 requests (~13.5 KB) instead of 6. Failures are never cached.
- **Fixed:** “Next High” went blank once today's high had passed; the card now fills the missing side from tomorrow and labels it (`3:24 AM · tomorrow`) instead of showing `—` until midnight.
- Version marker in the footer linking to releases.

## v1.1.0 — 27 Oct 2026

**Cushman and the OR 126 road watch.**

- Second station: **Cushman, Siuslaw River (NOAA 9434068)**, with a header switcher and one shared date picker for both views.
- **OR 126 high-water panel** for Cushman: verdict (clear / borderline / overflow), the day's predicted peak, the window the tide sits at or above a flooding mark (adjustable 7.5–9.0 ft, persisted), live USGS discharge and gage height at Mapleton compared with that calendar day's median, and active NWS flood/coastal alerts.
- Dashed flooding-mark line on the chart, and a documented heuristic rule binding tide + river + alerts, with sources for the ~8 ft anchor and explicit limits (predictions only — the station's sensor was removed in 2018; ODOT decides closures).
- **Fixed:** the page silently used a synthetic curve while claiming “NOAA Live” — `date=exact` is not a valid NOAA parameter and every request was returning HTTP 400. Now `begin_date=YYYYMMDD&range=24`.
- **Fixed:** local-date handling (was using UTC `toISOString()`, which rolled over to “tomorrow” every afternoon in Pacific), next-event filtering, and a `--` countdown that never updated.

## v1.0.0 — 27 Oct 2026

- Initial single-file NOAA tide dashboard for **Florence, Oregon** (station 9434098): current level interpolated from six-minute predictions, next high/low with countdown, 24-hour tide curve with a `NOW` marker, daily extremes table, arbitrary date selection, datum meter, and an honestly-labelled offline fallback.
- Deployed to GitHub Pages at https://nwfella.github.io/florence-tide-tables/
