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

### 🤝 Let's Build a Learning Community

If you find this content useful, take a moment to:

- 🔗 **Connect with me** for access to complete learning materials and additional resources.
- 📤 **Share** this content with friends, colleagues, and anyone who might benefit from it.
- ❤️ **Follow me** to stay connected and receive updates on upcoming content and learning resources.

**Your support helps us share knowledge, learn together, and grow as a community.**

---

### 🌟 Learn More. Share More. Grow Together.

*Connect | Share | Follow | Keep Learning*
