# Watchtower

Shift scheduling and people management for a single café of about 40 staff. Staff register when they can work, the Administrator builds and publishes the week, and the system keeps the record that schedules, lateness, pay and bonus are computed from.

The client speaks Vietnamese. Vietnamese UI terms are given in parentheses where they differ from the English term used in code.

## Language

### People and access

**Administrator**:
The role held by the client, the shop owner (Chủ quán). Manages staff accounts and builds and changes every schedule. "Owner" in prose means the same person.
_Avoid_: Manager, admin user

**Superadmin**:
The role held by the system provider, with full technical access for setup and support. Every Superadmin session is visible to the Administrator.
_Avoid_: Developer account, root

**Tenant** (Khách hàng):
One client shop using Watchtower, with its own staff, schedules, settings and data. v1 has one tenant; every record carries its tenant so another can be added later (NFR-12).
_Avoid_: Customer account, organisation, site (a site would be a location within one tenant)

**Staff member** (Nhân viên):
A person who works shifts at the shop and holds a Staff account.
_Avoid_: Employee, worker, user

**Role**:
An account's access level: Superadmin, Administrator or Staff. Never the job someone does on a shift. That is a **Position**.
_Avoid_: Using "role" for position, even though the client does

**Active staff**:
Staff members whose account has not been deactivated. Every scheduling rule and view counts active staff only.
_Avoid_: Current staff, enabled staff

**Shift Lead access** (Phase 2):
What a staff member gets while they hold a published Phụ trách assignment: the roster of that assignment's time range (who works it, with phone numbers), recording arrivals, and recording early departures of 30 minutes or less. It comes from the assignment, not from the account, so it isn't a **Role**. A Shift Lead never sees pay.
_Avoid_: Manager role, supervisor account

**Evaluation** (Đánh giá, Phase 2):
The Administrator's own periodic assessment of a staff member's attitude, with a note, shown beside the patterns the system collects. Only the Administrator records or reads it; the system never suggests an outcome.
_Avoid_: Rating, review score, performance score

**Deactivate**:
To revoke a staff member's login while keeping all their records. Staff are never deleted.
_Avoid_: Delete, remove, archive

**Nickname** (Biệt danh):
A short name, unique among active staff, shown only where the full name doesn't fit, such as the calendar markers. Anywhere the full name fits, the full name is shown instead.
_Avoid_: Alias, display name, short name

### Shift structure

**Shift period** (Ca, CA 1–CA 5):
One of the five fixed blocks a day is divided into, from 07:00 to 23:00, labelled Ca 1 to Ca 5 on every screen. Staff register in shift periods, optionally with custom times inside a period. Assignments don't have to align with them. CA 5 is shown as 17:00–23:00, but worked in full it's paid until 24:00.
_Avoid_: Slot, time block, and a bare "shift" when the period is meant

**Week**:
Monday 00:00 to Sunday 23:59. The same span is the scheduling week, the bonus week and the pay period.
_Avoid_: Work week, roster week

**Week being scheduled**:
The upcoming week whose availability is registered, locked and assigned now. Earlier weeks are published and read-only.

**Position** (Vị trí):
The job a staff member does on an assignment, such as Pha chế or Thu Ngân – Online. A staff member holds one position per shift period. Headcount and experience are held at this level only.
_Avoid_: Role, job title, station

**Shift Lead** (Phụ trách):
The position that leads a shift, with a required sub-position, exactly one of Trong or Ngoài. Only staff whose shift-lead switch is on can hold it, and its hours are paid at the lead rate.
_Avoid_: Supervisor, manager, team lead, QC (an early note for this position, not a position of its own)

**Shift-lead switch**:
The setting on a staff account that lets the Administrator give that staff member the shift-lead position. While it's on, the account needs a lead rate.

**Sub-position** (Vị trí con):
The area within a position where the work is done, such as Pha chế - Matcha. Descriptive only.
_Avoid_: Child position, sub-role

**Attribute** (Thuộc tính):
Extra work done alongside a position, such as Phục vụ - Bưng bàn. Descriptive only.
_Avoid_: Tag, skill

