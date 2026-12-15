[← Workflow](11-workflow.md) · [Contents](README.md) · [Security: profiles, users and login history →](13-security.md)

# Administrative prerequisites (1–24)

**On this page**

- [1. Room Type](#1-room-type)
- [2. Session Indicator](#2-session-indicator)
- [3. Room Feature](#3-room-feature)
- [4. Instructor Info Config. Hdr.](#4-instructor-info-config-hdr)
- [5. Faculty](#5-faculty)
- [6. Room Configuration Header](#6-room-configuration-header)
- [7. Course Requirement Header](#7-course-requirement-header)
- [8. Exam Schedule Course Configuration Header](#8-exam-schedule-course-configuration-header)
- [9. Students](#9-students)
- [10. Days](#10-days)
- [11. Parameters](#11-parameters)
- [12. Event Type](#12-event-type)
- [13. Email Template](#13-email-template)
- [14. Terms](#14-terms)
- [15. Campus](#15-campus)
- [16. Section](#16-section)
- [17. Course](#17-course)
- [18. Departments and Programs](#18-departments-and-programs)
- [19. Elective Pools](#19-elective-pools)
- [20. Study Plan](#20-study-plan)
- [21. Registration History](#21-registration-history)
- [22. Proctor Info. Config. Hdr.](#22-proctor-info-config-hdr)
- [23. Career](#23-career)
- [24. Setup](#24-setup)
- [How to load or refresh a prerequisite](#how-to-load-or-refresh-a-prerequisite)

---

The Administrative menu holds the reference data every scheduler reads. Most pages load from PeopleSoft with **Import from SIS**, or from Excel with **Download Template > Browse > Import**. All of them can also be edited row by row with New, Edit, Delete, Save and Cancel. Counts below are what the dev site held on 15 Dec 2026.

### 1. Room Type

23 room types such as Seminar, Tutorial, Laboratory and Clinical. Each has a default flag, a students-per-proctor ratio, and flags to leave it out of exam or classroom scheduling.

- **Required when saving:** ID, Room Type Code
- **Load from:** Import from SIS, or template import

![1 Room Type](images/11_a01_roomtype.jpg)

*1 Room Type*

### 2. Session Indicator

14 teaching methods, such as Lecture, Tutorial 1 and 2, Laboratory 1, Seminar and Practicum. External ones (LEC1, TUT1 and so on) point to a parent ID.

- **Required when saving:** Name
- **Load from:** Import from SIS, or template import

![2 Session Indicator](images/11_a02_sessionind.jpg)

*2 Session Indicator*

### 3. Room Feature

43 room features, such as Computer, Air Conditioning, Overhead Projector and Biology Laboratory. Rooms and course requirements use them.

- **Required when saving:** ID, Room Feature Name
- **Load from:** Import from SIS, or template import

![3 Room Feature](images/11_a03_roomfeature.jpg)

*3 Room Feature*

### 4. Instructor Info Config. Hdr.

4 instructor sets: ADU Instructor, ADU Instructor 2, ADU Instructor 3 and Test. Select a set and click **Detail** for three tabs. **Initialize Instructor** holds code, name, teaching hours, pass and travel time, seniority and email. **Instructors Course Pref.** and **Instructors Campus Pref.** hold the courses and campuses each instructor can teach, with preference weights. **Duplicate** copies a set for a new term.

- **Required when saving:** Code, Name, Teaching Hours
- **Load from:** Inside Detail: Import from SIS, or template import

![4 Instructor Info Config. Hdr.](images/11_a04_instinfo.jpg)

*4 Instructor Info Config. Hdr.*

![Detail > Initialize Instructor: 636 instructors in ADU Instructor 2](images/11_a04b_instinfo_detail.jpg)

*Detail > Initialize Instructor: 636 instructors in ADU Instructor 2*

![Detail > Instructors Course Pref.: 5,203 instructor–course rows with preference weights](images/11_a04c_inst_coursepref.jpg)

*Detail > Instructors Course Pref.: 5,203 instructor–course rows with preference weights*

![Detail > Instructors Campus Pref.: 1,907 instructor–campus rows](images/11_a04d_inst_campuspref.jpg)

*Detail > Instructors Campus Pref.: 1,907 instructor–campus rows*

### 5. Faculty

6 faculties: CoL, UC, COBA, CAESS, CHS and CoE. Max Location Lookup sets how far room searches may widen for each faculty.

- **Required when saving:** ID, Faculty Code
- **Load from:** Import from SIS, or template import

![5 Faculty](images/11_a05_faculty.jpg)

*5 Faculty*

### 6. Room Configuration Header

1 room set, "ADU Room list". Its **Detail** lists every room with campus, building, floor and section codes, type, faculty, capacity, exam capacity, rows, columns and up to 4 features. **Seats Layout** draws the exam seat map. Batch Update and Batch Reset Seats Layout change many rooms at once.

- **Required when saving:** Code, Type, Capacity, Exam Capacity
- **Load from:** Inside Detail: Import from SIS, or template import

![6 Room Configuration Header](images/11_a06_roomconfig.jpg)

*6 Room Configuration Header*

![Detail > ADU Room list: 247 rooms with location, type, capacity, exam capacity, seat rows and columns, and features](images/11_a06b_roomconfig_detail.jpg)

*Detail > ADU Room list: 247 rooms with location, type, capacity, exam capacity, seat rows and columns, and features*

### 7. Course Requirement Header

3 requirement sets. Their **Detail** sets the room type, faculty, features and location each course and session indicator needs. Classroom Scheduling uses this to pick rooms.

- **Required when saving:** Course Code, Session Indicator, Room Type
- **Load from:** Inside Detail: Import from SIS, or template import

![7 Course Requirement Header](images/11_a07_coursereq.jpg)

*7 Course Requirement Header*

![Detail > Course Requirement Header 1: 8,812 course rows with session indicator, campus, room type, features and location. Tip: double-click a header row to open its detail.](images/11_a07b_coursereq_detail.jpg)

*Detail > Course Requirement Header 1: 8,812 course rows with session indicator, campus, room type, features and location. Tip: double-click a header row to open its detail.*

### 8. Exam Schedule Course Configuration Header

1 set, "Rahaf - Spring 2025", imported from SIS. Its **Detail** groups the sections of a course that sit the same exam (the "Same Time" key), chosen by term.

- **Required when saving:** Course Code, Section, Same Time
- **Load from:** Inside Detail: Import from SIS, or template import

![8 Exam Schedule Course Configuration Header](images/11_a08_examcrconfig.jpg)

*8 Exam Schedule Course Configuration Header*

![Detail > Rahaf - Spring 2025: 1,914 course sections with their Same Time key](images/11_a08b_examcrconfig_detail.jpg)

*Detail > Rahaf - Spring 2025: 1,914 course sections with their Same Time key*

### 9. Students

554 students on campus AA. The **Student** tab holds ID, name, gender, email, campus and status. The **Student program** tab holds career, program, plan, catalogue year, admit term and earned credits. Choose campus, gender and status, then click **Submit** to load the list.

- **Required when saving:** None
- **Load from:** Import from SIS, or template import

![9 Students](images/11_a09_students.jpg)

*9 Students*

### 10. Days

Monday to Sunday, with pattern code, order and weekend flag. Edit and Save only; no adding or deleting.

- **Required when saving:** None
- **Load from:** None

![10 Days](images/11_a10_days.jpg)

*10 Days*

### 11. Parameters

One settings form: university code and name (ADU, Abu Dhabi University), support email, records per page (250), weekend display, the names of the location levels (Campus LOC, Building, Floor, Section), and the timetable interval and seat colours. Change a value and click **Save**.

- **Required when saving:** None
- **Load from:** None

![11 Parameters](images/11_a11_params.jpg)

*11 Parameters*

### 12. Event Type

2 event types: Academic and None Academic. Event Booking uses them.

- **Required when saving:** Code, Name
- **Load from:** None

![12 Event Type](images/11_a12_eventtype.jpg)

*12 Event Type*

### 13. Email Template

12 automatic emails, such as Exam Schedule, Course Section Time Update, Makeup Session, the forecast process, proctor requests and distribution, and licence renewal. Select one and click **Edit** to change subject, CC, sender name, logo and provider. The dev site sends through Microsoft Graph; SMTP and Gmail API are also supported. **Connect Gmail Sender** only works for Gmail API templates.

- **Required when saving:** Subject, CC Email, Email Provider, Auth Type
- **Load from:** None

![13 Email Template](images/11_a13_email.jpg)

*13 Email Template*

### 14. Terms

122 terms; the latest is 2701, Regular 2027-Fall. Four tabs: **Terms**, **Term Session Career Management** (start and end dates for each term, career and session), **Term Session** and **Term Type Code**.

- **Required when saving:** ID, Code, Name
- **Load from:** Import from SIS, or template import

![14 Terms](images/11_a14_terms.jpg)

*14 Terms*

### 15. Campus

10 campuses: AD, AA, DB, AD\_F, AD\_M, AA\_F, AA\_M, DF, JCC and Z2ND.

- **Required when saving:** Code, Name
- **Load from:** Import from SIS

![15 Campus](images/11_a15_campus.jpg)

*15 Campus*

### 16. Section

109 section codes used when sections are created.

- **Required when saving:** Code, Description
- **Load from:** Import from SIS

![16 Section](images/11_a16_section.jpg)

*16 Section*

### 17. Course

2,375 courses, in four tabs. **Courses** holds teaching hours, enrolment cap, split by gender, owner department, subject, catalogue number and credits. **Courses Components** holds the session indicators and hours of each course. **Prerequisite / Co-Requisite** and **Courses Offering** (career, campus, offer number) complete it.

- **Required when saving:** Code, Name, credits, Enrollment Cap
- **Load from:** Import from SIS, or template import

![17 Course](images/11_a17_course.jpg)

*17 Course*

### 18. Departments and Programs

29 departments, in three tabs. **Departments** links each to a faculty. **Programs** holds career, required credits, plan, catalogue year, "Requires Forecast" and how many terms ahead to forecast. **Program Offering** sets which term types each program runs in.

- **Required when saving:** Code, Name, Faculty
- **Load from:** Import from SIS, or template import

![18 Departments & Programs](images/11_a18_dept.jpg)

*18 Departments & Programs*

### 19. Elective Pools

245 elective pools. The **Elective Pool Details** tab lists the courses in each pool. Study plans point to pools for elective slots.

- **Required when saving:** Elective Pool Code, Elective Pool Name
- **Load from:** Import from SIS, or template import

![19 Elective Pools](images/11_a19_elective.jpg)

*19 Elective Pools*

### 20. Study Plan

Two tabs. **Program Study Plan Template** lists, for each program, the planned term, year, line type and the course or elective pool. **Student Study Plan** shows one student's plan. Choose a program or student, then click **Submit**. The forecast uses these to predict demand.

- **Required when saving:** None
- **Load from:** Import from SIS, or template import

![20 Study Plan](images/11_a20_studyplan.jpg)

*20 Study Plan*

### 21. Registration History

27,023 summary rows of passed, failed and in-progress counts per course, term and campus, plus a **Registration History By Student** tab. Import from SIS takes at most four terms at a time. The forecast uses this for pass and retake rates.

- **Required when saving:** None
- **Load from:** Import from SIS (four terms at a time), or template import

![21 Registration History](images/11_a21_reghist.jpg)

*21 Registration History*

### 22. Proctor Info. Config. Hdr.

1 proctor set, "Fall 26-27 2601". Its **Detail** lists proctors with maximum periods per day, type, preferred location, courses they cannot proctor, and their departments. **Import from Schedule** takes the instructors from a course schedule.

- **Required when saving:** Header name
- **Load from:** Inside Detail: Import from Schedule, or template import

![22 Proctor Info. Config. Hdr.](images/11_a22_proctor.jpg)

*22 Proctor Info. Config. Hdr.*

### 23. Career

4 careers: BRID (Bridge), CNED (Continuing Education), PGRD (Postgraduate) and UGRD (Undergraduate). **Career Section** sets the section ranges for each career.

- **Required when saving:** Code, Name, Source
- **Load from:** Import from SIS

![23 Career](images/11_a23_career.jpg)

*23 Career*

### 24. Setup

The code lists behind several drop-downs, in five tabs: **Grade Access Type** (Grade, Approve, Post), **Class Type**, **Instructor Type**, **Term Type** and **Student Status**. Use Add, Edit and Delete under each list.

- **Required when saving:** None
- **Load from:** None

![24 Setup](images/11_a24_setup.jpg)

*24 Setup*

### How to load or refresh a prerequisite

1. Open the page from Administrative. For header-based pages (4, 6, 7, 8, 22), create or select a header and click **Detail** first.
2. To pull from PeopleSoft, click **Import from SIS** and confirm. To load a file, click **Download Template**, fill it in Excel, then **Browse**, pick the file and click **Import**.
3. Check the "# imported" counter at the top right, then filter the grid to spot-check rows.
4. To fix a single row, select it, click **Edit**, change it and **Save**.
5. Use **Duplicate** on header pages to keep last term's set and start a new version.

Load in roughly this order, because later pages refer to earlier ones: Campus, Career, Terms, Faculty, Departments & Programs, Section, Session Indicator, Course, Room Type and Room Feature, Room Configuration, Course Requirement, Instructor Info, Students, Elective Pools, Study Plan, Registration History, then the exam and proctor configurations.

---

[← Workflow](11-workflow.md) · [Contents](README.md) · [Security: profiles, users and login history →](13-security.md)
