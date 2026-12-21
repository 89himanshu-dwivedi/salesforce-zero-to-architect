# 02.7 — Calendar & Activity Access: Four Levels and One Sensitive Real-Life Risk

> **Goal:** Understand Calendar OWD and calendar-sharing levels, balance availability planning against confidential meeting details, and avoid common exam/interview traps.

## 1. Your Original Content — Preserved

Calendar/Activity has a different kind of OWD because the question is, “How much of someone else’s calendar can another user see?”

| Level | What the user can see/do |
|---|---|
| Hide Details | Only busy/free availability is visible. The meeting subject and details are hidden. |
| Hide Details and Add Events | Busy/free is visible, and the user can add an event to a free slot. |
| Show Details | The meeting subject and details are visible. |
| Show Details and Add Events | Details are visible, and the user can add an event. |
| Full Access | The user can view, edit, and delete another person’s events. |

### When is each level appropriate?

**An organization with heavy call planning**  
Sales reps plan joint visits with one another → Hide Details and Add Events is a useful balance: availability is visible without exposing private information.

**A manager’s assistant**  
Someone manages a manager’s calendar → Full Access, but only for a specific, justified use case.

### Real risk (project experience)

If calendar sharing is too open and a rep can see their manager’s calendar, they may discover confidential discussions they were never meant to know about—sensitive sales negotiations, HR/appraisal meetings, or restructuring discussions.

Therefore, design calendar sharing to be highly restrictive by default.

**A small example:** If someone blocks lunch on their calendar and the subject is visible, others may judge them. Not everyone interprets things positively—Hide Details is the safest privacy-first default.

**Exam note:** Regardless of Calendar OWD, users can invite other users to events. Inviting someone and letting them browse a calendar are two different things.

---

## 2. Core concept: Calendar access ≠ Activity record access

Calendar sharing primarily controls whether coworkers see **availability or event previews/details** on a calendar. It does not automatically give them access to every event’s full Salesforce record page, related record, or every field.

- Troubleshoot calendar visibility, Event/Task record access, object permissions, and related-record access separately.
- Salesforce Help states that calendar-sharing settings affect calendar-item visibility but do not automatically grant access to Event detail pages.
- If an event is not associated with a `Related To` or `Name` record, it can remain private in certain scenarios despite calendar-sharing settings.
- Event creation/editing also depends on relevant permissions, such as **Edit Events** and **Edit Tasks** where applicable. If Activity sharing is **Controlled by Parent**, required access to the related parent record can matter too.

## 3. Access levels — quick comparison

| Level | Availability visible? | Event details visible? | Can add events to the other calendar? | Can edit existing events? |
|---|---|---|---|---|
| Hide Details | Yes | No | No | No |
| Hide Details and Add Events | Yes | No | Yes | No |
| Show Details | Yes | Yes | No | No |
| Show Details and Add Events | Yes | Yes | Yes | No |
| Full Access* | Yes | Yes | Yes | Context-dependent; see note below |

**Important nuance about Full Access:** Salesforce interfaces and calendar types differ. Salesforce Classic documentation describes Full Access, and for **public calendars** it includes editing events. In Lightning Experience, sharing a coworker’s **My Events** calendar commonly presents four levels; do not assume Full Access is available in every Lightning personal-calendar sharing flow. Verify the exact calendar type and UI in the target org. Also, do not assume “delete” permission from calendar-sharing level alone; confirm the relevant interface and record permissions.

## 4. Recommended security design

1. **Start restrictive:** use **Hide Details** as a privacy-first baseline when the business requirement is only availability coordination.
2. **Grant event-creation capability only when needed:** use **Hide Details and Add Events** for teams scheduling joint calls/visits without exposing subjects or descriptions.
3. **Expose details narrowly:** grant Show Details only to users/groups who genuinely need event context.
4. **Treat Full Access as exceptional:** reserve it for a designated assistant or calendar administrator, scoped to the relevant calendar and reviewed periodically.
5. **Review exceptions:** inspect user, role, and group calendar shares; remove stale access after role changes or project completion.
6. **Use neutral subjects for sensitive meetings:** access settings are not a substitute for good data hygiene. Avoid confidential HR, legal, M&A, restructuring, or negotiation details in titles visible to broad audiences.
7. **Test with a non-admin user:** verify both the calendar preview and opening the event record; they may behave differently.

## 5. Decision flow

```mermaid
flowchart TD
    A[What does the coworker need?] --> B{Only free/busy?}
    B -- Yes --> C[Hide Details]
    B -- No --> D{Must they add events?}
    D -- Yes --> E{Need event details too?}
    E -- No --> F[Hide Details and Add Events]
    E -- Yes --> G[Show Details and Add Events]
    D -- No --> H{Need to see event details?}
    H -- Yes --> I[Show Details]
    H -- No --> C
    G --> J{Must they manage existing events?}
    J -- Yes --> K[Evaluate Full Access / calendar type / record permissions]
    J -- No --> L[Use least-privilege level]
```

## 6. Exam traps and practical distinctions