**Position detail**:
The collective name for sub-positions and attributes.

**Mark** (Ký hiệu):
The short sign of a sub-position or attribute shown in a small badge on the top-right corner of a calendar marker, so the detail reads without opening the marker: 1–4 for Pha chế's stations, T and N for Phụ trách, B for Bưng bàn. Colour still identifies the position.
_Avoid_: Icon, badge, code

**Usual positions** (Vị trí thường đảm nhiệm):
The positions shown on a staff member's account, with no limit: every position with more than 50 published hours over the last 12 weeks, plus any the Administrator sets by hand. A position set by hand stays; one removed counts again from zero. They are also the staff member's experience, read by the out-of-experience flag and the calendar filters. Never the shift lead.
_Avoid_: Qualified positions (the term before PRD v1.10), experienced positions (a separate list until PRD v1.13), skills, certifications

**Staffing need**:
The headcount the Administrator wants for one position in one shift period on one date.
_Avoid_: Demand, requirement, quota

### Registration

**Registration** (Đăng ký):
A staff member's statement of which shift periods they can work in the week being scheduled. It records constraints and is not a commitment to work. The Administrator only sees the version the staff member last saved.
_Avoid_: Shift request, booking, sign-up

**Registration draft** (Nháp):
A staff member's unsaved changes to their registration. When the window closes, an unsaved draft is saved automatically.

**Custom times** (Giờ riêng):
A later start, an earlier end or both, set by a staff member on a registered period and always inside that period. It's a request that the Administrator answers by placing them by those times or the standard ones. A shift on custom times is non-standard.
_Avoid_: Custom shift (in code), adjusted period, flexible hours

**Day note** (Ghi chú):
An optional note a staff member adds to one day of their registration, shown to the Administrator beside them on the calendar. Not the owner's note or the schedule note.

**Registration window**:
Thursday 00:00 to Friday 13:00, when staff can change their registration for the following week.
_Avoid_: Submission period

**Lock**:
The moment the registration window closes and registrations become read-only. Assignment can only start after it.

**Registration order** (Thứ tự đăng ký):
The ranking of staff by when they first saved their registration for the week, which the Administrator uses to give priority to those who registered first. A later change keeps the place; a draft saved automatically at the lock takes the time of its last edit. Shown in the details of a marker registered and not yet placed, in the side panel and as the order of the Add list. Markers carry no time label since v1.21.
_Avoid_: Queue, sign-up order, submission time

**Counted as free**:
The state of a staff member who registered nothing for the week, who is then available for every period. This is different from registering every period explicitly.
_Avoid_: Unregistered (on its own), missing, default availability

**Contract expectation**:
At least 5 days of 8 hours in a week. A day with the whole of CA 5 counts as meeting the daily part. Registering below it raises a warning and never blocks anything.
_Avoid_: Minimum hours rule, quota

### Scheduling

**Weekly calendar** (Lịch tuần):
The one Administrator surface for seeing registrations, placing people and giving positions. It can be viewed by Day or Week.
_Avoid_: Availability screen, assignment screen (as separate surfaces)

**Assignment**:
A record that one staff member works one time range on one date, with one position, or none while the week is a draft. It is the unit for pay, coverage and lateness.
_Avoid_: Shift (for the record), booking, roster entry

**Place** (Xếp người):
To put a staff member into shift periods, before or without giving a position.

**Give a position** (Gán vị trí):
To set the position, and optionally its position details, on a placed assignment.

**Side panel** (Panel):
The panel for one staff member and one day, opened from a marker. Its ticked periods are the day that person will have after Save, and Save writes only the difference from what they held.
_Avoid_: Selected periods (for periods an action is applied to)

**Selected periods** (Ca đang chọn):
The periods highlighted in the side panel: the one whose marker opened it, plus any whose rows were selected there, ticked or not. A position chip selected in the panel gives them that position at once; other periods keep theirs. Selecting is separate from ticking.
_Avoid_: Context period (before v1.18)

