# Client feedback — 2026-11-18 (sheet tab 12.17)

> Vietnamese version: [`2026-11-18-client-feedback.vi.md`](2026-11-18-client-feedback.vi.md).
> This English file is the main copy. When one changes, update the other to
> match. "Role" in the client's wording means *position* (PRD §3.3).

Status: **partly decided.** Items 1, 5 and 6 are applied to PRD v1.21 as the
client asked, with Tony's go-ahead on 2026-11-30 (section 0). Item 2 is the
feedback v1.20 already answered. Items 3 and 4 refer to video clips the client
sent on Messenger and are still open (section 2).

Source: the shared sheet *FEEDBACK-WATCHTOWER*, tab *12.17*. Every item was
written by the client's contact (huyhoang.tran0703). The sheet was last
changed on 2026-11-18, so the tab is dated by that day.

---

## 0. Decisions (applied to PRD v1.21)

| # | Topic | Decision | Source | PRD |
|---|---|---|---|---|
| J1 | Quick actions in the side panel | The **All** action is removed. *Add registered periods* and *Clear all* keep their places, with the space between them left empty (item 1) | Client, Tony (go-ahead) | FR-O43 |
| J2 | Usual positions in the side panel | The panel no longer lists the staff member's usual positions, so it is shorter and needs less scrolling. The staff list, the staff form and Add still show them, and the position chips in the panel still flag a position outside experience (item 5) | Client, Tony (go-ahead) | FR-O43, FR-A12 |
| J3 | Registration time on markers | Markers registered and not yet placed no longer carry the time of the first save, and the **Registration times** switch is removed from the calendar toolbar. The registration order and times stay in the marker's hover details, the side panel and the order of the Add list (item 6) | Client, Tony (go-ahead) | FR-S23, FR-O42 |

None is added to the pending-confirmation list.

---

## 1. Items as written

| # | By | Item (translated) |
|---|---|---|
| 1 | Client | Can the "All" button be removed? It is almost never needed, and removing it leaves more room. Keep "Registered periods" and "Clear all" where they are, with the space between them left empty. |
| 2 | Client | Feedback on giving positions, in the clip sent on Messenger. |
| 3 | Client | Feedback on the highlight of staff already placed on the schedule, in the clip sent; and can the tick be removed? |
| 4 | Client | Feedback on the filters, in the clip sent. |
| 5 | Client | The "Usual positions" block can be removed to make the panel shorter. The panel is so long that it has to be scrolled up and down, which interrupts the work. |
| 6 | Client | The "Registration times" button doesn't need to be shown by default, since the panel already has the times once a staff member's name is clicked. It could be removed from the main screen altogether: to see a staff member's details, click that staff member. |

---

## 2. Analysis

**Item 1 (J1).** The space left by *All* is kept empty, as the client asked,
so the two remaining actions don't move and a hand used to their places finds
them where they were.

**Item 5 (J2).** Only the list in the panel goes. Usual positions are still
the staff member's experience: the out-of-experience flag (FR-O32), the "!"
on a position chip in the panel and the experience filter all read them as
before.

**Item 6 (J3).** The client offered two readings: off by default, or removed
altogether. The change takes the second, which the client preferred ("could
be removed from the main screen altogether"). The marker's hover details
already showed the registration order and first save, so nothing is lost on
a computer with a mouse; on a touch screen, the side panel shows them. If the
client would rather keep the switch, off by default, it can come back.

**Item 2 (answered by v1.20).** Tony confirmed on 2026-11-30 that this is the
feedback v1.20 answered on 2026-11-20: a position chip gives the position at
once.

**Items 3 and 4 (open).** Each points at a video clip that is not in the
sheet, so they can't be written up until Tony describes them. Item 3's question of removing the tick reaches the side
panel's model: the ticked periods are the day the staff member will have
after Save (ADR 0031), so removing the tick needs another way to show and
change which periods they work.
