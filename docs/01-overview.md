[Contents](README.md) · [Glossary →](02-glossary.md)

# Overview and navigation

**On this page**

- [Screen layout](#screen-layout)
- [Menu map](#menu-map)
- [How every list screen works](#how-every-list-screen-works)

---

UniversiTools Scheduler v6.1.0 (White Mountain Technologies) is ADU's timetabling suite. It covers course-section forecasting, course scheduling, room allocation, exam timetabling, event booking and Ramadan-style compressed timetables. This guide was written from a read-only walkthrough of the development site (schedulerdev.adu.ac.ae) on 15 Dec 2026, signed in with the Super Admin profile, plus a reading of each screen's page code. No record was added, edited, posted or deleted while writing it.

### Screen layout

| Area | What it holds |
| --- | --- |
| Top bar | Help (online help for the current screen), Home, Dashboard, Logout, and the signed-in user and profile |
| Left menu | Schedulers, Security, Administrative, Reporting, Workflow. Hover a group to see its pages. |
| Home page | One card per scheduling module, listing the numbered prerequisite files it needs, plus the Administrative Prerequisites and Core Scheduling Files panels |
| Footer | Version number and support address (info@UniversiTools.com) |

![Home page: module cards and top bar](images/00_home_top.jpg)

*Home page: module cards and top bar*

The home page shows 7 scheduling modules, 15 admin prerequisites and 3 core files. Numbers on the chips (1 Room Types, 2 Session Indicators, and so on) match the numbered pages under Administrative. Letters A, B and C are the core files: A = Course Sections & Instructors, B = Course Schedule Output, C = Student Registrations.

![Home page: Administrative Prerequisites and Core Scheduling Files panels](images/00_home_bottom.jpg)

*Home page: Administrative Prerequisites and Core Scheduling Files panels*

### Menu map

| Menu | Pages |
| --- | --- |
| Schedulers | Course Section Forecast, Course Schedule, Classroom Schedules, Exam Schedules, Common Time Locator, Event Booking, Compressed Schedule |
| Security | Profiling, Users, User Login History |
| Administrative | 1 Room Type, 2 Session Indicator, 3 Room Feature, 4 Instructor Info, 5 Faculty, 6 Room Configuration, 7 Course Requirement, 8 Exam Schedule Course Configuration, 9 Students, 10 Days, 11 Parameters, 12 Event Type, 13 Email Template, 14 Terms, 15 Campus, 16 Section, 17 Course, 18 Departments & Programs, 19 Elective Pools, 20 Study Plan, 21 Registration History, 22 Proctor Info, 23 Career, 24 Setup |
| Reporting | Classroom Schedule Analysis, Course Enrollment List, Exam Schedule By Course, Student Course Schedule |
| Workflow | Workflow |

### How every list screen works

Almost every screen uses the same pattern, so these steps apply throughout the guide.

1. Open the page from the left menu. A "Processing..." overlay shows while data loads.
2. Narrow the grid with the filter row under the column headers. Text boxes do a "contains" search; drop-downs filter on an exact value.
3. Click a row to select it. Double-clicking a header row usually opens its Detail view.
4. **Add** inserts a blank editable row, **Edit** makes the selected row editable, **Save** sends all changed rows to the server, **Cancel** reloads the list and drops unsaved edits, and **Delete** asks for confirmation before removing the selected row.
5. **Detail** opens a full-screen pop-up with tabs for that header's working screens. Close it with the X at the top right.
6. Use the pager at the bottom to change pages and rows per page.

Many actions are role-checked in the page code. Add, Edit, Save, Post and Lock on scheduling headers are limited to the **Central Registrar** role; Department Chairs can only act on courses in their authorised departments and careers.

---

[Contents](README.md) · [Glossary →](02-glossary.md)
