[← Security: profiles, users and login history](13-security.md) · [Contents](README.md) · [Technical notes from the page code →](15-technical-notes.md)

# Reporting and Dashboard

**On this page**

- [Dashboard](#dashboard)

---

The four Reporting pages are read-only printouts built from existing schedules. The Dashboard on the top bar gives live KPIs per module.

| Report | Pick | Output |
| --- | --- | --- |
| Classroom Schedule Analysis | Classroom Schedule and location level (Campus LOC, Building, Floor, Section) | Printable utilisation by day, by period (1-hour or other intervals, optional weekend) and by day and period, for each location and for each room or room type |
| Course Enrollment List | Exam Schedule and CRS Schedule, then **Submit** | Sections with session indicator, campus and weekly timetable. **Students** lists who is enrolled in the selected section. |
| Exam Schedule By Course | Exam Schedule | Prints: exam schedule by faculty, exam schedule by faculty and session (optionally with student IDs), room seating by session (grid or list, optionally hiding names or grouping by course), and proctoring by room, proctor, session or date, plus proctor distribution, roving summary and schedule summary |
| Student Course Schedule | Exam Schedule, CRS Schedule and a student | That student's weekly class timetable and exams. The student list takes a while to load. |

![Classroom Schedule Analysis](images/13_r_clsanalysis.jpg)

*Classroom Schedule Analysis*

![Course Enrollment List](images/13_r_enrollment.jpg)

*Course Enrollment List*

![Exam Schedule By Course](images/13_r_exambycourse.jpg)

*Exam Schedule By Course*

![Student Course Schedule (student list loading)](images/13_r_studentsched.jpg)

*Student Course Schedule (student list loading)*

### Dashboard

The Dashboard has a tab per module: Course Schedule, Classroom Scheduling, Compressed Schedule, Exam Scheduling, Event Booking and Course Forecasting. Each tab shows a card per header and filters (campus, faculty, department and more), then **Apply**.

- **Course Schedule:** for Spr 26-27 it shows a scheduling completion rate of 22.41% (156 scheduled, 540 pending) and instructor coverage of 15.25% (97 of 636 instructors active). It also shows the top three peak slots (Monday 10:00 with 79 sections), the top instructors, and a day-by-time heat map you can click.
- **Course Forecasting:** per header it shows course demand and sections by status. Sub-tabs cover Overview, Course Demand, Demand Sources, Program Contribution, Approval Gap, Retake Pressure, New Admit Impact, Elective Pool, Campus and Gender split, and Status & Exceptions.
- The Event Booking dashboard page returned "not found" in the page code check (EventBookingDashboard.html, 404) on the dev server.

![Dashboard > Course Schedule](images/14_dashboard_course.jpg)

*Dashboard > Course Schedule*

![Dashboard > Course Forecasting](images/14_dashboard_forecast.jpg)

*Dashboard > Course Forecasting*

---

[← Security: profiles, users and login history](13-security.md) · [Contents](README.md) · [Technical notes from the page code →](15-technical-notes.md)
