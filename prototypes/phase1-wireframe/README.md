# Phase 1 wireframe

The wireframe reviewed with the client on 2026-10-10 and 2026-10-11. It's the reference for every change in PRD v1.9 (PRD §5.3). Everything else still follows `../phase1-demo.html`, and the PRD wins over both.

Since 2026-11-01 it also draws PRD v1.11: seven positions without QC in the client's order and colours, solid markers with sub-position marks, states shown by shape rather than hue (grey marker with a check, a "!" badge, a struck-through nickname, labelled Draft/Published badges), grouping by position in a cell, the Friday 13:00 close, the registration order with its time labels and toolbar switch, the schedule export (published weeks, under **Export** in the calendar toolbar), and the agreed late start with no grace. The client approved the wireframe up to PRD v1.10 on 2026-10-17 and reviewed the v1.11 drawings in the Try-out on 2026-11-10 (`docs/feedback/2026-11-10-client-feedback.md`).

Since 2026-11-30 it draws PRD v1.21: v1.14 (below), with a side panel without the *All* action or the usual positions and markers without the registration time label or its toolbar switch (v1.21), several selected periods in the side panel (v1.18), position chips giving the position at once to the selected periods beside the *Apply to the placed shifts* action (v1.20), and placed markers without a position above the unplaced ones (v1.19), the cool selection tint narrowed in v1.16 to the registered cells a staff member is not placed in, and in v1.17 the Staffing section's Google-style day tabs, its Reset and Apply to the whole week actions, and the periods labelled Ca 1–Ca 5 (v1.15 changed no screen); before that, v1.13: the client's new colours (Phụ trách grey), Pha chế's Latte and Topping, marks 1–4, T, N and B in a solid badge on the marker's top-right corner, registered markers unfilled with a dashed outline, Add placing at once in a draft week, usual positions with no limit, a click on a header date opening that day, Day starting from the open panel's day, a side panel whose ticks are the day after Save (every held period ticked, the clicked unplaced period as a suggestion, Save writing only the changes, the position going to the context period and newly ticked ones, Reset, Cancel (which also takes back a chip Add has just placed) and a Save / Discard / Stay question on leaving; a click on the context marker closes the panel, ADR 0031), the owner's note for the week (toolbar) and a schedule note per day (beside each date, and on My profile for staff working that day). Creating a staff member works, also in the Try-out, where you can then sign in as them. The v1.14 changes (feedback of 2026-11-12): the client's 32 real staff in the sample data and the Try-out; the **Lịch quán** (shop schedule) screen for staff, with the Owner's switch in the account menu; a warm dot on the marker's bottom-right corner for a warning; the selection tint (warm cells where the selected person is placed, cool where they registered, by the marker selected); staff registered for a period but placed elsewhere that day folded into "+N", whose list brings a marker back with the side panel; an empty spot on the calendar closing the panel; the owner's note opening full width with basic formatting; schedule notes in the export and editable after publication without a separate publish step; and no 3 Days view. The PRD applies wherever the two differ.

All data is fake, and nothing is saved: every action only changes data held in the page.

The one exception is the **Try-out** state (`tt` = `thu`, "Trải nghiệm từ đầu" in the state menu), added on 2026-11-04 so the client can walk the whole Phase 1 flow. It starts with only the staff records; registrations, shifts, staffing need, lateness and the activity log are empty. A band above the app shows a fake clock, the account in use and five steps: staff register → registration locks → owner places people and gives positions → publish → record lateness and check shifts. Sign in picks any account without a password. What the client does is kept in the browser's `localStorage` (with `window.name` as a fallback), so it survives switching screens, reloading and new versions published to the same link, until **Start over** clears it. The storage key (`watchtower-wf-thu-v2`) must not change while the client is trying it out, or their data is left behind. Since 2026-11-18 **Back up** copies all of it as one line of text starting with `WATCHTOWER-THU-2:`, and **Restore** pastes that text back, replacing what is there, so the client can move to another device or link without losing their work; there is no file download, since the artifact frame blocks downloads. The band also offers shortcuts (sample registrations for everyone else, sample staffing need, sample placing) so the client doesn't have to enter 22 people by hand. Opening the link at `#lich.b.mau.cham.2.desktop.duoi.vi.thu` starts there. Try-out is a demo aid, not part of the product, and the static screens in `design/phase1/` leave it out.

## Open it

Serve this folder and open `wireframe.html`, for example:

```
python -m http.server 4173 -d prototypes/phase1-wireframe
```

then go to `http://localhost:4173/wireframe.html?man=lich&v=b&mau=mau`.

The toolbar at the top switches the screen, the option (the chosen ones are recommended), colour on/off, accent, logo, desktop or phone, VI/EN, and the demo state. The same settings can go in the URL:

| Parameter | Values |
|---|---|
| `man` (screen) | `lich` weekly calendar · `tre` lateness · `nv` staff · `nk` activity log · `ranh` availability · `ca` my shifts · `dn` sign in |
| `v` (option) | `a`–`e` where a screen has options; chosen: calendar `b`, every other screen `a` |
| `mau` | `mau` colour, `xam` greyscale |
| `kho` | `desktop`, `mobile` |
| `lang` | `vi`, `en` |
| `tt` (state) | depends on the screen, e.g. `du-lieu`, `chua-vi-tri`, `cong-bo`, `nhap`, `khoa-quen` |

## Files

- `wireframe.html` — page shell, colour tokens and the wireframe toolbar styles
- `wf-data.js` — mock staff, registrations, assignments and the configurable hour rules (`RULES`)
- `wf-thu.js` — the Try-out state: the stored data, fake clock, band, sign-in picker and shortcuts. It loads between the two other scripts
- `wf-app.js` — every screen, option, state and interaction

When you change a script, bump the `?v=` on its `<script>` tag in `wireframe.html` so browsers don't run a cached copy.
