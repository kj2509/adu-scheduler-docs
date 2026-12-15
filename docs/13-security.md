[← Administrative prerequisites (1–24)](12-administrative.md) · [Contents](README.md) · [Reporting and Dashboard →](14-reporting-dashboard.md)

# Security: profiles, users and login history

**On this page**

- [How to give a new staff member access](#how-to-give-a-new-staff-member-access)

---

Access is controlled in three layers. A **profile** sets which pages and buttons a user sees. A **role** (such as Central Registrar or Department Chair) gates key actions inside the page code. **Department and career** assignments limit which courses a user can touch.

| Page | What it does | Dev site |
| --- | --- | --- |
| Profiling | Profiles per module, each with a code, description and expiry date. **Assign Pages** ticks the pages and the on-page actions (buttons) the profile may use. **Managed By** names the staff who may administer the profile. Also Duplicate, Export and Print Profile Users. | 3 Administrator profiles: Admin Profile (Super Admin, expires 2030-01-01), HOD (Head of Dep.) and Director (both expire 2027-01-20) |
| Users | User accounts with Full Name, Username, Email and Active. **New** asks for full name, username, password and email. Per user: **Profiles** (which profiles they hold), **Roles**, **Departments** and **Career**. | 7 users, all active |
| User Login History | Logins and logouts between two dates, with username, full name and times. Choose From Date and To Date, then **Submit**. | Read-only |

![Security > Profiling](images/12_profiling.jpg)

*Security > Profiling*

![Security > Users (email addresses blurred)](images/12_users.jpg)

*Security > Users (email addresses blurred)*

![Security > User Login History](images/12_loginhist.jpg)

*Security > User Login History*

### How to give a new staff member access

1. Go to Security > Users and click **New**. Enter full name, username, a temporary password and email, tick Active and **Save**.
2. Select the user and click **Profiles**. Tick the profile, for example HOD, and **Save**.
3. Click **Roles** and add Central Registrar or Department Chair as appropriate.
4. Click **Departments** and **Career** to limit which courses they can edit.
5. To change what a profile can see, open Profiling, select the profile and click **Assign Pages**. Tick pages and actions and **Save**.

---

[← Administrative prerequisites (1–24)](12-administrative.md) · [Contents](README.md) · [Reporting and Dashboard →](14-reporting-dashboard.md)
