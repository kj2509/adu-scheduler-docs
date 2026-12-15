[← Compressed Schedule](10-compressed-schedule.md) · [Contents](README.md) · [Administrative prerequisites (1–24) →](12-administrative.md)

# Workflow


Workflow is the inbox for requests raised in an external workflow app that need a scheduler's action. Menu: Workflow. It has two tabs. **Schedule Requests** covers class time changes and makeup sessions; **Event Requests** covers room bookings for events. A **History** button lists past decisions.

Each request card shows the workflow, requester, instructor, course and requested sessions, with a search bar across them. Actions:

- **Accept** opens the matching tool. For a schedule request that is the common-free-time grid with the requested sessions pre-selected. For an event request it is the room booking grid or the available-room search. Completing the booking accepts the request.
- **Reject** asks for a comment and sends the rejection back to the workflow.
- Requests for unscheduled sections, or sections in a Same Time Group, are refused with a message.

On the dev site there are 0 schedule requests. The Event Requests tab shows the error "Get\_Event\_Wf\_request\_waiting\_for\_external\_app\_action: 404 (Not Found)". The event-request service is not reachable on the development server, which IT should check before go-live.

![Workflow with the Event Requests 404 error](images/10_workflow.jpg)

*Workflow with the Event Requests 404 error*

---

[← Compressed Schedule](10-compressed-schedule.md) · [Contents](README.md) · [Administrative prerequisites (1–24) →](12-administrative.md)
