# FTA Event Radar · 活动雷达

Public tracker of external events FTA is watching. Live at:

- Page: https://fta7ai.com/events/
- Data: https://fta7ai.com/events/events.json

This is **not** a list of events FTA hosts. It is a personal radar: conferences, fairs, meetups and deadlines under consideration. The page is public and has no password. It is **not** linked from the site's top menu.

## Source of truth

`events.json` is the single source of truth. The HTML page fetches it (with a cache-busting query) and also embeds a copy inline, so the page still works if the fetch fails and so other agents can read the events from raw HTML.

Other AI agents (Claude, ChatGPT, Grok, etc.) should:

1. `GET https://fta7ai.com/events/events.json` (preferred), or read `events/events.json` in this repo.
2. Treat `updated` (ISO 8601, Asia/Shanghai / UTC+8) as the stamp of the last edit.
3. Not invent dates, fees, venues, or status. If a fact is not verified, leave it blank or write `未核实` / note the uncertainty.
4. After editing, keep `events/index.html` in sync: its embedded JSON (`#events-data`) and the plain-text `#events-plain` block must match `events.json`. The easiest way is to regenerate those two blocks from `events.json` when you change the file, then commit both.

## Theme and status colors

The page keeps a **light** (white) background. Status is color-coded the same way in the three-month overview, calendar chips, detail cards, badges, filter counts, and the legend at the top:

- **Near-black** (`#222222`): 观察 Watching — found, not yet decided. Neutral, not orange.
- **Yellow** (badge `#F2C230` with dark text, amber left bar `#C99700`, light yellow tint): 考虑 Considering. JG asked on 2026-12-08 for 考虑 to be yellow; split from 观察.
- **Deep green** (`#1E7B3A`): 已报名 Registered and 决定去 Going.
- **Muted dark red** (`#B03A2E`): 不去 Not going. Not a bright red.

Items also have a left color bar and a lightly tinted border. Upcoming deadlines within 14 days are marked with a ⏰ label and a blue outline, not red, so they are not confused with the “not going” color.

## Three-month overview and folding

The top of the page is a **三个月总览** (three-month view): the current calendar month in Asia/Shanghai plus the next two, computed in the browser from today's date. Each month lists a one-line summary (date, name, city, status, short why). Clicking a summary expands that event's detail card and its month group below, then scrolls to it and briefly highlights it. An event that spans months appears in each month it touches.