**Selection tint**:
The background tint of a staff member's cells while their side panel is open: warm where they are placed when a placed marker was selected, cool where they registered and aren't placed when an unplaced one was.

**Folded marker** (+N):
A staff member registered for a period but placed in another period that day, shown in that period only inside a "+N" marker. Choosing them from its list brings the marker back while their side panel is open.

**Draft**:
The state of an assignment before its week is published. Staff can't see draft assignments.

**Publish** (Công bố):
The Administrator's explicit action that makes a week's assignments visible to staff. A week is published once; later changes take effect immediately.
_Avoid_: Release, finalise, send

**Publish gate**:
The check that blocks publishing while any active staff member has no assignment and no skip, or any assignment has no position.

**Schedule export** (Xuất lịch):
An image or PDF of a published week or day, drawn like the calendar with nicknames, position colours and marks, that the Administrator sends to the Shift Leads on Zalo. Times appear only where they differ from the standard period.
_Avoid_: Print view, report, download

**Owner's note** (Ghi chú riêng):
The Administrator's own note for a week, seen by no one else.
_Avoid_: Memo, comment

**Schedule note** (Ghi chú xếp lịch):
The Administrator's note for one day of the schedule, such as "A trains B". Published with the week; read by the staff working that day, on the shop schedule and in the export. An edit after publication applies at once.
_Avoid_: Day note (the staff member's note on their registration), announcement

**Shop schedule** (Lịch quán):
The published schedule of the whole shop as staff see it, laid out like the export, with each day's schedule note. The Administrator can turn it off.
_Avoid_: Roster (the Phase 2 Shift Lead view), team calendar

**Skip** (Bỏ qua tuần này):
The Administrator's deliberate decision to leave one active staff member unassigned for one week, with a reason from a fixed list.
_Avoid_: Exclude, exempt

**Out-of-availability**:
A flag on an assignment that covers time the staff member didn't register. It's a warning, never a block.

**Out-of-experience**:
A flag on an assignment to a position outside the staff member's usual positions. It's a warning, never a block. Giving the shift-lead position without the switch is blocked instead.
_Avoid_: Out-of-qualification (the term before PRD v1.10)

**Coverage** (Độ phủ):
How the people placed in a shift period compare with its staffing needs: filled, understaffed or overstaffed.
_Avoid_: Staffing level, fill rate

**Staffing section** (Phân công):
The section under the weekly calendar where the Administrator sets each position's headcount for every period and day, and sees how many staff already hold that position.
_Avoid_: Coverage by position (Độ phủ theo vị trí), the old tab name; day roster and Ai đăng ký, which were removed in PRD v1.9

**In range**:
Describes a staff member who, on a date in view, can work at least one period or holds an assignment. Only in-range staff appear on the calendar.

**Early departure**:
A staff member leaving before the end of their assignment. Departures of more than 30 minutes are recorded by shortening the assignment and giving the remaining time to a cover.

**Cover** (Người thay):
The staff member who takes over the rest of an early departure's assignment.
_Avoid_: Replacement shift, backup

**Swap**:
Two staff members exchanging assignments. They agree on Zalo and the Administrator records it in one action.

**My profile** (Hồ sơ của tôi):
A staff member's own page: their published assignments (read-only), pay estimate, recorded lateness and hours worked per position. It shows only their own data.
_Avoid_: My Schedule, My shifts, Ca của tôi (the names before PRD v1.10)

**Positions worked** (Vị trí đã làm):
The hours a staff member has worked in each position, from published assignments that have ended, over their whole history. Display only, never reset; the Administrator sees them on the staff account, the staff member on My profile.

### Lateness

**Arrival time**:
When a staff member actually started an assignment. In Phase 1 the Administrator records it by hand; when there's no entry, the staff member is on time.
_Avoid_: Check-in time, clock-in (until the time clock exists)

**Grace**:
The first 10 minutes after an assignment's start, during which arriving still counts as on time. An assignment with an agreed late start has none.
_Avoid_: Tolerance, buffer

**Agreed late start** (Xin đi trễ):
An assignment that starts later because the staff member asked to come in late and the Administrator agreed: placed by custom times that start later than the period, or moved later on the day and marked as an agreed late arrival. Lateness counts from the agreed start with no grace, so the late penalty and the deduction apply from minute 1.
_Avoid_: Excused lateness, late permission

**Late penalty**:
A flag recorded for an arrival from minute 11 onward that voids the week's bonus. It costs no money in itself.
_Avoid_: Fine, phạt tiền, deduction

**Deduction**:
Pay withheld for an arrival from minute 16 onward, equal to twice the minutes late at the staff member's rate. Phase 1 shows it in minutes only.
_Avoid_: Penalty, fine

**Anomaly**:
An arrival whose deduction would reach or exceed the assignment's length. It's held for the Administrator's review instead of being applied.
_Avoid_: Exception (reserved for the time clock), error

**No-show**:
An Administrator's ruling that a staff member didn't work an assignment at all, which counts it as zero hours.
_Avoid_: Absence, missed shift

**Exception**:
A time-clock event, such as a missing or failed clock-in, raised for review. Phase 3 only.

### Pay and bonus

**Assigned hours**:
The hours of a staff member's assignments, which pay and the 8-hour bonus test are computed from. Clocked time never changes them. The whole of CA 5 counts as 7 hours, because it's paid until 24:00.
_Avoid_: Worked hours, clocked hours, actual hours

**Rate**:
The hourly pay for an assignment: the staff member's lead rate when the position is the shift lead, their base rate otherwise. Positions carry no rate.
_Avoid_: Wage, salary

**Base rate**:
A staff member's hourly rate for every position except the shift lead. Every account has one.
_Avoid_: Confusing it with base pay, which includes hours paid at the lead rate

**Lead rate**:
A staff member's hourly rate for hours as shift lead. Required while their shift-lead switch is on, absent otherwise.

**Pay estimate**:
Phase 1's display of assigned hours × rate, with lead hours and base hours shown apart, labelled as before deductions and bonus. It isn't payroll.

**Pay period**:
One week, paid the following Monday. Nothing is calculated across two pay periods.
_Avoid_: Payroll cycle, month

**Base pay**:
Pay from assigned hours × rate. It's released at the weekly close without waiting on any review.

**Weekly bonus**:
100,000 VND for a week with at least 5 qualifying days and no late penalty on any day.
_Avoid_: Attendance bonus, incentive

**Qualifying day**:
A day with 8 or more assigned hours, or with the whole of CA 5. A CA 5 on custom times doesn't qualify a day by itself.

**Streak**:
A count of consecutive weeks in which the weekly bonus was earned. It resets to zero when a week misses the bonus or when a streak bonus pays out.

**Streak bonus**:
An extra 200,000 VND paid in the week a streak reaches four.

**Bonus potential**:
The system's calculated weekly bonus and streak result, shown to the Administrator as a proposal until they confirm it at the weekly close.
_Avoid_: Earned bonus (before confirmation)

**Pending**:
The bonus state of a week that holds an unresolved anomaly or exception: neither earned nor lost.

**Bonus hold**:
An open item, such as an anomaly or exception, that blocks confirming one staff member's bonus for one week.

**Weekly close**:
The Administrator's end-of-week step that releases base pay and confirms bonuses for all staff. Phase 2.
_Avoid_: Payroll run

**Special-rate date**:
A calendar date, such as a public holiday, whose work is paid at a multiplier.
_Avoid_: Overtime (the shop doesn't have overtime)

### Records and time clock

**Audit log** (Nhật ký):
The record of every change: who made it (a person, or System for usual positions the system learns), when, the old and new values, and a reason where one is required. With no approval workflow, it's the only evidence of why something changed.
_Avoid_: History, activity feed

**Time clock** (Chấm công):
Phase 3 clock-in from a rotating QR or 6-digit code plus a presence signal. Until then, lateness is recorded by hand.

**Presence signal**:
The second clock-in factor that proves a staff member is on the premises. The mechanism hasn't been chosen yet.
