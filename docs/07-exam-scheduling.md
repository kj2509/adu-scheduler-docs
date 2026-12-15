[← Classroom Scheduling](06-classroom-scheduling.md) · [Contents](README.md) · [Common Time Locator →](08-common-time-locator.md)

# Exam Scheduling

**On this page**

- [Header list](#header-list)
- [Detail tabs](#detail-tabs)
- [Roles in proctoring](#roles-in-proctoring)
- [How to build an exam timetable](#how-to-build-an-exam-timetable)

---

Exam Schedules builds a mid-term or final exam timetable with no student clashes. It puts courses into sessions, limits back-to-back (BTB) exams, seats students in rooms seat by seat, and assigns proctors. Menu: Schedulers > Exam Schedules. Prerequisites: 1 Room Types, 3 Room Features, 6 Room Configuration, 8 Exam Course Configuration, 9 Student Names, 22 Proctor Info, and core file C (Student Registrations).

The dev site has two final-exam headers. "Rahaf - Spring" is for Regular 2025-Spring. "Fall 26-27 2601 FE" is for Regular 2026-Fall, with 2,500 students per session, 4 sessions a day, 10 exam days, and term sessions FAL and T-B. That header holds 505 courses and 10,156 students (38,680 registrations) in 40 sessions. Of its 1,499 course rows, 1,358 are seated and 141 unseated.

![Exam Schedules: header list](images/06_exam_list.jpg)

*Exam Schedules: header list*

### Header list

Key columns: Schedule Name, Term, Exam Type (FINAL or MID), Event HDR (the Event Booking header that reserves the rooms), Max # St. per Session, # Sessions per Day, # Exam Days, One Exam per Student per Day, No Room Sharing, Seated By CRS, Only For CTL, # Students per Proctor, proctor location checks (Zone, SubZone, Block, Wing), Proctor Hdr, Term Sessions, Published, result counts (students with 2 or 3 exams a day, unseated courses) and Status. Required: Schedule Name, Max # Per Session, # Of Sessions Per Day.

Buttons: New, Edit, Delete, Save, Detail, Export, Cancel, **Term Sessions** (which term sessions the exam covers), **Duplicate**, **Schedule Summary** (analysis report), audit buttons and SIS push history.

### Detail tabs

| Tab | Sub-tab or area | Purpose |
| --- | --- | --- |
| Initialize | CR Section Config | Which sections sit together ("Same Time" key), from an Exam Sched Course Config or **Import from SIS**. Required: Code, Section, Campus, Same Time. |
| Initialize | Student x Course Sections | Student registrations, by template import or **Import from SIS**. Shows students per course and the session it landed in. |
| Initialize | Rooms | Exam rooms from a Room Configuration Header, with Exam CAP, rows, columns and proctor ratio. Tools: Seats Layout, Seat By Session, Room Session Usage Report, batch layout resets and audits. |
| Initialize | Student Registration | Look up one student's or one course's exam: date, time, room, row and column |
| Schedule | Course X Session | **Run Schedule** assigns each course to a session. **Move** shifts a course and shows the impact. Also Export, Send Exam Schedule By Mail, Push Exam Schedule to SIS, Reset Course Schedule, Delete Course, Reset Sched. and Audit. |
| Schedule | Session Summary | One row per session: courses, students, date and times. Editing a session's date or time resets seating for every course in it. |
| BTB |  | Arranges sessions into days so few students sit 2, 3 or 4 exams in one day. **Run BTB** and **Refresh BTB** recalculate. **Move Session**, **Delete Session**, **Delete Day** and **Set Order** rearrange days. Set the first session's start date and time, session length (default 2 hours), break (default 30 minutes) and excluded weekdays, then **Save** to stamp dates on all sessions. |
| Seating |  | **Run Seating Process** seats every student by room layout. Also Seat Selected, Manual Seating, Reset Seating, Copy Course Preferences, Batch Update/Clear, Export, and Push Exam Schedule (or Selected Exams) to SIS. |
| Proctoring | Config | Students per Proctor (25 on dev), Minimum Proctors per Room (1), Proctor Header, Location Scope, Strict Roving Rotation, Latest Exam End Time and Working Days. A role-responsibility panel explains who does what. |
| Proctoring | Proctor Line-up | **Initialize or Reset** builds the list of room-sessions needing proctors |
| Proctoring | Proctor Distribution | Initialize/Reset, Automatic Distribution, Validate Distribution, manual assignment, Notify Proctors by Email, and Submit/Unsubmit and Post/Un-Post |
| Proctoring | Requests | Proctor swap and extra-proctor requests between two dates, filtered by status and type. Accept or reject with a comment. |

![Initialize > CR Section Config](images/06_exam_init_crconfig.jpg)

*Initialize > CR Section Config*

![Initialize > Student x Course Sections](images/06_exam_init_studcourse.jpg)

*Initialize > Student x Course Sections*

![Initialize > Rooms](images/06_exam_init_rooms.jpg)

*Initialize > Rooms*

![Initialize > Student Registration](images/06_exam_init_studreg.jpg)

*Initialize > Student Registration*

![Schedule > Course X Session](images/06_exam_schedule.jpg)

*Schedule > Course X Session*

![Schedule > Session Summary](images/06_exam_session_summary.jpg)

*Schedule > Session Summary*

![BTB tab](images/06_exam_btb.jpg)

*BTB tab*

![Seating tab](images/06_exam_seating.jpg)

*Seating tab*

![Proctoring > Config](images/06_exam_proctor_config.jpg)

*Proctoring > Config*

![Proctoring > Proctor Line-up](images/06_exam_proctor_lineup.jpg)

*Proctoring > Proctor Line-up*

On the dev header the Proctor Header is not set yet. Proctor Distribution therefore shows "Please configure the proctor settings first" and Requests shows an error until Config is saved.

![Proctoring > Proctor Distribution (error until Config is saved)](images/06_exam_proctor_dist.jpg)

*Proctoring > Proctor Distribution (error until Config is saved)*

![Proctoring > Requests](images/06_exam_proctor_requests.jpg)

*Proctoring > Requests*

### Roles in proctoring

The Central Registrar configures the rules and generates the first distribution. Department users then assign or unassign proctors on WIP sessions within their access and raise requests. The distribution moves from WIP to Submitted to Posted, and each step can be reversed (Unsubmit, Un-Post).

### How to build an exam timetable

1. Click **New** and set Schedule Name, Term, Exam Type, the Event Booking header, the session limits and options. **Save**, then set **Term Sessions**.
2. Open **Detail > Initialize**. Load CR Section Config and Student x Course Sections (both can **Import from SIS**), then choose the Room Configuration Header on Rooms and check layouts.
3. On **Schedule > Course X Session** click **Run Schedule**, then review **Session Summary**.
4. On **BTB** click **Run BTB**, adjust days, enter the first session's date and time and durations, and **Save**.
5. On **Seating** click **Run Seating Process**. Fix unseated courses with Seat Selected or Manual Seating.
6. On **Proctoring** save Config, then **Initialize** the line-up, run **Automatic Distribution**, **Validate**, and **Submit**, then **Post**. **Notify Proctors by Email** when done.
7. **Push Exam Schedule to SIS** and **Send Exam Schedule By Mail** to students.

---

[← Classroom Scheduling](06-classroom-scheduling.md) · [Contents](README.md) · [Common Time Locator →](08-common-time-locator.md)
