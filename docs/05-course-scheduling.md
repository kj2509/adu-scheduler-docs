[← Course Section Forecast (Forecasting & Instructor Assignment)](04-course-section-forecast.md) · [Contents](README.md) · [Classroom Scheduling →](06-classroom-scheduling.md)

# Course Scheduling

**On this page**

- [Header list](#header-list)
- [Detail: Initialize tab](#detail-initialize-tab)
- [Detail: grouping tabs](#detail-grouping-tabs)
- [Detail: Schedule tab](#detail-schedule-tab)
- [How to produce a course schedule](#how-to-produce-a-course-schedule)

---

Course Schedule gives every course section (CRS) a day and time that fits instructor availability, teaching preferences, time constraints and grouping rules. Rooms are assigned later, in Classroom Scheduling. Menu: Schedulers > Course Schedule. Prerequisites: 2 Session Indicators, 4 Instructor Information, 5 Faculty, and core file A (Course Sections & Instructors), or a posted Course Section Forecast.

The dev site has one header, "Spr 26-27" (Regular 2026 Spring). It runs from 08:00 to 22:45 in 5-minute steps, at 60 minutes per credit. It holds 696 sections and 298 instructors, of which 540 sections are still unscheduled, plus 2 different-time groups and 4 same-time groups. It is linked to forecast "Spring 26-27 2603" and has status "CRN Detail Imported".

![Course Schedule: header list and toolbar](images/04_crs_list.jpg)

*Course Schedule: header list and toolbar*

![Header list scrolled right: counts, links and status](images/04_crs_list_right.jpg)

*Header list scrolled right: counts, links and status*

### Header list

Key columns: Schedule Name (required), Term, Start/End Time of the teaching day, Granularity (slot size in minutes), Min/1 Crd. (minutes per credit), Max # Students per session, Max # CRS per Day per Instructor, Normalized, Apply LTE, LS/ES Count, Locked, section and instructor counts, Instructor Info, Crs Forecast Hdr Name, Status and Visible To Instructors. The page code does not explain Normalized, Apply LTE or LS/ES Count; check the screen's online help before changing them.

| Button | What it does |
| --- | --- |
| New / Edit / Save / Delete / Cancel | Maintain schedule headers (Central Registrar only) |
| Detail | Opens the scheduling workspace for the selected header |
| Duplicate | Copies a header and its setup to start a new version |
| Link To Crs Forecast | Links the header to a posted forecast. Refused if the header already has sections. |
| Generate DTG / STG from Forecast | Opens an analysis that proposes Different-Time and Same-Time groups from forecast data. You review and apply selected groups. Blocked when locked. |
| Sync. DTG & STM | Synchronises the different-time and same-time groups with their source |
| Reset DTG / Reset STM / Reset DTG & STM | Deletes the groups and unschedules their sections, after a confirmation |
| Blocked Sessions | Marks time slots no section may use (for example, university hours) |
| Schedule Summary | Heat map and radar charts of sections and students per time slot and campus |
| Lock / Unlock | A locked header and its details cannot be changed |
| Audit buttons | Show who changed or deleted header data, and when |
| Run History | Lists auto-schedule runs. "Unlock Resources" releases resources a failed run left locked. |

### Detail: Initialize tab

| Sub-tab | Purpose |
| --- | --- |
| Instructors | The 636 instructors from the linked Instructor Info header, with Max Load, % Load, teaching hours (actual, scheduled, unscheduled), campuses, pass time and max sections per day. Buttons: Teaching Pref (available and unavailable slots), Time Const., Batch Update, Batch Clear, Available Instructor, Instructor Schedule, audits, Export. |
| CRS | The sections to schedule. Load them with **Browse > Import** from the downloadable template, or with **Sync** from the linked forecast. Each row has course, section, session indicator, campus, career, instructor, teaching hours, students, dates and constraints. Buttons: Time Const., Secondary inst., Batch Course Section (generate sections for many courses), Batch Update, Crs Blocked Sessions, Course Sections By Course. Required: Code, Section, Session Indicator, Instructor. |
| Courses Excluded from Scheduling Rules | Courses exempt from the general rules, imported or added by hand |
| Course Summary | Read-only counts of sections and students per course and campus (125 courses and 21,766 students on the dev site), with Export |
| Campus Parameter | Maximum students per session for each campus |

![Initialize > Instructors](images/04_crs_init_instructors.jpg)

*Initialize > Instructors*

![Initialize > CRS (course sections)](images/04_crs_init_crs.jpg)

*Initialize > CRS (course sections)*

![Initialize > Courses Excluded from Scheduling Rules](images/04_crs_init_excluded.jpg)

*Initialize > Courses Excluded from Scheduling Rules*

![Initialize > Course Summary](images/04_crs_init_summary.jpg)

*Initialize > Course Summary*

![Initialize > Campus Parameter](images/04_crs_init_campus.jpg)

*Initialize > Campus Parameter*

### Detail: grouping tabs

- **CRS Different Time Grouping (DTG)** holds sections that must not overlap, such as courses taken by the same student cohort. The dev site has "Batch 1" (FNT) and "Batch 2" (ACC200/201). Use **New**, then **Detail** to add sections from the unscheduled list.
- **CRS Same Time Grouping (STG)** holds sections that must run at the same time, optionally in the same room ("Is Same Room"). There are four on the dev site, for example ACC200 VC 1 and MSL502/SDT523.

Deleting a group header resets the schedules of its sections.

![CRS Different Time Grouping](images/04_crs_dtg.jpg)

*CRS Different Time Grouping*

![CRS Same Time Grouping](images/04_crs_stg.jpg)

*CRS Same Time Grouping*

### Detail: Schedule tab

The header bar shows the unscheduled count (540). Main buttons:

| Button | What it does |
| --- | --- |
| Auto Schedule | Runs the scheduling engine for all unscheduled sections |
| Schedule Selected / Force Schedule | Schedules only ticked sections. Force relaxes some rules. |
| Manual Schedule | Pick slots on a grid. The number of slots must match the section's credits. Not allowed for STG members. |
| Time Const. / Reset Time Const. | Set or clear per-section rules: sessions per period, free time between periods, daily durations, time range, excluded days |
| Update Instructor | Lists instructors free at the section's time and swaps the instructor |
| Blocked Sessions / Crs Blocked Sessions / Teaching Pref. | Open the same slot editors as in Initialize |
| Instructor Schedule / Course Schedule / Schedule Summary | Printable timetables and summaries |
| Reset CRS Sched. / Reset Sched. | Unschedule the ticked sections, or the whole header |
| Export to Excel / Export Grid to Excel | Download results |
| Update SIS | Pushes the schedule to the student information system (PeopleSoft). Tick Send Email Notification to email instructors. |
| Advance Search | Filter by Campus, Career, Faculty, Department, Course Code, session indicator and teaching hours |

![Schedule tab](images/04_crs_schedule.jpg)

*Schedule tab*

### How to produce a course schedule

1. Click **New**, enter Schedule Name, Term, the teaching-day times, granularity and limits, choose the Instructor Info header, and **Save**.
2. Use **Link To Crs Forecast** to attach a posted forecast, or plan to import core file A.
3. Open **Detail > Initialize**. Check Instructors, then load sections on CRS with **Sync** or **Import**. Add exclusions and campus limits if needed.
4. Set **Blocked Sessions**, instructor **Teaching Pref**, and any section **Time Const.**
5. Build DTG and STG groups by hand or with **Generate DTG/STG from Forecast**, and apply the proposals you agree with.
6. On **Schedule**, run **Auto Schedule**. Fix leftovers with Schedule Selected, Manual Schedule or Update Instructor.
7. Review **Schedule Summary** and the timetables, then **Lock** the header.
8. Use **Update SIS** to publish to PeopleSoft, then continue to Classroom Scheduling for rooms.

---

[← Course Section Forecast (Forecasting & Instructor Assignment)](04-course-section-forecast.md) · [Contents](README.md) · [Classroom Scheduling →](06-classroom-scheduling.md)
