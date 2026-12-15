[← Exam Scheduling](07-exam-scheduling.md) · [Contents](README.md) · [Event Booking →](09-event-booking.md)

# Common Time Locator

**On this page**

- [Header list](#header-list)
- [Detail screen](#detail-screen)
- [How to move a class or add a makeup session](#how-to-move-a-class-or-add-a-makeup-session)

---

Common Time Locator finds a time when every student in a section, and its instructor, is free, so a lecture can be moved or a makeup session added without clashing with other classes or exams. Menu: Schedulers > Common Time Locator. It needs a published Classroom Schedule and an Exam Schedule for the same term. The dev site has no Common Time Locator headers yet.

![Common Time Locator: header list (empty on dev)](images/07_ctl_list.jpg)

*Common Time Locator: header list (empty on dev)*

### Header list

Columns: Common Time Locator Name, Classroom Schedule, Term, Exam Schedule, Date Created, User Name and Published. Required: name, Classroom Schedule and Exam Schedule. Buttons: New, Edit, Delete, Save, Detail, Export, Cancel, **Overlapping Booking** (room and instructor clash report), **Publish** and **UnPublish**.

### Detail screen

The detail lists every scheduled section from the classroom schedule, with room, instructor, time and its same-room and same-time group. For the selected section you can:

| Button | What it does |
| --- | --- |
| Update CRS Time And Room | Opens the common-free-time grid for the section's students. Pick consecutive free slots on one day that add up to the section's credit hours, then choose a free room. |
| Add Makeup session | Same grid, for a dated extra session. The chosen day and time must match the makeup date. |
| Makeup session | Lists the section's makeup sessions. Edit or delete them, email the time to students and instructor, or **Push Makeup Session To SIS**. Each needs a Note. |
| Send CRS Schedule By Mail | Emails the section's timetable to its students and instructor |
| Students | Shows the students registered in the section |

Sections in a Same Time Group, and unscheduled sections, are refused with a message naming the group.

### How to move a class or add a makeup session

1. Click **New**, name the locator, choose the Classroom Schedule and Exam Schedule, and **Save**.
2. Select it and click **Detail**, then select the course section.
3. Click **Update CRS Time And Room** (permanent move) or **Add Makeup session** (one-off). In the grid, choose consecutive free slots, then **Available Room**, and pick a room.
4. Email the change to students and the instructor, and push makeup sessions to SIS.
5. **Publish** the locator so the changes show to other users. Use **Overlapping Booking** to confirm there are no clashes.

---

[← Exam Scheduling](07-exam-scheduling.md) · [Contents](README.md) · [Event Booking →](09-event-booking.md)
