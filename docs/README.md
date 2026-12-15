# UniversiTools Scheduler – User and technical guide

*Written 15 Dec 2026 from a read-only walkthrough of the development site (schedulerdev.adu.ac.ae) and the page code. No data was changed.*

UniversiTools Scheduler v6.1.0 (White Mountain Technologies) is ADU's timetabling suite: course-section forecasting, course scheduling, room allocation, exam timetabling, event booking and Ramadan-style compressed timetables.

## Contents

| # | Page | Sections |
| --- | --- | --- |
| 1 | [Overview and navigation](01-overview.md) | [Screen layout](01-overview.md#screen-layout), [Menu map](01-overview.md#menu-map), [How every list screen works](01-overview.md#how-every-list-screen-works) |
| 2 | [Glossary](02-glossary.md) |  |
| 3 | [End-to-end order of work](03-workflow-order.md) |  |
| 4 | [Course Section Forecast (Forecasting & Instructor Assignment)](04-course-section-forecast.md) | [Header list columns](04-course-section-forecast.md#header-list-columns), [Detail tab 1: Forecasted Course Section Count](04-course-section-forecast.md#detail-tab-1-forecasted-course-section-count), [Detail tab 2: Instructor Distribution](04-course-section-forecast.md#detail-tab-2-instructor-distribution), [How to build a forecast](04-course-section-forecast.md#how-to-build-a-forecast) |
| 5 | [Course Scheduling](05-course-scheduling.md) | [Header list](05-course-scheduling.md#header-list), [Detail: Initialize tab](05-course-scheduling.md#detail-initialize-tab), [Detail: grouping tabs](05-course-scheduling.md#detail-grouping-tabs), [Detail: Schedule tab](05-course-scheduling.md#detail-schedule-tab), [How to produce a course schedule](05-course-scheduling.md#how-to-produce-a-course-schedule) |
| 6 | [Classroom Scheduling](06-classroom-scheduling.md) | [Header list](06-classroom-scheduling.md#header-list), [Detail: Initialize tab](06-classroom-scheduling.md#detail-initialize-tab), [Detail: Course Pre-Schedule Analysis](06-classroom-scheduling.md#detail-course-pre-schedule-analysis), [Detail: Same Room Groups](06-classroom-scheduling.md#detail-same-room-groups), [Detail: Schedule tab](06-classroom-scheduling.md#detail-schedule-tab), [SIS push history](06-classroom-scheduling.md#sis-push-history), [How to allocate rooms](06-classroom-scheduling.md#how-to-allocate-rooms) |
| 7 | [Exam Scheduling](07-exam-scheduling.md) | [Header list](07-exam-scheduling.md#header-list), [Detail tabs](07-exam-scheduling.md#detail-tabs), [Roles in proctoring](07-exam-scheduling.md#roles-in-proctoring), [How to build an exam timetable](07-exam-scheduling.md#how-to-build-an-exam-timetable) |
| 8 | [Common Time Locator](08-common-time-locator.md) | [Header list](08-common-time-locator.md#header-list), [Detail screen](08-common-time-locator.md#detail-screen), [How to move a class or add a makeup session](08-common-time-locator.md#how-to-move-a-class-or-add-a-makeup-session) |
| 9 | [Event Booking](09-event-booking.md) | [Header list](09-event-booking.md#header-list), [Detail: Rooms and Events tabs](09-event-booking.md#detail-rooms-and-events-tabs), [How to book a room for an event](09-event-booking.md#how-to-book-a-room-for-an-event) |
| 10 | [Compressed Schedule](10-compressed-schedule.md) | [Header list](10-compressed-schedule.md#header-list), [Detail tabs](10-compressed-schedule.md#detail-tabs), [Compression settings](10-compressed-schedule.md#compression-settings), [How to build a Ramadan timetable](10-compressed-schedule.md#how-to-build-a-ramadan-timetable) |
| 11 | [Workflow](11-workflow.md) |  |
| 12 | [Administrative prerequisites (1–24)](12-administrative.md) | [1. Room Type](12-administrative.md#1-room-type), [2. Session Indicator](12-administrative.md#2-session-indicator), [3. Room Feature](12-administrative.md#3-room-feature), [4. Instructor Info Config. Hdr.](12-administrative.md#4-instructor-info-config-hdr), [5. Faculty](12-administrative.md#5-faculty), [6. Room Configuration Header](12-administrative.md#6-room-configuration-header), [7. Course Requirement Header](12-administrative.md#7-course-requirement-header), [8. Exam Schedule Course Configuration Header](12-administrative.md#8-exam-schedule-course-configuration-header), [9. Students](12-administrative.md#9-students), [10. Days](12-administrative.md#10-days), [11. Parameters](12-administrative.md#11-parameters), [12. Event Type](12-administrative.md#12-event-type), [13. Email Template](12-administrative.md#13-email-template), [14. Terms](12-administrative.md#14-terms), [15. Campus](12-administrative.md#15-campus), [16. Section](12-administrative.md#16-section), [17. Course](12-administrative.md#17-course), [18. Departments and Programs](12-administrative.md#18-departments-and-programs), [19. Elective Pools](12-administrative.md#19-elective-pools), [20. Study Plan](12-administrative.md#20-study-plan), [21. Registration History](12-administrative.md#21-registration-history), [22. Proctor Info. Config. Hdr.](12-administrative.md#22-proctor-info-config-hdr), [23. Career](12-administrative.md#23-career), [24. Setup](12-administrative.md#24-setup), [How to load or refresh a prerequisite](12-administrative.md#how-to-load-or-refresh-a-prerequisite) |
| 13 | [Security: profiles, users and login history](13-security.md) | [How to give a new staff member access](13-security.md#how-to-give-a-new-staff-member-access) |
| 14 | [Reporting and Dashboard](14-reporting-dashboard.md) | [Dashboard](14-reporting-dashboard.md#dashboard) |
| 15 | [Technical notes from the page code](15-technical-notes.md) | [How the pages are built](15-technical-notes.md#how-the-pages-are-built), [Key server methods by module](15-technical-notes.md#key-server-methods-by-module), [Integrations](15-technical-notes.md#integrations), [Issues seen on the dev site](15-technical-notes.md#issues-seen-on-the-dev-site) |

## Quick links by task

| I want to… | Go to |
| --- | --- |
| Understand the screens and buttons | [Overview and navigation](01-overview.md) |
| Look up a term like DTG, STG or BTB | [Glossary](02-glossary.md) |
| Know which module comes first | [End-to-end order of work](03-workflow-order.md) |
| Build a forecast and assign instructors | [Course Section Forecast](04-course-section-forecast.md#how-to-build-a-forecast) |
| Produce a course timetable | [Course Scheduling](05-course-scheduling.md#how-to-produce-a-course-schedule) |
| Allocate rooms | [Classroom Scheduling](06-classroom-scheduling.md#how-to-allocate-rooms) |
| Build an exam timetable | [Exam Scheduling](07-exam-scheduling.md#how-to-build-an-exam-timetable) |
| Move a class or add a makeup session | [Common Time Locator](08-common-time-locator.md#how-to-move-a-class-or-add-a-makeup-session) |
| Book a room for an event | [Event Booking](09-event-booking.md#how-to-book-a-room-for-an-event) |
| Build a Ramadan timetable | [Compressed Schedule](10-compressed-schedule.md#how-to-build-a-ramadan-timetable) |
| Load or refresh reference data | [Administrative prerequisites](12-administrative.md#how-to-load-or-refresh-a-prerequisite) |
| Give a new staff member access | [Security](13-security.md#how-to-give-a-new-staff-member-access) |
| See known dev-site issues | [Technical notes](15-technical-notes.md#issues-seen-on-the-dev-site) |

## Searching

- **On GitHub:** press `/` or use the repository search box; GitHub indexes every page here.
- **As a website:** this folder is ready for MkDocs Material, which adds a search bar, a sidebar and per-page outlines. See [Publishing as a website](#publishing-as-a-website).

## Publishing as a website

1. Push this folder to a GitHub repository.
2. In the repository, go to **Settings > Pages** and set **Source** to **GitHub Actions**.
3. Push to `main`. The included workflow (`.github/workflows/docs.yml`) builds the site and publishes it.

To preview locally: `pip install "mkdocs<2" mkdocs-material` then `mkdocs serve` and open http://127.0.0.1:8000.
