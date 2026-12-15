[← Event Booking](09-event-booking.md) · [Contents](README.md) · [Workflow →](11-workflow.md)

# Compressed Schedule

**On this page**

- [Header list](#header-list)
- [Detail tabs](#detail-tabs)
- [Compression settings](#compression-settings)
- [How to build a Ramadan timetable](#how-to-build-a-ramadan-timetable)

---

Compressed Schedule shortens an existing classroom timetable for a special period, such as Ramadan, by squeezing meeting times into a shorter day while keeping rooms and instructors clash-free. The result can be exported as a new classroom schedule. Menu: Schedulers > Compressed Schedule. It needs a Classroom Schedule. The dev site has no compressed schedules yet.

![Compressed Schedule: header list (empty on dev)](images/09_compressed_list.jpg)

*Compressed Schedule: header list (empty on dev)*

### Header list

Columns: Name (required), Class RM Sche., Start and End Date, Original Sched. File, St. Crs. Reg. File, Granularity (minutes), Comp. Start and End Time, Uniform Ratio, Comp. Ratio, Max. Run Time, Soft RM. Const., # RM Conflict, User Name and Last updated. Buttons: New, Edit, Delete, Save, Detail, Export, Cancel. Deleting a header also deletes its related data.

### Detail tabs

| Tab | Purpose |
| --- | --- |
| Initialize > Original Schedule | Pick the Classroom Schedule and date range, then **Sync** to copy every section meeting (day, room, instructor, original times) |
| Initialize > Student CRS Registration | Import student registrations from the template or **Import from SIS**. The header must be linked to a classroom schedule first. |
| Last Compression Run Setting | Read-only view of the last run's settings |
| Compressed Schedule | **Run Compressed Sched** opens the settings and generates new times for all meetings. **Compress Selected** does ticked meetings only. Also Crs Compressed Schedule (timetable with a conflict finder), Reset Compressed Meeting, Reset Compressed Sched., Export, and **Export to Cls. Rm. Sche.** (creates a new classroom schedule). |

### Compression settings

| Setting | Meaning |
| --- | --- |
| Granularity (Minutes), Start Time, End Time | The slot size and the shortened teaching day (required) |
| Blocked Periods | Times no meeting may use, such as prayer or iftar times |
| Use Soft Room Constraints | Lets the solver allow room overlaps when no clean answer exists |
| Max Solve Time (Seconds) | How long the solver may run |
| Uniform Ratio or Rule-Based | Shrink every meeting by one Compression Ratio, or set rules per duration. **Load Common Rules** fills typical rules. |

### How to build a Ramadan timetable

1. Click **New**, name it, choose the Classroom Schedule and dates, and **Save**.
2. In **Detail > Initialize**, **Sync** the original schedule and import student registrations.
3. On **Compressed Schedule** click **Run Compressed Sched**, set the shorter day, blocked periods and ratio, and click **Generate Schedule**.
4. Review the timetable and the Room Conflict column, and re-run selected meetings if needed.
5. Click **Export to Cls. Rm. Sche.** to create the classroom schedule for the period.

---

[← Event Booking](09-event-booking.md) · [Contents](README.md) · [Workflow →](11-workflow.md)