- **Inviting someone is not the same as sharing a calendar.** Salesforce documentation says users can invite other users to events regardless of Calendar OWD. An invitation does not mean the invitee can browse all other events on the organizer’s calendar.
- **Calendar OWD is a baseline.** Individual calendar sharing can open up more access; users generally cannot use individual sharing to make access more restrictive than the configured OWD.
- **Sharing options depend on OWD.** If an option is missing, that may be expected behavior rather than a defect. Check Calendar OWD and the specific Lightning/Classic calendar-sharing flow.
- **Calendar access does not bypass object/record security.** A user may see a calendar item but still lack access to its related Opportunity, Account, or another record.
- **Full Access is not a universal synonym for delete permission.** Validate what the specific interface/calendar type supports and check record-level permissions.
- **Activity and Calendar are related but not identical controls.** Activity OWD and calendar sharing answer different questions; debug them separately.

## 7. Salesforce Current Status — 2026

| Status / update | What it means | Practical admin impact |
|---|---|---|
| Official calendar-sharing documentation remains relevant | Salesforce documents Hide Details, Hide Details and Add Events, Show Details, and Show Details and Add Events for Lightning coworker calendar sharing; Classic/public-calendar flows can document Full Access too. | Teach the four common Lightning levels, but qualify Full Access by calendar type and interface. |
| May 26, 2026 — Event visibility/editing troubleshooting article | Calendar sharing does not automatically grant Event detail-page access; permissions and related-record access may still be required. | For “I can see the calendar but can’t open/edit the event,” check Event/Task permissions, record relationships, and Activity sharing. |
| June 14, 2026 — Calendar sharing configuration guidance | Users may share beyond OWD, but cannot restrict sharing below the OWD baseline. | Choose a privacy-first org-wide baseline; individual shares are for widening access where appropriate. |
| July 3, 2026 — Lightning shared-calendar event details guidance | Hide Details levels show a busy placeholder; Show Details levels expose a defined event preview/details set. | Do not assume all custom event-page fields become visible through calendar sharing. |
| August 18, 2026 — Public calendar sharing validation | When sharing a public calendar with an individual user, assigned access may need to be higher than Calendar OWD; this validation differs for group/role assignments. | If an individual share fails validation, check OWD and consider a properly scoped public group/role when appropriate. |

## 8. Interview Q&A

**Q1. A rep can see that their manager is busy, but not the meeting subject. Why?**  
The calendar access level is likely Hide Details or Hide Details and Add Events. That is expected privacy behavior.

**Q2. If Calendar OWD is Hide Details, can a user invite another user to an event?**  
Yes. Salesforce’s documented rule says users can invite other users to events regardless of Calendar OWD. This does not grant broad calendar visibility.

**Q3. A user sees an event on a shared calendar but gets “Insufficient Privileges” when opening it. What should you check?**  
Check whether calendar visibility is being mistaken for Event detail access; verify Edit Events/Edit Tasks as applicable, event association (`Name`/`Related To`), Activity sharing behavior, and access to the related parent record.

**Q4. What level should sales reps use when scheduling joint visits but not exposing private meeting subjects?**  
Hide Details and Add Events, assuming they need to add events to each other’s calendars and only availability should be visible.

**Q5. Should every executive assistant receive Full Access?**  
No. Use it only when the role truly requires managing the target calendar. Confirm the calendar type and supported operations, scope access narrowly, and review it periodically.

**Q6. Is Full Access always available in Lightning personal-calendar sharing?**  
No. Salesforce’s Lightning “My Events” sharing documentation lists four levels; Full Access is documented in other contexts, including Classic/public-calendar documentation. Verify the exact calendar experience.

## 9. Quick recap

- **Hide Details** = free/busy only; best privacy-first baseline.
- **Hide Details and Add Events** = free/busy + can add events; useful for coordinated scheduling.
- **Show Details** = event details visible, but no add-event capability from that level alone.
- **Show Details and Add Events** = details + add events.
- **Full Access** = context-dependent higher access; do not assume it universally grants delete rights or appears in every Lightning flow.
- **Inviting ≠ calendar sharing.**
- **Calendar visibility ≠ Event record/related-record access.**

## 10. Official references

- [Salesforce Help — Organization-Wide Default Access Settings (includes Personal Calendar Access Levels)](https://help.salesforce.com/s/articleView?id=sharing_model_fields.htm&language=en_US&release=208.12&type=0)
- [Salesforce Help — Share Your Calendar in Lightning Experience](https://help.salesforce.com/s/articleView?id=sf.calendar_sharing_share_lex.htm&language=en_US&type=5)
- [Salesforce Help — Share Your Calendar in Salesforce Classic](https://help.salesforce.com/s/articleView?id=sf.calendar_sharing_share.htm&language=en_US&type=5)
- [Salesforce Help — Cannot view or edit an Event from a shared Calendar (May 26, 2026)](https://help.salesforce.com/s/articleView?id=000385789&language=en_US&type=1)
- [Salesforce Help — Allow Users to Grant Access to Their Salesforce Calendar (June 14, 2026)](https://help.salesforce.com/s/articleView?id=000385530&language=en_US&type=1)
- [Salesforce Help — View Events Through a Shared Calendar in Lightning Experience (July 3, 2026)](https://help.salesforce.com/s/articleView?id=000382020&language=en_US&type=1)
- [Salesforce Help — Behavior of Adding or Editing Public Calendar Sharing (August 18, 2026)](https://help.salesforce.com/s/articleView?id=002721767&language=en_US&type=1)
