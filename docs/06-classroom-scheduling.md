[← Course Scheduling](05-course-scheduling.md) · [Contents](README.md) · [Exam Scheduling →](07-exam-scheduling.md)

# Classroom Scheduling

**On this page**

- [Header list](#header-list)
- [Detail: Initialize tab](#detail-initialize-tab)
- [Detail: Course Pre-Schedule Analysis](#detail-course-pre-schedule-analysis)
- [Detail: Same Room Groups](#detail-same-room-groups)
- [Detail: Schedule tab](#detail-schedule-tab)
- [SIS push history](#sis-push-history)
- [How to allocate rooms](#how-to-allocate-rooms)

---

Classroom Schedules assigns a physical room to every timed course section, matching capacity, room type, features and location. It can also adjust a section's time to find a room. Menu: Schedulers > Classroom Schedules. Prerequisites: 1 Room Types, 2 Session Indicators, 3 Room Features, 4 Instructor Information, 6 Room Configuration, 7 Course Requirements, and core file B (Course Schedule Output) or a linked Course Schedule header.

The dev site has one header, "Spr 26-27" (Regular 2026 Spring, 08:00–22:30). It uses the "Any Campus" location lookup and the "CAP over Features" rule. It was published on 12-12-2026 and holds 156 sections, 1 unscheduled, across 247 rooms from the "ADU Room list" configuration.

![Classroom Schedules: header list](images/05_cls_list.jpg)

*Classroom Schedules: header list*

### Header list

Key columns: Schedule Name (required), Term, Exact Location (rooms must be in the section's own location), MAX Location Lookup (how far the search may widen, for example Any Campus), Feature & Capacity Rule (which wins when both can't be met), Start/End Time, Granularity, Min/1 Crd., Published, # CRS, # Unscheduled CRS, # RM, CRS Schedule Header, Status, Room Configuration Header, Course Requirement Header, and Event Booking Start/End Date.

Buttons: New, Edit, Delete, Save, Detail, Export, Cancel, Duplicate, and three audit buttons. A second row opens the overlapping-bookings check and the SIS push history.

### Detail: Initialize tab

| Sub-tab | Purpose |
| --- | --- |
| Initialize Rooms | Rooms copied from the chosen Room Configuration Header (247 on the dev site): code, campus, building, floor, section, type, capacity and up to four features. Buttons: Batch Update/Clear, Available Room (free rooms by day, type, capacity and time), Batch Room Schedule, Room Schedule, Location Schedule, audits, Reset Room Schedule. Required: Code, Type, Capacity. |
| Initialize Courses | Sections to place. Load them from the linked CRS Schedule with **Sync**, or import a data file with **Browse > Import Courses**. Pick a Course Requirement Header and **Refresh** to apply room-type, capacity and feature rules. **Export Course Requirement** saves the current settings as a new Course Requirement Header. Required: Section, Course Code, Session Indicator, Room Type, Capacity. |
| Instructors | Instructor timetables for checking clashes |

![Initialize > Initialize Rooms](images/05_cls_init_rooms.jpg)

*Initialize > Initialize Rooms*

![Initialize > Initialize Courses](images/05_cls_init_courses.jpg)

*Initialize > Initialize Courses*

### Detail: Course Pre-Schedule Analysis

Lists sections that cannot be placed before you run the scheduler, in three sub-tabs: **No Room CAP/Type Match**, **No Room Type Match** and **No Room Feature Match**. Edit the section's capacity, type or features, or open the available-rooms pop-up and **Assign To Selected Room**. **Refresh** re-runs the analysis. The dev header shows 0 problems.

![Course Pre-Schedule Analysis](images/05_cls_preanalysis.jpg)

*Course Pre-Schedule Analysis*

### Detail: Same Room Groups

Groups of sections that must share one room, such as a lecture and its lab. Add a group with **New**, then use **Detail** to add sections. **Resolve No Cap Match** aligns the group's capacities so a single room fits. The dev site has one group, "0005".

![Same Room Groups](images/05_cls_samerooms.jpg)

*Same Room Groups*

### Detail: Schedule tab

| Button | What it does |
| --- | --- |
| Auto Schedule | Places every unassigned section in a room |
| Schedule Selected / Force Schedule / Manual Schedule | Place ticked sections. Manual opens a pop-up where you change the time (symmetric or not) and choose one or several rooms. |
| Available Room | Search free rooms by day, type, capacity and time |
| Instructor / Location / Course / Classroom Schedule | Printable timetables by instructor, building, course or room |
| Reset Course Room / Reset Schedule | Remove rooms from ticked sections, or from the whole header |
| Export to Excel / Export Grid to Excel | Download results |
| Update SIS / Update SIS By Selected Crs | Push rooms to PeopleSoft. Selected-section pushes only work through the API integration and only for the header last pushed. |
| Advance Search | Filter by Campus, Career, Faculty, Department, Course Code, Room Type, session indicator, capacity and teaching hours |
| Actions menu | Overlapping bookings check and other tools |

![Schedule tab](images/05_cls_schedule.jpg)

*Schedule tab*

The header shows "Unassigned Courses" (1 on the dev site). The page code also includes an AI assistant hook that can export the schedule as JSON with a prompt. It was not used for this guide.

### SIS push history

Each push to SIS is logged with its status (In Progress, Failed, Success, Rejected). For a push stuck in an unclear state, a Central Registrar can **Refresh History** or **Apply Reconciliation** to mark it Success, Failed, Rejected or In Progress, with a reconciliation note.

### How to allocate rooms

1. Make sure the Course Schedule is complete and locked, and that Room Configuration and Course Requirements exist for the term.
2. Click **New**, enter Schedule Name, Term, location and capacity rules and times, and **Save**.
3. Open **Detail > Initialize**. On Initialize Rooms pick the Room Configuration Header. On Initialize Courses choose the CRS Schedule and **Sync**, then choose the Course Requirement Header and **Refresh**.
4. Clear every item in **Course Pre-Schedule Analysis**.
5. Set up **Same Room Groups** where needed.
6. On **Schedule** run **Auto Schedule**, then place leftovers manually or with Available Room.
7. Check the timetables and the overlapping-bookings report, then **Update SIS**.

---

[← Course Scheduling](05-course-scheduling.md) · [Contents](README.md) · [Exam Scheduling →](07-exam-scheduling.md)
