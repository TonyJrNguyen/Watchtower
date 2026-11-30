# Phase 1 Build Roadmap — Watchtower

**For:** the developers starting the Phase 1 build, and the reviewer.
**Source of behaviour:** PRD `docs/prd/shift-scheduling-solution-requirements.md` **v1.21** (2026-11-30). Acceptance criteria: `docs/backlog/01-epics-and-user-stories.md`, brought to v1.21 on 2026-11-30.
**Companion to:** `02-delivery-roadmap.md`, which covers the phase-level plan, Phase 2–3, rollout and the risk register. This document covers only **how Phase 1 is built: in what order, and what matters most**.
**Status:** Draft for Tony's review, 2026-11-30. The priorities are proposed, not yet agreed.

---

## 1. How to use this document

| Question | Where the answer lives |
|---|---|
| What must the feature do? | The PRD requirement (FR-/NFR- ID). **The PRD wins** over every other document |
| How do I know it's done? | The story's Gherkin in the backlog (01), plus the Definition of Done (§7 here, §7 of 01) |
| What should it look like? | `prototypes/phase1-wireframe/` for every change from v1.9 on, `prototypes/phase1-demo.html` for the rest, and the approved static pages in `design/phase1/` as starting markup (PRD §5.3) |
| A rule seems unclear | `docs/decisions/pending-confirmation.md`. If the rule is listed there, build it **configurable** (§6.2), never hardcoded |
| Why was it decided this way? | `docs/adr/` and `CONTEXT.md` (glossary) |
| In what order do I build it? | This document |

Words to use in code: **position** (vị trí), never "role", which is for access control (Administrator, Staff, Superadmin). Staff are shown by **full name** wherever it fits; the **nickname** only in compact places such as calendar markers and the export.

---

## 2. Priority scale

Every Phase 1 story is in the contracted scope. The priority says **what to build first and what may slip**, not what may be dropped.

| Priority | Meaning | Rule |
|---|---|---|
| **P0: Core** | Without it the weekly loop cannot run once end to end: staff account → sign in → register → see who registered → place with a position → publish → staff see their own schedule → record a lateness and see it classified | Built first, in the walking-skeleton pass (§4). Never deferred |
| **P1: Gate** | Needed to pass the Phase 1 acceptance gate (02 §4) and to run real weeks in the pilot | Built in the second pass. Deferred only with Tony's agreement |
| **P2: Complete** | Asked for by the client and in scope, but the shop can run a week without it | Built last. **The first candidates for a follow-up release** if the timeline slips, which needs the client's agreement |

