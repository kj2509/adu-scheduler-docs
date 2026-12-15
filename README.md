# UniversiTools Scheduler – User and technical guide

*Written 15 Dec 2026 from a read-only walkthrough of the development site (schedulerdev.adu.ac.ae) and the page code. No data was changed.*

UniversiTools Scheduler v6.1.0 (White Mountain Technologies) is ADU's timetabling suite: course-section forecasting, course scheduling, room allocation, exam timetabling, event booking and Ramadan-style compressed timetables.

## Contents

| # | Page | Sections |
| --- | --- | --- |
| 1 | [Overview and navigation](docs/01-overview.md) | [Screen layout](docs/01-overview.md#screen-layout), [Menu map](docs/01-overview.md#menu-map), [How every list screen works](docs/01-overview.md#how-every-list-screen-works) |
| 2 | [Glossary](docs/02-glossary.md) |  |
| 3 | [End-to-end order of work](docs/03-workflow-order.md) |  |
| 4 | [Course Section Forecast (Forecasting & Instructor Assignment)](docs/04-course-section-forecast.md) | [Header list columns](docs/04-course-section-forecast.md#header-list-columns), [Detail tab 1: Forecasted Course Section Count](docs/04-course-section-forecast.md#detail-tab-1-forecasted-course-section-count), [Detail tab 2: Instructor Distribution](docs/04-course-section-forecast.md#detail-tab-2-instructor-distribution), [How to build a forecast](docs/04-course-section-forecast.md#how-to-build-a-forecast) |
| 5 | [Course Scheduling](docs/05-course-scheduling.md) | [Header list](docs/05-course-scheduling.md#header-list), [Detail: Initialize tab](docs/05-course-scheduling.md#detail-initialize-tab), [Detail: grouping tabs](docs/05-course-scheduling.md#detail-grouping-tabs), [Detail: Schedule tab](docs/05-course-scheduling.md#detail-schedule-tab), [How to produce a course schedule](docs/05-course-scheduling.md#how-to-produce-a-course-schedule) |
| 6 | [Classroom Scheduling](docs/06-classroom-scheduling.md) | [Header list](docs/06-classroom-scheduling.md#header-list), [Detail: Initialize tab](docs/06-classroom-scheduling.md#detail-initialize-tab), [Detail: Course Pre-Schedule Analysis](docs/06-classroom-scheduling.md#detail-course-pre-schedule-analysis), [Detail: Same Room Groups](docs/06-classroom-scheduling.md#detail-same-room-groups), [Detail: Schedule tab](docs/06-classroom-scheduling.md#detail-schedule-tab), [SIS push history](docs/06-classroom-scheduling.md#sis-push-history), [How to allocate rooms](docs/06-classroom-scheduling.md#how-to-allocate-rooms) |
| 7 | [Exam Scheduling](docs/07-exam-scheduling.md) | [Header list](docs/07-exam-scheduling.md#header-list), [Detail tabs](docs/07-exam-scheduling.md#detail-tabs), [Roles in proctoring](docs/07-exam-scheduling.md#roles-in-proctoring), [How to build an exam timetable](docs/07-exam-scheduling.md#how-to-build-an-exam-timetable) |
| 8 | [Common Time Locator](docs/08-common-time-locator.md) | [Header list](docs/08-common-time-locator.md#header-list), [Detail screen](docs/08-common-time-locator.md#detail-screen), [How to move a class or add a makeup session](docs/08-common-time-locator.md#how-to-move-a-class-or-add-a-makeup-session) |
| 9 | [Event Booking](docs/09-event-booking.md) | [Header list](docs/09-event-booking.md#header-list), [Detail: Rooms and Events tabs](docs/09-event-booking.md#detail-rooms-and-events-tabs), [How to book a room for an event](docs/09-event-booking.md#how-to-book-a-room-for-an-event) |
| 10 | [Compressed Schedule](docs/10-compressed-schedule.md) | [Header list](docs/10-compressed-schedule.md#header-list), [Detail tabs](docs/10-compressed-schedule.md#detail-tabs), [Compression settings](docs/10-compressed-schedule.md#compression-settings), [How to build a Ramadan timetable](docs/10-compressed-schedule.md#how-to-build-a-ramadan-timetable) |
| 11 | [Workflow](docs/11-workflow.md) |  |
| 12 | [Administrative prerequisites (1–24)](docs/12-administrative.md) | [1. Room Type](docs/12-administrative.md#1-room-type), [2. Session Indicator](docs/12-administrative.md#2-session-indicator), [3. Room Feature](docs/12-administrative.md#3-room-feature), [4. Instructor Info Config. Hdr.](docs/12-administrative.md#4-instructor-info-config-hdr), [5. Faculty](docs/12-administrative.md#5-faculty), [6. Room Configuration Header](docs/12-administrative.md#6-room-configuration-header), [7. Course Requirement Header](docs/12-administrative.md#7-course-requirement-header), [8. Exam Schedule Course Configuration Header](docs/12-administrative.md#8-exam-schedule-course-configuration-header), [9. Students](docs/12-administrative.md#9-students), [10. Days](docs/12-administrative.md#10-days), [11. Parameters](docs/12-administrative.md#11-parameters), [12. Event Type](docs/12-administrative.md#12-event-type), [13. Email Template](docs/12-administrative.md#13-email-template), [14. Terms](docs/12-administrative.md#14-terms), [15. Campus](docs/12-administrative.md#15-campus), [16. Section](docs/12-administrative.md#16-section), [17. Course](docs/12-administrative.md#17-course), [18. Departments and Programs](docs/12-administrative.md#18-departments-and-programs), [19. Elective Pools](docs/12-administrative.md#19-elective-pools), [20. Study Plan](docs/12-administrative.md#20-study-plan), [21. Registration History](docs/12-administrative.md#21-registration-history), [22. Proctor Info. Config. Hdr.](docs/12-administrative.md#22-proctor-info-config-hdr), [23. Career](docs/12-administrative.md#23-career), [24. Setup](docs/12-administrative.md#24-setup), [How to load or refresh a prerequisite](docs/12-administrative.md#how-to-load-or-refresh-a-prerequisite) |
| 13 | [Security: profiles, users and login history](docs/13-security.md) | [How to give a new staff member access](docs/13-security.md#how-to-give-a-new-staff-member-access) |
| 14 | [Reporting and Dashboard](docs/14-reporting-dashboard.md) | [Dashboard](docs/14-reporting-dashboard.md#dashboard) |
| 15 | [Technical notes from the page code](docs/15-technical-notes.md) | [How the pages are built](docs/15-technical-notes.md#how-the-pages-are-built), [Key server methods by module](docs/15-technical-notes.md#key-server-methods-by-module), [Integrations](docs/15-technical-notes.md#integrations), [Issues seen on the dev site](docs/15-technical-notes.md#issues-seen-on-the-dev-site) |

## Quick links by task

| I want to… | Go to |
| --- | --- |
| Understand the screens and buttons | [Overview and navigation](docs/01-overview.md) |
| Look up a term like DTG, STG or BTB | [Glossary](docs/02-glossary.md) |
| Know which module comes first | [End-to-end order of work](docs/03-workflow-order.md) |
| Build a forecast and assign instructors | [Course Section Forecast](docs/04-course-section-forecast.md#how-to-build-a-forecast) |
| Produce a course timetable | [Course Scheduling](docs/05-course-scheduling.md#how-to-produce-a-course-schedule) |
| Allocate rooms | [Classroom Scheduling](docs/06-classroom-scheduling.md#how-to-allocate-rooms) |
| Build an exam timetable | [Exam Scheduling](docs/07-exam-scheduling.md#how-to-build-an-exam-timetable) |
| Move a class or add a makeup session | [Common Time Locator](docs/08-common-time-locator.md#how-to-move-a-class-or-add-a-makeup-session) |
| Book a room for an event | [Event Booking](docs/09-event-booking.md#how-to-book-a-room-for-an-event) |
| Build a Ramadan timetable | [Compressed Schedule](docs/10-compressed-schedule.md#how-to-build-a-ramadan-timetable) |
| Load or refresh reference data | [Administrative prerequisites](docs/12-administrative.md#how-to-load-or-refresh-a-prerequisite) |
| Give a new staff member access | [Security](docs/13-security.md#how-to-give-a-new-staff-member-access) |
| See known dev-site issues | [Technical notes](docs/15-technical-notes.md#issues-seen-on-the-dev-site) |

## Searching

- **On GitHub:** press `/` or use the repository search box; GitHub indexes every page here.
- **As a website:** this folder is ready for MkDocs Material, which adds a search bar, a sidebar and per-page outlines. See [Publishing as a website](#publishing-as-a-website).

## Publishing as a website

1. Push this folder to a GitHub repository.
2. In the repository, go to **Settings > Pages** and set **Source** to **GitHub Actions**.
3. Push to `main`. The included workflow (`.github/workflows/docs.yml`) builds the site and publishes it.

To preview locally: `pip install "mkdocs<2" mkdocs-material` then `mkdocs serve` and open http://127.0.0.1:8000.