Month blocks in the overview and each event card can be folded independently (▸ / ▾). The **全部展开** / **全部折叠** buttons open or close the detail month groups and event cards; **全部折叠** leaves the three-month overview months open so the visibility layer stays on screen. Overview months can still be folded individually. Fold state is remembered in `localStorage` (`fta-event-radar-folds-v1`) when available. The no-script fallback embeds the same three-month summaries (frozen at the last commit's "today") and uses `<details>` so items still fold.

## Split view: calendar left, list right (2026-12-09)

The detail area is a **split view** (JG asked for this on 2026-12-09):

- **Left: one compact calendar**, about 350px wide, horizontally compressed. Events show as small status-colored dots (names are in the day's tooltip). `‹ ›` change the month; **回到今天 · Today** returns to the current month. The calendar opens on the **current month** with **today** outlined in blue. On desktop (≥900px) the calendar is sticky while the list scrolls.
- **Right: one line-item list** of the same event cards as before (same ids, badges, colors, folding). The list **rotates with time**: it starts at today, so events from today on come first (ordered by their next session on/after today). Events whose last day is before today go into a collapsed **已过去 · Past** `<details>` block at the end of the list. "Today" is the viewer's date in Asia/Shanghai, computed in the browser on load.
- **Clicking a day** in the calendar selects it and scrolls to / highlights that day's cards on the right (opening the Past block if they are there). Clicking an overview item still jumps to its card.
- **Below 900px** (phones) the two stack: calendar first, list second, both full width.
- The **排序 Sort** control still applies: ascending (default) keeps today-first; descending reverses the order inside the upcoming list and inside the Past block, but Past always stays at the end.
- The no-script `#events-plain` list is unchanged in content and stays chronological.

### Split view at the top (2026-12-09b)

JG said the list must not sit at the bottom, so the page order is now:

1. Site header.
2. A compact filter/status row (状态 Status + 排序 Sort selects, status count chips). On phones the labels sit inline with the selects and the chips wrap.
3. **The split view** (calendar left, list right; stacked on phones). At 1280px it starts about 220px from the top; at 390px the calendar starts about 240px down.
4. Below the split, one collapsed `<details id="more-info">` **更多信息 · More info** holding the page intro/hero (title, disclaimer, legend, last-updated, entry count), the **三个月总览** three-month overview and the **即将到来的截止日期** deadlines box. It is closed by default.
5. The no-script `#events-plain` list (hidden when JS runs).

Overview items still link to `#<event-id>` cards in the split list above (they scroll up to the card and open it, including cards inside Past). Also fixed: a stray nested `<li><li>` in the static December overview and the matching missing `<li>` before the 12/28 Pickleball Neon item (markup only, no data change).

### Calendar as the main element, list as a wheel (2026-12-09c)

JG 2026-12-09 09:10: the calendar was too small and should be the main element (at least 60% of the width), readable on its own; the list on the right (~40%) should scroll like a wheel; one page = one month.

- **Desktop (≥900px): 62% calendar / 38% list** (measured 61% / 37% of the split at 1280px). The top area (`.top-area.wrap`) may grow to 1600px wide on large screens.
- **Day cells show event-name chips** in the status colors (观察 near-black, 考虑 yellow, 已报名/决定去 green, 不去 red) instead of dots. Desktop: up to 3 chips per day, each up to 2 lines, then ellipsis. Phones: up to 2 chips per day, up to 3 short lines, then "+N". The "★ 必去" prefix stays in the chip text.
- **One month per page**: `‹ ›` flip months, **回到今天 · Today** returns to the current month, and on touch devices swiping left/right on the calendar flips to the next/previous month (vertical swipes still scroll the page). Opens on the current month with today outlined.
- **The list is a wheel**: on desktop the right column is its own vertical scroll area, fixed to the viewport height (`100dvh − header − 24px`), with a slim vertical slider on its right edge that follows and controls the scroll. It stays rotated from today, with 已过去 · Past collapsed at the end; its scroll position is kept when the month is flipped. Clicking a day highlights that day's cards and scrolls the list (not the page) to them. On phones the list sits below the calendar and scrolls with the page.

### List synced to the displayed month; Sunday-first calendar (2026-12-09d)

JG 2026-12-09 09:18–09:20: the right-hand list did not follow the month (January on the calendar, December in the list); November items showed in the January view; the week should start on Sunday; weekday cells should be a bit darker.

- **Strict month sync**: when the calendar shows month M, the right list contains only events whose own dates (including `dates` sessions) overlap M. The list heading is that month, e.g. "2027年1月 · January 2027", with the count of that month's events.
- **Current month**: the list starts from today; events of that month whose days are all before today go into a collapsed **本月已过去 · Earlier this month** block at the end. Other months (past or future) list their events normally, with no Past block.
- Flipping months with `‹ ›`, swiping, or **回到今天 · Today** updates the list immediately and scrolls it to the top. A month with no events shows **本月暂无活动 · No events this month**.
- Multi-month events appear in each month they overlap. Status filter and sort apply within the displayed month. Day-click highlighting works within the month's list.
- Overview links (`#id`) flip the calendar to the month of the overview column that was clicked (otherwise the current month if the event overlaps it, otherwise its next month) and then open and highlight the card.
- **Week layout**: Sunday is the first column, Saturday the last (日 一 二 三 四 五 六). Mon–Fri cells have a slightly darker base (`#EEF0E8`); Saturday and Sunday stay white.
- **Record date on cards**: the "本条更新 Record updated" line is now a small grey **收录 Added/updated: M/D** line under 来源 Source, so it is not mistaken for the event date.

## How to add or update an event

1. Edit `events.json` only after you have a verified `start` (and `end`) date from a source (official page, organizer email, or a teammate's researched note that cites a source).
2. Put new objects in the `events` array. Keep **GBWICO 2027** (`id`: `gbwico-2027`) as the first entry unless it is removed.
3. Set `updated` on the event (date, `YYYY-MM-DD`) and bump the file-level `updated` timestamp.
4. Sync the embedded copy in `index.html` (see above).
5. Commit as a normal commit on `main`. Do **not** rewrite git history and do **not** force-push. Do **not** edit other site pages, `lom/`, or the top navigation to advertise this folder.
6. Push to `main`. GitHub Pages usually updates https://fta7ai.com/events/ in one to two minutes. Confirm both the page and `events.json` return HTTP 200 with the new content.

## Schema

Top level:

| Field | Meaning |
|---|---|
| `title` | Page title |
| `timezone` | `Asia/Shanghai` |
| `updated` | Last update, ISO 8601 with offset |
| `note` | Short scope note for humans and agents |
| `events` | Array of event objects |

Each event:

| Field | Required | Meaning |
|---|---|---|
| `id` | yes | Stable kebab-case id, unique in the file |
| `name` | yes | Chinese (or usual) display name |
| `name_en` | yes | English name |
| `start` | yes | Inclusive start date `YYYY-MM-DD` |
| `end` | yes | Inclusive end date `YYYY-MM-DD` (same as `start` if one day) |
| `dates` | no | Explicit session dates when `start`/`end` is only a span (e.g. weekly meetups) |
| `city` | yes | City in Chinese |
| `city_en` | no | City in English |
| `venue` | yes | Venue; use `待核实` or `场馆待核实` if the city is known but the hall is not |
| `type` | yes | Type in Chinese (学术研讨会, 黑客松, 展会, …) |
| `type_en` | no | Type in English |
| `status` | yes | One of: `watching`, `considering`, `registered`, `going`, `not_going` |
| `status_zh` | yes | Chinese label: 观察 / 考虑 / 已报名 / 决定去 / 不去 |
| `cost` | yes | Fee notes in Chinese. Write `未核实` if unknown. Do not invent a price. |
| `deadlines` | yes | Array of `{ "date": "YYYY-MM-DD", "label_zh": "...", "label": "..." }`. Use `[]` if none. |
| `why` | yes | Why it is on the radar, plus caveats, schedule notes, conflicts |
| `official_url` | yes | Official or registration URL; empty string if none is verified |
| `source` | yes | Who found it (e.g. `f13`, `f13+SA`) |
| `updated` | yes | Date this record was last checked `YYYY-MM-DD` |

Status values are English in `status` so machines can filter; always pair them with `status_zh`.

## Local preview

Open `events/index.html` over a local static server (so `fetch('events.json')` works), or just open the file — the embedded fallback still renders the list.
