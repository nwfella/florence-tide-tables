# Siuslaw Tide Tracker

A single-file tide dashboard for the Siuslaw River, Oregon — **Florence** (NOAA station 9434098) and **Cushman** (9434068) — built on the official [NOAA CO-OPS Data API](https://api.tidesandcurrents.noaa.gov/api/prod/), with a tide-driven high-water watch for **OR 126 at Cushman**.

**Live:** https://nwfella.github.io/florence-tide-tables/

**Rising water** — an animated, illustrated spring-tide cycle rising past the 8.25 ft flooding mark: **[nwfella.github.io/florence-tide-tables/tide-rise.html](https://nwfella.github.io/florence-tide-tables/tide-rise.html)** (single-file canvas graphic — click or drag the water to stir it).

![Florence tide dashboard](docs/preview.png)

## What it does

**Florence Waterfront view**

- **Current water level**, interpolated from six-minute NOAA predictions (not snapped to the nearest sample), with a rising/falling badge and a datum meter on a −2 → +9 ft scale.
- **Next high / next low** — the next events *still ahead of you*, with a live countdown. After the last tide of the day it pulls tomorrow's first events instead of showing a time that already passed.
- **24-hour tide curve** from six-minute predictions, with a dashed `NOW` marker.
- **Full daily extremes table** with passed / upcoming status.
- **Any date**, past or up to a year ahead.

**Hwy 126 · Cushman view** — the same dashboard for the station at Cushman, plus an OR 126 road-water panel:

![Cushman OR 126 view](docs/cushman.png)

- **Verdict pill** — *Tide below the mark* / *Borderline · check camera* / *Water on the road likely*. A peak within 0.25 ft of the mark, or any peak while the river runs between 1.1× and 2.5× normal (a flow band with no observed flood or dry event), is downgraded to **Borderline** — the fit is not trusted that close to the edge.
- **Tide vs. the mark** — the day's predicted peak, the exact window the tide sits at or above the mark, and the mark in play with the reason for it (`Mark 8.52 ft — river 1.41× normal (5,230 cfs), −0.25 for the Coastal Flood Advisory · flow band uncalibrated`).
- **Estuary check** — the one *observed* water-level record nearby: USGS **143076492** at the Hwy 101 bridge in Florence (live since Aug 2026). Local gage datum, **not MLLW**, and published with a lag, so it is shown for trend only (`13.70 ft gage height, rising (+1.46 ft vs ~1 h earlier) · read 10:00 AM`).
- **River behind it** — live USGS discharge and gage height at Mapleton (upstream), compared with that calendar day's **50th-percentile flow** over the gauge's record, so "408 cfs" becomes "near the Oct 27 median of 385 cfs".
- **NWS alerts** — active flood / coastal / high-water alerts for the point, straight from `api.weather.gov`. Only **flood or coastal** alerts trim the mark (0.5 ft for a warning, 0.25 ft for a watch or advisory); wind, high-surf and other non-water alerts are context and never move the threshold.
- **Next 7 days — high tides vs the river forecast** — every upcoming high tide against the NWS/NWRFC forecast river flow at that moment, with that day's mark and call. This is the forward-looking half: it is what flags a king tide three days out.
- **How the mark is set** — a collapsible table of the events the mark is fitted to (with tide, river ratio and reported outcome), so anyone can see why it sits where it does.
- **ODOT camera** — the TripCheck still from **OR 126 at Cushman, MP 3.05, looking east** at the trestle underpass. It's the one pane that shows water on the road directly; the frame carries its own "Updated" stamp, and the page re-fetches it every minute while the tab is visible.
- **Water is over the road now / Checked — road is dry** — two one-tap logs that store the day's tide peak, flow and ratio in this browser (`localStorage`) and report the lowest flooding tide alongside the highest dry tide you've recorded. Nothing leaves the device. With no gauge at Cushman, roadside reports — wet *and* dry — are how the mark gets re-fitted (the fit's negatives matter as much as its positives).
- A dashed **flooding-mark line** on the chart, and a **Flooding mark** selector — `Auto (river-adjusted)` by default, or a manual 7.5 / 8.0 / 8.5 / 9.0 ft override that persists in `localStorage`.

Both views share one date picker and one render pipeline, and a render-token guard drops any late response from a previous station or date, so the two views can never disagree about the same state.

## Choose your default tab

Two ways, because they solve different problems.

**Pin it for yourself.** Tick **“Remember this tab”** in the header while you're on the tab you want. That browser will open there from now on — untick it to go back to Florence. It's a single `localStorage` key (`defaultStation`), no account, no cookie, nothing sent anywhere.

**Send someone the tab.** Add `?station=` to the URL and share it:

```
https://nwfella.github.io/florence-tide-tables/?station=cushman   ← camera + road status first
https://nwfella.github.io/florence-tide-tables/?station=florence  ← waterfront dashboard first
```

Precedence is **URL → remembered tab → Florence**. A shared link always opens what the sender intended, and it deliberately does **not** overwrite the recipient's saved preference — they can pin it themselves if they want to keep it.

Worth knowing before you rely on it:

- The setting is **per browser, per device**. Pinned on your phone ≠ pinned on your desktop, and Safari and Chrome keep separate storage. The `?station=` link is the only thing that travels between people.
- Private/incognito windows and some managed work machines block or wipe `localStorage`. Everything is wrapped in `try/catch`, so the page still works — it just forgets and opens on Florence next time.
- An unrecognised value (`?station=…` typo) is ignored rather than trusted, so you fall back to your saved tab instead of an empty view.
- The tab buttons stay visible whatever you pin, so nobody gets stuck on a tab with no obvious way back.

## Can NOAA tide data alone answer "is Cushman flooded?"

Not reliably — and the app says so. Tide is the biggest factor (the road floods *at high tide* and drains as it falls), but the low spot under the rail trestle on OR 126 also depends on how much fresh water the Siuslaw is pushing down, and on rain. So the verdict is a documented heuristic over three live feeds, not a single tide number:

| | |
| --- | --- |
| Tide | NOAA harmonic predictions, station **9434068** (Cushman, Siuslaw River), MLLW feet |
| River | USGS **14307620** (Siuslaw River near Mapleton) — instantaneous discharge + gage height, plus that date's p50 median from the USGS daily-statistics service |
| Alerts | NWS active alerts for `43.985,-124.045` (Coastal Flood / Flood / High Surf etc.) |

Decision rule (also spelled out in the panel footer):

```
river ratio = discharge / that calendar day's p50 median
mark        = 8.9 - 0.4 * clamp( log10(ratio) / log10(3), 0, 1 )   # 8.9 ft at normal-or-lower, 8.5 ft at >= 3x
effMark     = mark - trim, trim = max over active alerts:
              0.5 ft  flood / coastal WARNING (or Severe/Extreme),
              0.25 ft flood / coastal watch or advisory,
              0       anything else (wind, high surf, outlook) — never trims
margin      = peak - effMark
uncertain   = |margin| <= 0.25   OR   ratio in [1.1, 2.5]   # no observed flood or dry event in that band
overflow    = margin >= 0 and not uncertain
watch       = margin >= -0.4   ("Borderline — check the camera")
clear       = otherwise
```

**Why the two uncertain zones exist.** A 0.1–0.25 ft peak over the mark is inside the six-event fit's error (Nov 24 2026 flooded at 8.99 ft, only 0.09 ft over the low-river mark; Nov 27 stayed dry at 8.65 ft, 0.25 ft under it). And the river-flow axis has a hole: the only observed dry event sits at **1.08× normal** and the lowest big-river closure at **2.5×**, so anything between 1.1× and 2.5× is the sliding mark extrapolating with no data. The app answers both with *Borderline — check the camera* instead of "likely". This is what **Dec 23 2026** demonstrated: a predicted 9.19 ft peak at Cushman with the river at 1.41× normal and a Coastal Flood Advisory was being called *Water on the road likely*, yet the 11:41 AM camera frame (13 minutes after the predicted high) showed wet asphalt and a puddle, not water across the road.

**Why the mark slides, and where the numbers come from.** It is fitted to reported flooding at this spot — not to an official flood stage, and not to a hydraulic model:

| Event | Tide peak | River at Mapleton | vs that day's p50 | Reported |
| --- | --- | --- | --- | --- |
| Dec 24–25 2015 | 8.75–8.78 ft | 7,900–9,100 cfs | 2.5–2.7× | OR 126 closed three days running |
| Jan 12–13 2021 | 8.77–8.87 ft | 13,900–25,000 cfs | 3.7–6.6× | closed |
| Jan 3–4 2022 | 8.84–9.18 ft | 9,850–16,100 cfs | 3.3–5.6× | closed |
| Nov 23 & 27 2026 | 8.62 & 8.65 ft | 484 & 1,670 cfs | 0.28× & 1.08× | **no flooding** |
| **Nov 24–26 2026** | **8.99–9.15 ft** | **450–720 cfs** | **0.31–0.48×** | **water over the road, ~4 areas** |

Every closure before 2026 came with the river at **2.5–6.6× normal**. The November 2026 flooding came with the river at **a third of normal** — the road took water on tide alone. That shift post-dates the levee / tide-gate restoration next door (levee breached 29 May 2026, ~180 acres reconnected, legacy tide gate replaced with a muted tidal regulator, new setback berm to protect OR 126) — and no gauge measures its effect on local drainage.

So the mark sits at **8.9 ft** when the river is normal-or-lower and slides to **8.5 ft** at 3× normal or more. It stops at 8.5 because 8.75 ft (Dec 2015) is the lowest tide that has actually flooded the road in the record — the app never claims flooding below what has been seen. Treat it as a six-event fit and provisional: the wetland is less than a year old and the hydraulics may keep moving, which is why the manual override and the roadside report log exist. (An earlier version of this rule used a fixed 8.0 ft mark plus an "elevated river" test, which under-called both the Nov 2026 flooding and Christmas Eve 2026.)

**Hard limitations**

- Station 9434068 has been **predictions-only since its sensor was removed in 2018** — there is no observed water level at Cushman, so the app cannot confirm water is on the road. The nearest real water-level record is the USGS gage at the Hwy 101 bridge in Florence (**143076492**, live since Aug 2026) — local gage datum, not MLLW, and it publishes with a lag, so the app shows it for trend only. The ODOT camera and the report log (wet and dry) are the only ground truth at the road.
- The USGS gauge is **~15 river miles upstream at Mapleton**, so rain falling below it is not in the flow number.
- Tide gates, culverts, the 2026 restoration and local drainage aren't modelled; the river ratio is a proxy for how hard the Siuslaw is pushing back.
- **ODOT decides closures.** The panel links [TripCheck](https://tripcheck.com/) for the actual road status.

### The camera

ODOT's roadside stills are **not a public API**. The image is served straight from `tripcheck.com/RoadCams/cams/<filename>`, where the filename embeds ODOT's published-image id — this one is `ORE126 at Cushman_pid2651.JPG`, resolved from [the TripCheck camera inventory](https://tripcheck.com/Scripts/map/data/cctvinventory.js) (`cameraId 548`, `route OR126`, `title "OR126 at Cushman"`).

- **Cadence:** measured by polling `Last-Modified` — `20:58:52Z` then `21:04:33Z`, so ODOT republishes roughly every **5½ minutes**. The page re-fetches every 60 s (and on tab focus) with a `?t=` cache-buster, so the still is never more than a minute behind ODOT.
- **No CORS on the inventory file**, so the page can't re-resolve the filename by itself. If ODOT re-publishes the camera the image 404s, the page hides it and links out to TripCheck instead of showing a broken frame. To fix, re-read the inventory and update `CAM.cushman.url`.
- There is a second camera in the inventory, `Siuslaw River Florence (USCG)` (`pid4901`) — it currently serves a **"This image is currently unavailable"** placeholder last updated 17 Oct, so the Florence view deliberately has no camera pane. Check `Last-Modified` before adding it.

### Refresh behaviour

The page keeps itself current, entirely in the visitor's browser — no server, no cron, no build, no API key, no LLM. That also means it costs nothing to run.

| What | When | Requests per refresh |
| --- | --- | --- |
| Tide / river / alerts / verdict | every **10 min** while the tab is visible, plus immediately on tab focus if the last render is >60 s old | **2** NOAA + **1** USGS `nwis/iv` + **1** NWS = 4 |
| Camera still | every **60 s** while visible, plus on tab focus | 1 image (~29 KB) |
| Nothing at all | while the tab is hidden | 0 — a phone in a pocket doesn't poll |

Several things are memoised because they cannot change between polls: NOAA predictions for **tomorrow** (fetched only when today's high or low has already passed), the USGS **p50 median table** (one request covers the whole year), the **7-day tide extremes** (3 h), and the **NWPS river forecast** (6 KB, issued ~twice a day, memoised 1 h). Failures are never cached, and each feed gets one retry — a single 502 from NOAA or NWPS must not blank a section. The header carries a `· updated 3:14 PM` stamp so a stale tab is visibly stale rather than silently wrong.

## Data notes

| | Florence | Cushman |
| --- | --- | --- |
| NOAA station | 9434098 — Florence USCG Pier | 9434068 — Cushman, Siuslaw River |
| Coordinates | 44.0021° N, 124.1230° W | 43.9850° N, 124.0450° W |
| Product | `predictions` (harmonic, **not** observations) | same |
| Datum | MLLW, feet | MLLW, feet |
| Time zone | `lst_ldt` — station local time, DST-aware | same |
| Interval | `hilo` for extremes, default six-minute for the curve | same |

The Cushman panel adds four more keyless, CORS-open feeds:

| | |
| --- | --- |
| Current river | USGS `nwis/iv` — discharge `00060`, gage height `00065`, station 14307620 |
| Seasonal normal | USGS `nwis/stat` daily p50 for the same station (RDB text, all 365 days) |
| River forecast | NWS/NWPS `api.water.noaa.gov/nwps/v1/gauges/MPLO3/stageflow/forecast` — 7 days, 6-hourly, `primary` ft / `secondary` kcfs (×1000 = cfs). `MPLO3` is the same USGS site; its observed series is identical to USGS, so only the forecast is used. The combined `stageflow` endpoint is ~470 KB — the `/forecast` child is 6 KB. NWPS `floodCategories` (action 15 / minor 18 / moderate 22 / major 28 ft at Mapleton) are **riverine** and deliberately not shown: they sit ~2× above the tide that floods the road. |
| Road alerts | NWS `api.weather.gov/alerts/active?point=43.985,-124.045` |

All of them are keyless and CORS-open (`Access-Control-Allow-Origin: *`), so everything runs in the browser with no proxy and no build step.

There is an offline fallback — a small mixed-harmonic approximation tuned to the Siuslaw range — that only appears when the NOAA request fails. It is labelled *Offline Estimate* in the UI and is not NOAA data. The road verdict never runs on the fallback curve silently: the river and alert cards keep their own live / unavailable states.

## Build

No framework, no bundler, one `index.html`:

```bash
git clone https://github.com/nwfella/florence-tide-tables.git
cd florence-tide-tables
python -m http.server 8000    # then open http://localhost:8000/
```

Serve it over **http(s)**, not `file://`. USGS answers a `file://` page — whose `Origin` header is `null` — with **HTTP 403**, so the river card reads "Unavailable" while everything else looks fine. Any real origin (localhost counts) works.

Runtime dependencies are three public CDNs: Tailwind (Play CDN), Chart.js 4, and Lucide icons; fonts come from Google Fonts.

### Gotchas worth recording

1. **The API rejects `date=exact`.** An earlier revision passed `date=exact&begin_date=YYYYMMDD`, which returns **HTTP 400 `Wrong Date: The supported date values are: latest, recent, or today`** — every request failed and the page silently fell back to the synthetic curve while still claiming "NOAA Live". The correct form is `begin_date=YYYYMMDD&range=24` (or an explicit `end_date`).
2. **USGS daily statistics are RDB-only.** `nwis/stat` returns `text/plain` even when asked for JSON, so the p50 lookup parses tab-separated text; `nwis/iv` does have a JSON format.
3. **Six-minute samples give off-hour labels.** Chart ticks are filtered to clean 3-hour marks, and the grid-line colour is scriptable so only those ticks draw a rule — otherwise 240 samples hatch the plot.
4. **A camera still needs a cache-buster and an existence check.** ODOT serves `Last-Modified` but no `Cache-Control`, so `<img src>` will happily re-display a still from an hour ago; append `?t=Date.now()` on each refresh. And the URL is not stable — the published-image id in the filename changes when ODOT re-publishes a camera, so wire an `onerror` fallback instead of trusting a hardcoded path forever.

## Version

Current: **v1.5.0**. Full history in [CHANGELOG.md](CHANGELOG.md) and on the [releases page](https://github.com/nwfella/florence-tide-tables/releases).

## License

MIT — see [LICENSE](LICENSE). Tide predictions are NOAA public-domain data; USGS and NWS data are US-government public domain.
