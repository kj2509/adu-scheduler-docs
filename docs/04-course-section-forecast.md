[← End-to-end order of work](03-workflow-order.md) · [Contents](README.md) · [Course Scheduling →](05-course-scheduling.md)

# Course Section Forecast (Forecasting & Instructor Assignment)

**On this page**

- [Header list columns](#header-list-columns)
- [Detail tab 1: Forecasted Course Section Count](#detail-tab-1-forecasted-course-section-count)
- [Detail tab 2: Instructor Distribution](#detail-tab-2-instructor-distribution)
- [How to build a forecast](#how-to-build-a-forecast)

---

Course Section Forecast predicts how many students will need each course next term, turns that demand into a number of sections, and proposes an instructor for each section. Menu: Schedulers > Course Section Forecast. It draws on prerequisites 4 Instructor Information, 9 Students, 18 Departments & Programs, 19 Elective Pools, 20 Study Plans and 21 Registration History.

On the dev site there are two forecast headers. "Spring 26-27 2603" (term Regular 2026 Spring) is posted, with 3,321 courses with demand, 4,791 course sections with demand and 639 posted sections. "Win 26-27" (Winter 2026) is not posted.

![Course Section Forecast: header list](images/03_forecast_list.jpg)

*Course Section Forecast: header list*

### Header list columns

| Column | Meaning |
| --- | --- |
| Name, Term, Instructor Hdr | The forecast's name, its term, and the Instructor Info header whose instructor list and loads it uses |
| Default Fail Rate | Share of students expected to fail and retake, used in demand (new rows default to 0.08) |
| Posted To Crs Schedule | Ticked once the forecast is posted and can feed a Course Schedule |
| Cr / Crs Demand Forecast | Courses with demand and forecasted sections |
| Wip / Approved / Rejected / Posted Cr Demand | Course-demand rows in each status |
| Wip / Approved / Rejected / Posted Course Sections | Instructor-distribution rows in each status |

Name, Term, Instructor Hdr and Default Fail Rate are required when saving.

### Detail tab 1: Forecasted Course Section Count

One row per course, campus and gender, showing forecasted and approved student demand, forecasted and approved section counts, last utilisation %, the previous run's figures and the change between runs. Status runs WIP > Approved or Rejected > Posted.

| Button | What it does (from the page code) |
| --- | --- |
| Run Forecast Course Section Count | Calculates demand for every course. Re-running replaces the current forecast and removes all related instructor assignments, even non-WIP ones. Blocked once the header is posted. |
| Refresh Forecast Course Section Count | Recalculates demand and flags rows whose demand changed as "Need Review" |
| Edit / Save / Cancel | Edit Approved Student Demand and Approved Crs Count (both required) and notes |
| Wip / Approved / Rejected | Change the status of the ticked rows |
| Set As Reviewed | Clears the "Need Review" flag on approved or posted rows after a refresh |
| Generate Sections | Creates the course sections for the ticked approved rows and sends them to tab 2 |
| Student Study Plan, Program Study Plan, Registration History Summary | Read-only pop-ups that explain where the demand came from |
| Advanced Search | Filter by Demand by Program, Faculty, Department, Career, Program, and a minimum/maximum demand |
| Export | Downloads the grid |

![Detail: Forecasted Course Section Count tab](images/03_forecast_count.jpg)

*Detail: Forecasted Course Section Count tab*

### Detail tab 2: Instructor Distribution

One row per generated section, with Session Indicator, Enrollment CAP, Teaching Hours, Campus, Gender, Section number, Forecasted Instructor, Approved Instructor, Class Type, Instructor Type, Grade Access and Status. The header bar counts sections, assigned and unassigned. On the dev site that is 822 sections, 669 assigned and 153 unassigned.

| Button | What it does |
| --- | --- |
| Generate Crs & Distribute Instructors | Assigns forecasted instructors to sections using the Instructor Info header's loads and course eligibility |
| Edit / Save / Delete / Cancel | Change the Approved Instructor (required). Only WIP rows can be deleted. |
| Wip / Approved / Rejected / Posted | Move ticked sections through the approval flow |
| Reset Course Inst. Allocation | Clears the forecasted and approved instructor on the ticked sections |
| Generate TBA | Adds one "TBA" instructor for each department that has unassigned sections |
| Instructor Info Hdr. / Inst. Load Summary | Open the instructor setup and a load-per-instructor summary |
| Notify C. Registrar | Emails the Central Registrar a list of the posted items |
| Reset Inst. Allocation | Resets every allocation in your authorised departments. This cannot be undone. |

![Detail: Instructor Distribution tab](images/03_forecast_instdist.jpg)

*Detail: Instructor Distribution tab*

Central Registrars can act on all rows. Department Chairs can edit, approve and post only courses in their authorised departments and careers.

### How to build a forecast

1. Check that prerequisites 4, 9, 18, 19, 20 and 21 are loaded for the term.
2. On the header list click **Add**, enter Name, Term, Instructor Hdr and Default Fail Rate, then **Save**.
3. Select the header and click **Detail**. On Forecasted Course Section Count click **Run Forecast Course Section Count**.
4. Review each course. Use the study-plan and registration-history pop-ups where the demand looks wrong, edit Approved Student Demand or Approved Crs Count, then set rows to **Approved**.
5. Tick approved rows and click **Generate Sections**.
6. On Instructor Distribution click **Generate Crs & Distribute Instructors**. Department Chairs review, change Approved Inst. where needed, and move rows to Approved, then Posted. Use **Notify C. Registrar** when done.
7. Close the pop-up, select the header and click **Post Crs Forecast**. Posting needs at least one posted section. After posting, the count forecast cannot be re-run. Un-posting is refused once a Course Schedule uses the header.

---

[← End-to-end order of work](03-workflow-order.md) · [Contents](README.md) · [Course Scheduling →](05-course-scheduling.md)
