[← Common Time Locator](08-common-time-locator.md) · [Contents](README.md) · [Compressed Schedule →](10-compressed-schedule.md)

# Event Booking

**On this page**

- [Header list](#header-list)
- [Detail: Rooms and Events tabs](#detail-rooms-and-events-tabs)
- [How to book a room for an event](#how-to-book-a-room-for-an-event)

---

Event Booking reserves rooms for events, meetings and exams outside regular classes. It respects the classroom timetable, so a room is offered only when no class is in it. Menu: Schedulers > Event Booking. Prerequisites: 6 Room Configuration, 12 Event Type, and a Classroom Schedule. Exam Schedules link to an Event Booking header to reserve their rooms. The dev site has no event headers yet.

![Event Booking: header list (empty on dev)](images/08_event_list.jpg)

*Event Booking: header list (empty on dev)*

### Header list

Columns: Name, Classroom Schedule, Room Configuration Header, Start Date, End Date, Start Time, End Time, User Name, Published. All except User Name and Published are required. Buttons: New, Edit, Delete, Save, Detail, Cancel, **Overlapping Booking** and **Publish**.

### Detail: Rooms and Events tabs

| Screen | What it does |
| --- | --- |
| Rooms | Room booking grid for a date range. Select free sessions on the grid and click **Book** to attach them to an event. **Print** gives the room timetable. |
| Events | The list of events. **Add Event Meeting** picks consecutive sessions on one day, then shows free rooms between two dates (with capacity filters and an option to include other event and makeup bookings), and **Book Room** creates one or recurring meetings. **Change Event Meeting Room** moves a meeting. **Delete** removes a meeting and its room booking. |
| Overlapping Booking | Lists room clashes and instructor clashes between classes, events, makeup sessions and exams for a date range. Fix them with Change Crs Room, Change Event Meeting Room or Delete Makeup Session. |

Event requests raised in the external workflow arrive in **Workflow > Event Requests** and are booked from the same room grid.

### How to book a room for an event

1. Click **New**, enter Name, the Classroom Schedule, Room Configuration Header, and the date and time window, then **Save**.
2. Select it and open **Detail > Events**. Add the event, then **Add Event Meeting**.
3. Choose the sessions, set the date range and capacity, click **Submit**, then select a room and **Book Room**.
4. Check **Overlapping Booking**, then **Publish** the header.

---

[← Common Time Locator](08-common-time-locator.md) · [Contents](README.md) · [Compressed Schedule →](10-compressed-schedule.md)
