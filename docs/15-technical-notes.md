[← Reporting and Dashboard](14-reporting-dashboard.md) · [Contents](README.md)

# Technical notes from the page code

**On this page**

- [How the pages are built](#how-the-pages-are-built)
- [Key server methods by module](#key-server-methods-by-module)
- [Integrations](#integrations)
- [Issues seen on the dev site](#issues-seen-on-the-dev-site)

---

This section is for IT and power users. It summarises how the front end works, based on reading each page's JavaScript on the dev server. The server-side code was not available.

### How the pages are built

- **Shell:** ASP.NET Web Forms (.aspx) pages under /Scheduler/Content/ share a master page with the top bar and left menu. Menu groups post back; module links carry a session "Ticket" in the query string.
- **Page logic:** each page has a same-named .js file. It uses jQuery, jqGrid for every grid, Knockout, and linq.js for sorting.
- **Server calls:** a function fills `_Params` (JSON) and `_Service_Method`, then calls `CallService()`. Replies come back to `Service_Call_Completed`, which switches on the method name and refreshes the grid. The analysis screens (DTG and STG generators) use a separate async client, and some replies are labelled "WCF".
- **Detail windows:** **Detail** opens a full-screen pop-up (`showJQ`) whose tabs are separate .html pages in iframes. The selected header travels in `sessionStorage`, for example `_Selected_CrsForecastHdr`.
- **Permissions in the browser:** buttons check `_UserInfo.RoleIds` against roles such as CentralRegistrar and DepChair, and filter courses by the user's departments and careers. These checks run in the browser. Whether the server repeats them could not be verified from the front end.
- **Audit:** audit buttons call `Get_Audit_..._ApiLog` (who called which operation, when, and from which IP country) and `Get_Audit_By_TABLE_NAME_JSON_PARAMS` (field-level created, updated and deleted history).

### Key server methods by module

| Module | Main page files | Key server methods |
| --- | --- | --- |
| Course Section Forecast | CRSForecast/CrsForecastHdr, CrsForecastCount, CrsInstructorForecast | Run\_Course\_Section\_Count\_Forecast, Set\_Crs\_Count\_Forecast\_Status\_By\_..., Run\_Course\_Section\_Inst\_Forecast, Generate\_TBA\_Inst\_By\_CRS\_FORECAST\_HDR\_ID, Post\_Crs\_Forecast\_Hdr, Un\_Post\_Crs\_Forecast\_Hdr |
| Course Schedule | CRNScheduling/CrnSchedHdr, CrnSchedDet, CrnSchedule, Crn\_grp\_hdr, Crn\_same\_time\_grp\_hdr | Import\_CRN\_Schedule\_Detail, SyncCrsSchedHdrAndCrsForecastHdr, fctDoBatchCrnSchedule, ManualyScheduleCrnDetDuringAListOfSessions, AnalyzeAutoDiffTimeGroups / ApplyAutoDiffTimeGroups, AnalyzeAutoSameTimeGroups / ApplyAutoSameTimeGroups, Lock\_Crn\_Sche\_Hdr, CopyCrnScheToSIS |
| Classroom Schedule | ClassRoomSched/ClassRoomSchedule, ClsRmScheRooms, ClsRmScheCourses, NoCAPMatch, Schedule | SyncBetweenClassRoomScheAndCrnSche, doPreAnalysisSchedule, doBatchSchedule, AssignCourseSectionToRoom, Update\_Class\_Room\_Schedule\_In\_Other\_SIS |
| Exam Schedule | MidFinalTermExamSche/ExamSchedules, Course\_Session, ExamSchedulesBTB, Course\_Session\_Seating, ProctorMenu/\* | Schedule, Run\_Back\_To\_Back, SetDateAndTimeForBTBResult, Run\_Student\_Seating\_Algorithm, Automatic\_proctors\_distribution\_BY\_EX\_SCHE\_ID, Update\_Exam\_Schedule\_In\_Other\_SIS, Send\_Exam\_Schedule\_By\_Mail |
| Common Time Locator | CommonTimeLocator/\* | fctGetCommonFreeTime, Edit\_Makeup\_Session\_List, Add\_Makeup\_Session\_To\_SIS |
| Event Booking | EventBooking/\* | Get\_Room\_Booking\_Schedule, Add\_Recurrent\_Event\_Meeting\_With\_Room\_Booking\_Between\_Two\_Dates, Get\_Overlapping\_Room\_Reservation\_... |
| Compressed Schedule | CompressedSchedule/\* | SyncBetweenCompressedSchedAndClassRoomSche, Generate\_Compressed\_Schedule, Export\_Compresed\_Sched\_To\_Class\_Room\_Schedule |
| Workflow | Workflow/WorkflowList | Get\_Wf\_request\_waiting\_for\_external\_app\_action |

### Integrations

- **PeopleSoft (SIS):** almost every Administrative page has an `Import..._From_Other_SIS` method. Results go back through the Update SIS and Push buttons, and each push is logged in Scheduler\_SIS\_Push\_History, with reconciliation for stuck pushes. Pushing selected sections or exams only works with the API integration and the header last pushed.
- **Email:** 12 templates send through Microsoft Graph (client-secret auth) on dev. SMTP and Gmail API are also supported.
- **AI hook:** the classroom Schedule tab contains functions to export the schedule as JSON with a prompt and load an assistant widget (AskAi, UploadPrompt, loadAurangleWidget). No visible button used them during this review.

### Issues seen on the dev site

| Where | What happened |
| --- | --- |
| Workflow > Event Requests | Error "Get\_Event\_Wf\_request\_waiting\_for\_external\_app\_action: 404 (Not Found)" |
| Dashboard > Event Booking | Page file EventBookingDashboard.html returns 404 |
| Exam > Proctoring > Proctor Distribution | "Please configure the proctor settings first", because no Proctor Header is set on Fall 26-27 2601 FE |
| Exam > Proctoring > Requests | "Get\_Proctor\_Request\_List: Nullable object must have a value" (same cause) |
| Several screens | Spelling slips in labels: "Assgined", "Catagolg #", "Grnularity", "Faild Count", "Send Email Notifcation", and the browser tab title "Schedular" |

---

[← Reporting and Dashboard](14-reporting-dashboard.md) · [Contents](README.md)