**Not in Phase 1 (won't):** notifications and push (E6, S-1.9, all FR-N*), the control centre (E8, FR-O34–O37, S-16.1, S-16.4), payroll close, the bonus engine and dashboards (E9–E12, FR-C* except FR-C13/C14, FR-B* except FR-B1/B17, FR-P*), Shift Lead access (FR-L1–L4), the time clock (E13–E14, FR-T* except FR-T18). Lateness produces **no money** in Phase 1 (ADR 0012). Nothing in Phase 1 depends on any of these.

---

## 3. Now / Next / Later

| Horizon | Scope | Confidence |
|---|---|---|
| **Now: Phase 0 (technical) + Phase 1** | M0–M10 below, then a pilot with 8–10 staff alongside Zalo. 270 md of stories + 20 md of enablers | High on scope. Dates depend on team capacity (§8) |
| **Next: Phase 2** | Notifications and web push, control centre, payroll close from assigned hours, bonus and streak engine, dashboards, retention, Shift Lead access (FR-L1–L4), the Administrator's evaluation (FR-P7) | Medium. Starts after 3 clean weeks in production. FR-L and FR-P7 have no stories yet: estimated only when the client asks for a Phase 2 quote |
| **Later: Phase 3 / Future** | Automated time clock and presence (blocked on G51), break monitoring (may be cut), the remaining configuration (FR-O18, FR-O27, FR-P6), native apps | Low. No dates |

---

## 4. Build order

Three passes over eleven milestones. Each milestone ends with something Tony can try on **staging**.

1. **Pass 1, walking skeleton: every P0 story, in milestone order** (125 md). The loop runs end to end on staging, thin: desktop-first for the Owner, phone for staff, no filters, no notes. This proves the data model (draft vs. saved registration, joined assignments, draft vs. published) before anything is built on top of it.
2. **Pass 2, the gate: every P1 story, in milestone order** (123 md). After it the shop could run real weeks.
3. **Pass 3, complete: every P2 story** (42 md), then the hardening of M10 and the pilot.

Where a P2 story is much cheaper while its surface is open, build it in pass 2 and say so at planning. **S-4.18 (undo/redo)** is the case to plan for: whether or not it is built early, every placing and position change in M5–M6 goes through one server-side command path that an undo can replay (backlog S-4.18 note).

### 4.1 Milestones

| # | Milestone | Demo on staging | Epics | P0 / P1 / P2 md | Total | Needs |
|---|---|---|---|---|---|---|
| **M0** | Foundation | An empty app deploys at night to staging and production, signs in a seeded Superadmin, and a restore drill has been run | Enablers | 11 / – / – | **11** | Stack decision (C1) |
| **M1** | Accounts & access | The Owner creates a staff account with a nickname; that staff member signs in on a phone and can reach nothing of anyone else's | E1 | 13 / 12 / 3 | **28** | M0 |
| **M2** | Availability registration | A staff member saves a week on a phone, with custom times and a note; the draft is invisible to the Owner; it locks at Friday 13:00 | E2, E16 | 15 / 14 / 2 | **31** | M1 |
| **M3** | Weekly calendar: who registered | The Owner sees every staff member by nickname in each period they can work, by Day or Week, earlier weeks read-only | E4, E3 | 21 / 15 / – | **36** | M2 |
| **M4** | Staff list, filters & staffing needs | The Owner narrows the calendar to a few staff and sets the needs per position, period and day | E4, E3, E16 | – / 22 / – | **22** | M3 |
| **M5** | Placing on the calendar | The Owner places people for a full draft week from the side panel, on desktop and phone | E4, E16 | 26 / 13 / 5 | **44** | M3 |
| **M6** | Positions & coverage | Every shift has a position (Phụ trách only for granted staff), coverage per position is right, custom-time requests are answered | E3, E4 | – / 15 / 5 | **20** | M5 |
| **M7** | Publish & My profile | **The whole scheduling loop works**: the gate, publish, each staff member sees their own schedule; usual positions update themselves | E5, E1, E4 | 14 / 9 / 7 | **30** | M5 (M6 for P1) |
| **M8** | Changes after publication | The Owner edits, swaps, cancels and shortens published shifts with cover, from a phone too | E4, E16 | – / 17 / 1 | **18** | M7 |
| **M9** | Lateness & pay estimate | **The Owner records a lateness on a phone on the floor and sees it classified in minutes and status** | E7, E16 | 20 / 6 / 8 | **34** | M7 (not M8) |
| **M10** | Configuration surfaces & release | Release candidate: every surface passed on a real phone and a desktop browser | E1, E16 | 5 / – / 11 | **16** | All |
| | **Total** | | | **125 / 123 / 42** | **290** | |

```
M0 ─▶ M1 ─▶ M2 ─▶ M3 ─┬─▶ M4
                      └─▶ M5 ─▶ M6
                           └─▶ M7 ─┬─▶ M8 ─┐
                                   └─▶ M9 ─┴─▶ M10 ─▶ Pilot
```

**Critical path:** M0 → M1 → M2 → M3 → M5 → M7 → M9 → M10. M4 and M6 can run beside M5 and M7 once their parent is done; M8 and M9 are independent of each other, so a second developer can take one of them. Keep M9 on the critical path, not M8: lateness recorded from day one is the history Phase 2 payroll and bonus will read.

---

## 5. Epics in Phase 1

| Epic | Goal | Stories md | P0 / P1 / P2 | Milestones |
|---|---|---|---|---|
| **E1 Foundation, Access & Configuration** | Accounts with nickname, base and lead rates, the shift-lead switch, usual positions learned from the schedule; sign-in, roles, audit log, VI/EN, configuration | 45 | 13 / 16 / 16 | M1, M7, M10 |
| **E2 Weekly Availability Registration** | Staff register Ca 1–Ca 5 inside Thu 00:00 – Fri 13:00, as a draft until Save, with custom times inside a period and a note per day; first save sets the registration order | 29 | 15 / 12 / 2 | M2 |
| **E3 Staffing Needs, Positions & Coverage** | Needs per position, period and day in the Staffing section; sub-positions and attributes; coverage before and after placing | 24 | – / 24 / – | M3, M4, M6 |
| **E4 Weekly Calendar & Shift Assignment** | One calendar: see who registered → place people → give positions; post-publication changes; notes | 100 | 42 / 45 / 13 | M3–M8 |
| **E5 Draft, Publish & My profile** | Drafts invisible to staff, the publish gate with skip reasons, publish, the staff member's own schedule, export, the shop schedule | 22 | 14 / 5 / 3 | M7 |
| **E7 Attendance & Lateness (manual)** | 10-minute grace, late penalty from minute 11, double deduction from minute 16, anomaly when the deduction ≥ the shift, all in minutes and status; bonus preview; pay estimate | 26 | 12 / 6 / 8 | M9 |
| **E16 Responsive Parity** *(cross-cutting)* | Every Phase 1 surface works on a 390 px phone and a desktop browser | 24 | 9 / 15 / – | M2, M4, M5, M8, M9, M10 |
| **Enablers** | Data model and time zone, tenant scoping, environments and CI/CD, calendar grid, rules engine | 20 | 20 / – / – | M0, M3, M9 |

E1's stories are spread over M1, M7 (S-1.16, S-1.17) and M10 (S-1.13, S-1.14). Totals: **P0 125 md · P1 123 md · P2 42 md**, matching §4.1.

---

## 6. Milestone detail

Each line: **story · priority · effort** — the user story — what it depends on. Full acceptance criteria are in the backlog under the same ID.

### M0 — Foundation (11 md)

- **ENABLER-6 · P0 · 5 md** — Environments: production and a **staging** environment with sample data only; CI/CD with automatic deploys **only between 23:00 and 07:00** (Asia/Ho_Chi_Minh), Vietnamese release notes; backups and a **restore drill**. Migrations keep the running version working, so a release can be rolled back the same night. Hosted in Vietnam. *ADR 0027, ADR 0035.*
- **ENABLER-1 · P0 · 4 md** — Scheduling data model and time handling: every timestamp stored **with its time zone**, every rule evaluated in **Asia/Ho_Chi_Minh**; money as **integer VND**. Core records: StaffAccount, ShiftPeriod, Position (with sub-positions, attributes, colour, order, mark), Registration (draft and saved versions per staff and week), Assignment (one position per run of neighbouring periods), SkipRecord, LatenessRecord, PositionHours, AuditEntry, Settings (PRD §4.10). *NFR-11, ADR 0016.*
- **ENABLER-7 · P0 · 2 md** — Tenant scoping from the first migration: a tenant on every client record, set on the server from the signed-in account, every query and read rule scoped by it, **per-tenant settings** holding every configurable rule (§6.2), and a CI test that no query returns another tenant's records. *NFR-12, ADR 0034.*
- **Also in M0, inside the first stories' estimates:** audit-log infrastructure (ENABLER-2, in S-1.7), the PWA shell with manifest (ENABLER-3), the i18n scaffold so no string is ever hardcoded (in S-1.8), and seed data: the seven positions in the client's order and colours, Ca 1–Ca 5 with their times, the registration window, skip reasons.

**Decided in M0:** ORM, authentication, validation and test libraries, within the licence allowlist of ADR 0025. Record any that constrain later work.

### M1 — Accounts & access (28 md)

- **S-1.1 · P0 · 4 md** — *As an Administrator, I want to create a staff account with profile, nickname, base rate and, if I like, usual positions, so that a new hire can start registering the same day.* — M0
- **S-1.2 · P0 · 3 md** — *As a staff member, I want to sign in with the credentials the Owner gave me, so that I can register and see my own schedule.* Server-side read rules from the start (NFR-2), with negative tests. — S-1.1
- **S-1.11 · P0 · 2 md** — *As an Administrator, I want to give every staff member a nickname nobody else active has, so that two people called Mai are never confused on the calendar.* Default "given name + family initial". — S-1.1
- **S-1.8 · P0 · 4 md** — *As any user, I want to use the app in Vietnamese or English, chosen per user, so that I read the interface in the language I work in.* — M0
- **S-1.3 · P1 · 2 md** — *As an Administrator, I want to change a staff member's profile, usual positions or rates at any time, so that a change takes effect without a release.* — S-1.1
- **S-1.4 · P1 · 3 md** — *As an Administrator, I want to deactivate a departing staff member without deleting their history, so that their login stops but their records survive.* Future shifts stay and are flagged (FR-A10). — S-1.1
- **S-1.5 · P1 · 1 md** — *As an Administrator, I want to set a new password in the staff member's own record, so that they get back in without a self-service reset.* FR-A7 pending confirmation (UI only). — S-1.1
- **S-1.7 · P1 · 4 md** — *As an Administrator, I want to see who changed what and when, so that I can answer a question about a change without relying on memory.* The writer exists from M0; this is the screen. — ENABLER-2
- **S-1.15 · P1 · 2 md** — *As an Administrator, I want to turn on Phụ trách with a lead rate for the staff I trust to lead a shift, so that only they can be placed as shift lead.* — S-1.1
- **S-1.6 · P2 · 1 md** — *As an Administrator, I want to include former staff in a view when I need to, so that they stay out of my way but remain reachable.* — S-1.4
- **S-1.10 · P2 · 2 md** — *As an Administrator, I want to see every Superadmin access session, so that the provider's access to my data is visible to me.* — S-1.7

### M2 — Availability registration (31 md)

Build notes: availability keeps a **draft and a saved version** per staff member and week; every rule and every Owner view reads the saved version only (ADR 0019). Registration is whole periods; custom times never leave their period (ADR 0003, 0018). A staff member with no registration is fully available (ADR 0004). The lock is evaluated on the server in UTC+7.

- **S-2.1 · P0 · 5 md** — *As a staff member, I want to tap the shift periods I can work on each day of next week, so that the Owner knows my constraints without a Zalo conversation.* — M1
- **S-2.3 · P0 · 2 md** — *As a staff member whose plans changed, I want to edit or delete a day's registration while the window is open, so that the Owner works from my current availability.* — S-2.1
- **S-2.5 · P0 · 2 md** — *As a staff member, I want to be stopped from registering the same period twice, so that my daily total is a number the Owner can trust.* — S-2.1
- **S-2.7 · P0 · 4 md** — *As a staff member, I want to work on my registration as a draft and send it with Save, so that the Owner never schedules from something half-changed.* A forgotten draft is saved automatically at the cutoff. — S-2.1
- **S-2.6 · P0 · 2 md** — *As an Administrator, I want nothing to change after Friday 13:00, so that I build the schedule against a fixed input.* — S-2.7
- **S-2.2 · P1 · 1 md** — *As a staff member free all day, I want to register every period of a day with one tap, so that full availability doesn't cost five taps.* — S-2.1
- **S-2.4 · P1 · 3 md** — *As a staff member with reduced availability, I want to submit fewer than 5 days or 8 hours a day and still be accepted, so that I register my real constraints.* A day with the whole of Ca 5 raises no warning. — S-2.1
- **S-2.8 · P1 · 5 md** — *As a staff member who can only arrive late or must leave early, I want to set my own start and end inside a registered period, so that the Owner knows exactly when I can work.* 15-minute steps. — S-2.7
- **S-2.10 · P1 · 3 md** — *As an Administrator, I want to see when each staff member first saved, ranked by it, so that I can give priority to those who registered first.* The Owner-side display lands with M3/M5. — S-2.7
- **S-16.6 · P1 · 2 md** — *As a staff member without a usable phone, I want to register and check my schedule in a desktop browser, so that a broken phone doesn't cost me my shifts.* — S-2.1
- **S-2.9 · P2 · 2 md** — *As a staff member, I want to leave a short note on a day (up to 120 characters), so that the Owner sees the reason next to my name.* — S-2.7

### M3 — Weekly calendar: who registered (36 md)

Build notes: the calendar is built in-house (ADR 0028). Measure rendering with 40 staff on the oldest phone in the team **in this milestone**, not at the end. Colour means **position**, never person, and no state is shown by hue alone. Staff in view are decided by the dates in view.

- **ENABLER-4 · P0 · 5 md** — Calendar grid: week and day layouts, cells that grow to fit, the one-day phone view, marker component. — M2
- **S-4.1 · P0 · 16 md** — *As an Administrator, I want to see every staff member in every period they can work, for the whole week, on the same calendar I schedule on, so that I don't cross-reference 40 submissions.* Split at planning: (a) read view with nickname markers and placed-of-needed counts **[P0]**, (b) marker states, (c) marks badge, warning dot and icons, (d) folded "+N", hover/tap. — ENABLER-4
- **S-4.17 · P1 · 6 md** — *As an Administrator, I want to switch between Day and Week, move back and forward and open earlier weeks read-only, so that I can focus on a busy day and check what was scheduled before.* — S-4.1
- **S-4.19 · P1 · 5 md** — *As an Administrator scanning a day from Ca 1 to Ca 5, I want each person to keep their place down the day, with placed markers first and grouped by position, so that I can follow someone without reading every name.* — S-4.1
- **S-3.4 · P1 · 2 md** — *As an Administrator, I want to tell who actively registered every period (star) from who registered nothing (counted as free), so that I know whose "fully available" is silence.* The Phase 1 substitute for the FR-N5 reminder: the Owner chases defaulters on Zalo. — S-4.1
- **S-3.5 · P1 · 2 md** — *As an Administrator, I want to see registered days and hours per staff member, with anyone below expectation flagged, so that I can spot a pattern without blocking anyone.* Staff who registered nothing are not flagged. — S-4.1

### M4 — Staff list, filters & staffing needs (22 md)

Build notes: the ticked staff list is the **only selection state**; each filter option mirrors it the way a spreadsheet filter does (ticked, "–" or empty). Needs are per position, never per sub-position.

- **S-4.2 · P1 · 9 md** — *As an Administrator, I want to tick any combination of staff and select whole groups through filters, so that I can compare candidates without the other 38 in the way.* Split: staff list with master checkbox and the "not in these dates" section; the Filters panel. — S-4.1
- **S-3.1 · P1 · 7 md** — *As an Administrator, I want to set how many people I need per position, period and day in the Staffing section, with Reset, Apply to the whole week and Copy from last week, so that I judge coverage against a target.* — S-4.1
- **S-3.2 · P1 · 4 md** — *As an Administrator, I want to see registered availability against my needs, so that I know where I have a problem before I start placing.* A need with nobody registered behind it is marked prominently. — S-3.1
- **S-16.7 · P1 · 2 md** — *As an Administrator on a phone, I want the Staffing section, staff list and log to read well, so that I don't need pinch-zoom.* — S-3.1, S-1.7

### M5 — Placing on the calendar (44 md)

Build notes: this is the hardest milestone. Read FR-O43 in full and ADR 0031 before starting. The ticks are **the day the person will have after Save**; Save writes **only the difference**, with a **server-side version check** so a stale panel never overwrites a change unseen. Neighbouring periods with the same position are **one assignment** and split when the position changes, modifying records in place (ADR 0007, 0008). Flag, don't block, except where the PRD blocks (ADR 0005). Buttons stay clickable and explain on click rather than being disabled, except where FR-O43 says otherwise.

- **S-4.12 · P0 · 13 md** — *As an Administrator, I want to select someone on the calendar and handle their whole day in a side panel beside it (a bottom sheet on a phone), so that I can place and still see the rest of the week.* Split: panel view; ticks and the difference Save with its version check; selected periods and position chips; leave dialog, Reset and Cancel; selection tint **[P1 part]**. — S-4.1
- **S-4.3 · P0 · 7 md** — *As an Administrator, I want to place people without choosing positions yet and give positions once the week is in view, so that every shift has enough hands before I decide who does what.* — S-4.12
- **S-4.13 · P0 · 4 md** — *As an Administrator, I want neighbouring periods with the same position joined into one assignment and split when they differ, so that lateness is measured against the shift actually worked.* — S-4.12
- **S-4.16 · P0 · 2 md** — *As an Administrator, I want to be stopped from giving someone two overlapping shifts on the same day, so that one person is never counted twice.* FR-O39 pending: block by default, configurable to a warning. — S-4.12
- **S-4.5 · P1 · 2 md** — *As an Administrator, I want to place someone outside their registered availability when we agreed it on Zalo, so that the system records the decision instead of arguing with it.* Flagged, never blocked. — S-4.12
- **S-4.14 · P1 · 4 md** — *As an Administrator, I want an Add action in each cell to place someone the cell doesn't show, so that I can use someone who agreed on Zalo.* In a draft week it places at once; only the panel's Cancel takes it back. — S-4.12, S-2.10
- **S-16.5 · P1 · 7 md** — *As an Administrator away from my desk, I want to see who registered, place people and give positions on my phone, one day at a time, so that building the week doesn't need a big screen.* — S-4.12
- **S-4.18 · P2 · 5 md** — *As an Administrator building the week, I want to undo and redo placing and position changes (buttons, Ctrl+Z / Ctrl+Y), so that a wrong click doesn't cost me the work of finding what changed.* Through the same server path as any change, never a client-side rollback. — S-4.12, S-4.13

### M6 — Positions & coverage (20 md)

Build notes: headcount, rate and experience live at the **position** level; sub-positions and attributes change no calculation (ADR 0009). One position per period (ADR 0020).

- **S-3.7 · P1 · 4 md** — *As an Administrator, I want to say which station a barista is on or that a server also runs tables, so that the schedule says what each person does without splitting headcount.* Phụ trách needs exactly one of Trong or Ngoài. — S-4.12
- **S-4.21 · P1 · 3 md** — *As an Administrator, I want Phụ trách offered only for staff I've granted it to, refused server-side for anyone else, so that nobody leads a shift or gets the lead rate by accident.* — S-1.15, S-4.12
- **S-3.3 · P1 · 3 md** — *As an Administrator, I want each slot's fill status to update as I place, so that I can tell when the week is done.* — S-3.2, S-4.3
- **S-3.8 · P1 · 2 md** — *As an Administrator, I want a shift that starts mid-period counted as partial, not filled, so that 16:00–21:00 doesn't make Ca 5 look covered.* FR-O38 pending: configurable. — S-3.3
- **S-4.20 · P1 · 3 md** — *As an Administrator, I want to see who asked for custom times and decide when I place them, by their times or the standard ones, so that a late start or early leave is built in or visibly refused.* By their times, starting late, makes an agreed late start (no grace). — S-2.8, S-4.12
- **S-4.6 · P2 · 3 md** — *As an Administrator, I want a position the person hasn't much experience in to be flagged, not blocked, and an experience filter, so that experience helps me choose.* Reads usual positions (S-1.16). — S-4.12, S-4.2
- **S-4.22 · P2 · 2 md** — *As an Administrator, I want a private note for the week, with basic rich text sanitised on the server, so that I don't keep it on paper or in Zalo.* Never readable by staff. — S-4.1

### M7 — Publish & My profile (30 md)

Build notes: drafts are invisible to staff **on the server** (ADR 0006). The publish gate lists every active staff member with no shift and every shift with no position; a skip reason clears a person and does nothing else. The only things staff may read about others: the published shop schedule while the Owner has it on, and the published schedule note of a day they work (NFR-2, ADR 0030, 0032). Usual positions are recomputed **at each publication** (ADR 0022, 0029).

- **S-5.1 · P0 · 3 md** — *As an Administrator, I want to build the whole week without anyone seeing a half-finished schedule, so that staff don't plan around an assignment I'm about to move.* Negative API test required. — S-4.3
- **S-5.2 · P0 · 4 md** — *As an Administrator, I want to be stopped from publishing while an active staff member has no shift or any shift has no position, so that I don't find out on Monday morning.* — S-5.1
- **S-5.3 · P0 · 2 md** — *As an Administrator, I want to mark a staff member as deliberately unscheduled with a reason, so that the gate reflects a decision, not something I forgot.* — S-5.2
- **S-5.4 · P0 · 2 md** — *As an Administrator, I want to publish the week as one explicit action, so that everyone sees their schedule at the same moment.* No notification in Phase 1. — S-5.2
- **S-5.5 · P0 · 3 md** — *As a staff member, I want to see my shifts for the published week on My profile, so that I stop asking on Zalo what I'm working.* Sub-positions shown to staff: FR-O45, pending. — S-5.4
- **S-5.6 · P1 · 1 md** — *As a staff member, I want my published shift to change as soon as the Owner changes it, so that I don't turn up at the old time.* — S-5.5
- **S-1.16 · P1 · 4 md** — *As an Administrator, I want usual positions to follow how I actually schedule people (every position over 50 h in 12 published weeks, no limit, set-by-hand pinned), so that I don't maintain them by hand.* — S-5.4
- **S-5.7 · P1 · 4 md** — *As an Administrator, I want to export a published week or day as an image or PDF, with a legend and each day's schedule note, so that I can send it to the shift leads on Zalo.* — S-5.4, S-4.19
- **S-1.17 · P2 · 2 md** — *As an Administrator, and as a staff member for myself, I want to see hours worked per position, so that usual positions explain themselves.* — S-1.16
- **S-4.23 · P2 · 2 md** — *As an Administrator, I want a schedule note per day, published with the week and read by the staff working that day, so that they know the plan.* Edits after publication apply at once. — S-5.4
- **S-5.8 · P2 · 3 md** — *As a staff member, I want to see the published schedule of the whole shop, with my own markers outlined, so that I can arrange a swap before asking the Owner.* On by default; the Owner's switch turns it off. — S-5.7

### M8 — Changes after publication (18 md)

Build notes: a change is a **modification of the assignment record**, keeping its identity and history (ADR 0008). Shortening by more than 30 minutes needs a cover (FR-O20 pending: configurable).

- **S-4.7 · P1 · 4 md** — *As an Administrator, I want to change a shift's time or holder without destroying its history, so that registration, changes and pay stay connected.* Moving the start later can be marked as an agreed late arrival (FR-O24). — S-5.4
- **S-4.8 · P1 · 3 md** — *As an Administrator, I want to swap two staff members' shifts in one action, so that recording an agreement from Zalo takes one step.* — S-4.7
- **S-4.9 · P1 · 2 md** — *As an Administrator, I want to cancel a published shift with a reason, so that a shift no longer happening stops counting.* — S-4.7
- **S-4.10 · P1 · 4 md** — *As an Administrator, I want to shorten one assignment and extend another in the same action, so that both people are paid for what they worked.* — S-4.7
- **S-16.3 · P1 · 4 md** — *As an Administrator arranging cover, I want to do it from my phone, so that I don't go back to a desk.* — S-4.10
- **S-4.11 · P2 · 1 md** — *As an Administrator, I want to attach a note to a shift without changing it, so that an approved short early departure is recorded without altering pay.* — S-4.7

### M9 — Lateness & pay estimate (34 md)

Build notes: the rules engine is a **pure module** with unit tests for every row of PRD §3.8.3; the same rules will later run on clock input with no change (ADR 0011). Phase 1 shows lateness **in minutes and status only**, no VND, nothing applied to pay (ADR 0012). A deduction that reaches the shift's hours suppresses both the deduction and the penalty and raises an anomaly (ADR 0010). A shift with no entry is on time. Under ADR 0035 a change to how hours, pay or lateness are worked out is approved by the client on staging before it reaches production.

- **ENABLER-5 · P0 · 4 md** — Lateness rules engine: grace, penalty, deduction, anomaly, agreed late start, all thresholds from settings. — M0
- **S-7.1 · P0 · 3 md** — *As an Administrator, I want to record when someone actually arrived, only when they were late, so that the on-time case costs me nothing.* — S-5.4, ENABLER-5
- **S-7.2 · P0 · 5 md** — *As an Administrator, I want the 10-minute grace and the minute-11 penalty applied automatically, with no grace on an agreed late start, so that the rule is applied the same way to 40 staff.* — S-7.1
- **S-7.3 · P0 · 1 md** — *As an Administrator, I want the deduction from minute 16 at twice the elapsed lateness, per minute, recorded in minutes, so that it is ready for payroll in Phase 2.* — S-7.2
- **S-7.4 · P0 · 3 md** — *As an Administrator, I want the system to stop and ask me when the deduction would reach the shift's length, so that a recording error isn't charged to anyone.* — S-7.3
- **S-16.2 · P0 · 4 md** — *As an Administrator who just watched someone arrive 20 minutes late, I want to record it on my phone there and then, so that the record rests on what I saw.* — S-7.1
- **S-7.5 · P1 · 4 md** — *As an Administrator, I want to settle an anomaly and have the week recalculate, so that one decision fixes the chain.* "Did not work" = 0 hours, no penalty (FR-T18 pending: configurable). — S-7.4
- **S-7.6 · P1 · 2 md** — *As a staff member, I want to see every lateness recorded against me, in minutes and status, so that I can raise it with the Owner the same day.* Own records only, enforced on the server. — S-7.2
- **S-7.7 · P2 · 2 md** — *As an Administrator, I want to see while recording what an arrival does to the staff member's weekly bonus, view only, so that I understand the consequence before saving.* FR-B17 pending. — S-7.2
- **S-7.8 · P2 · 4 md** — *As an Administrator, and as a staff member for myself, I want a pay estimate of assigned hours × rate (lead hours at the lead rate, the whole of Ca 5 paid as 7 hours), labelled an estimate, so that the rates mean something before payroll exists.* — S-5.4, S-1.15
- **S-7.9 · P2 · 2 md** — *As an Administrator, I want to open an earlier week on the Lateness screen, read-only, so that I can see who was late and what I decided.* — S-7.2

### M10 — Configuration surfaces & release (16 md + hardening)

The configurable values live in per-tenant settings from M0 and work from day one. Until these screens ship, a change to them is a release, made through staging.

- **S-16.8 · P0 · 5 md** — *As an Administrator and as a staff member, I want every screen tested on a real phone at 390 px and on a desktop browser, so that a layout that works in only one of them isn't found after go-live.* Results recorded per surface. — all
- **S-1.13 · P2 · 5 md** — *As an Administrator, I want to change the shift periods, the minimum daily hours and the Ca 5 rules, so that new opening hours don't need a release.* — M0
- **S-1.14 · P2 · 6 md** — *As an Administrator, I want to adjust the registration window, the position catalogue (names, colours, order, marks) and the skip reasons, so that a rename doesn't wait for a release.* — M0
- **Hardening, not in the story total (planning allowance of about 10 md):** the NFR-2 negative-test suite run against every endpoint, performance with 40 staff on an old phone, import of the client's real staff list, a Vietnamese copy review, the Owner's quick guide and training. Then the pilot (02 §4, §10).

---

## 7. Rules for every story

### 7.1 Definition of Done (short form of backlog §7)

A story is done only when **all** of these hold:

1. Code reviewed and merged; automated tests cover every Gherkin scenario.
2. **Read access enforced on the server** (NFR-2), with a **negative test** proving a staff member cannot get another person's pay, availability, lateness or draft schedule by calling the API directly.
3. Every create, update and delete writes an **audit entry**: actor (a person or **System**), timestamp, old and new values, reason if given (NFR-1).
4. Every query is **scoped by tenant** (NFR-12).
5. Vietnamese and English strings both present; **no hardcoded strings** (NFR-7).
6. Dates and times evaluated in **Asia/Ho_Chi_Minh**, stored with their time zone (NFR-11); money in **whole VND**.
7. Checked on a **real phone at 390 px** and on a **desktop browser**, against the wireframe or the demo (NFR-5).
8. Deployed to staging and accepted by Tony against the Gherkin.

### 7.2 Rules that must be configurable

Each of these is a per-tenant setting with the default shown. None may be hardcoded (ADR 0017).

| Rule | Default | Requirement | Why configurable |
|---|---|---|---|
| Coverage counts only assignments spanning the whole period | On | FR-O38 | Pending client confirmation |
| Two overlapping shifts for one person on a day | Blocked (alternative: warning) | FR-O39 | Pending |
| Leaving early needs a cover above | 30 minutes | FR-O20 | Pending |
| "Did not work" | 0 hours, no late penalty | FR-T18 | Pending |
| Bonus preview on the Lateness screen | Shown | FR-B17 | Pending |
| Password set in the staff profile | Field in the profile | FR-A7 | Pending (UI only) |
| Staff see sub-positions on My profile | Shown | FR-O45 | Pending (UI only) |
| Grace | 10 minutes; 0 on an agreed late start | FR-S9 | PRD |
| Deduction starts | Minute 16 (minute 1 on an agreed late start), × 2 the elapsed lateness | FR-S17 | PRD |
| Registration window | Thursday 00:00 – Friday 13:00 | FR-S1, FR-O28 | PRD |
| Shift periods | Ca 1 07:00–11:00 … Ca 5 17:00–23:00 | FR-O16 | PRD |
| Minimum daily hours; Ca 5 rules | 8 hours; the whole of Ca 5 counts as a full day and is paid until 24:00 | FR-S3, FR-C14 | PRD |
| Usual positions learned | More than 50 hours in the last 12 published weeks | FR-A12 | PRD |
| Shop schedule for staff | On | FR-S24 | The Owner's switch |

### 7.3 Story readiness

A story enters a sprint when its Gherkin matches the PRD as it stands, its Vietnamese wording is agreed, and it is **5 md or less**. S-4.1, S-4.2, S-4.3, S-4.12 and S-16.5 are above that and are split at planning along the lines given in §6.

---

## 8. Capacity and dates

The plan has **no calendar dates** on purpose: the build team is smaller than the two paid full-time developers 02 §7 assumed, and dates depend on how many days a week the developers can actually give.

Total: **290 md** (270 story + 20 enabler), plus about 10 md of hardening and the 2-week pilot. Story md include design, build and test of the slice.

| Developer days a week on Watchtower | Weeks for pass 1 (125 md) | Weeks for all of Phase 1 (300 md, before the pilot) |
|---|---|---|
| 10 (two people full time) | ~13 | ~30 |
| 5 (one person full time) | ~25 | ~60 |
| 3 | ~42 | ~100 |

**What to do with this:** fix the real weekly capacity before promising the client a date, and re-forecast after M2, when the first two milestones give a real velocity. If the date is fixed and capacity is not, cut from P2 first, in this order: S-1.13, S-1.14 (values stay settings), S-4.18, S-7.9, S-1.10, S-1.6, S-4.22, S-4.11. Each of these needs the client's agreement, since all of them are in the contracted scope.

---

## 9. Risks for the build

| Risk | Response |
|---|---|
| The side panel (S-4.12) is the most-changed rule in the PRD (v1.13, v1.18, v1.20, v1.21) and the largest story | Build it from FR-O43 and ADR 0031, not from memory of the demo; test the difference Save and the version check first |
| A wrong data model surfaces late | Pass 1 runs the whole loop thin before any P1 work; the draft/saved registration, joined assignments and draft/published states are all exercised by M7 |
| The calendar is slow with 40 staff on an old phone | Measure in M3 |
| A pending rule changes after it is built | §7.2: every one is a setting |
| Personal data on developer machines | Staging uses sample data only (ADR 0035); production access is limited to the named operators |
| Behaviour drifts from the Try-out the client approved | The wireframe is the reference for every v1.9+ change; when it and the PRD disagree, the PRD wins and Tony is told |
