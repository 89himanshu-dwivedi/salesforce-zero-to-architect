# Section 02.12 — Anatomy of a Profile: Apps, Tabs, Objects, Fields, Layouts, and Admin Permissions

## 1. Your Original Content — Preserved

# Anatomy of a Profile — Apps, Tabs, Objects, Fields, Layouts, and Admin Permissions

A profile is a large container. It is easier to understand when divided into sections:

### Custom App Settings
Which apps are visible and which is the default. If an app is not visible, reaching its objects may be difficult — even if OWD is Public Read/Write.

### Connected Apps
Access to connected apps created for integrations — does this profile need access?

### Tab Settings
Three options for each tab: Default On / Default Off / Tab Hidden.

### Object Permissions
Standard objects, custom objects, and now Platform Events too — Read/Create/Edit/Delete + View All/Modify All.

### Field-Level Security
Read or Edit for each field. Granting Edit automatically includes Read.

### Record Types & Page Layouts
Which record types are available and which layout is assigned with each.

### Login Hours & IP Ranges
Requirements such as “this group can access only from 9 to 6” are handled here.

### Password Policies & Session
Expiration, length, history, session timeout.

### Administrative & General Permissions
View Dashboards in Public Folders, Manage Public Reports, Export Reports, Manage Users, etc.

Profiles and OWD work hand-in-hand. If an object's OWD is Public Read/Write but the app/tab/object is not visible in the profile, the user will not see anything.

## Create vs. Read vs. Edit — A Subtle Difference

Real example: an appraisal record. A manager needs Create + Read (they create and view appraisals). You are given only Read — you can view but not change the record. Ownership does not automatically grant Edit.

## Platform Event Permissions (New)

Platform Events are a modern integration pattern. Suppose CRM needs to send an account update to Billing, Warehouse, and ERP:

- **Old approach:** Build three separate point-to-point interfaces.
- **Platform Event:** Publish one “Account Update” event.
- **Subscribers:** All three systems become listeners.

Profiles also control Read (subscribe) and Create (publish) permissions for Platform Events.

## Audit Gotcha

Sometimes a user appears not to have object-level access but can still see a lot of data. An Administrative/General permission (such as View All Data or Manage Reports) may be involved. When investigating an incident, do not inspect only object permissions; check administrative permissions too.

## 2. Explanation

A Salesforce profile is an important container for a user's **baseline permissions and interface settings**. However, the profile is not the whole security model: Permission Sets, Permission Set Groups, sharing settings, field-level security, licenses, and elevated permissions also affect effective access.

### Profile sections — what do they control?

| Section | What it controls | Important nuance |
|---|---|---|
| App visibility / default app | Which Salesforce apps are available and which app opens by default | App visibility controls UI/navigation; it is not a substitute for record-level security |
| Connected App access | Access to connected apps through profiles/configuration where supported | Verify OAuth policies, permission sets, profiles, user assignment, and app configuration together |
| Tab settings | Default On, Default Off, or Tab Hidden | Hiding a tab is not equivalent to revoking underlying object permissions or record access |
| Object permissions | Read, Create, Edit, Delete; View All / Modify All on supported objects | CRUD controls object-level actions; sharing also determines access to individual records |
| Field-Level Security (FLS) | Whether a field can be read or edited | Edit access requires Read; do not confuse FLS with Page Layouts |
| Record types / Page Layouts | Available record types and assigned layouts | Layouts arrange or hide fields in the UI; FLS is the field-security layer |
| Login hours / IP ranges | Profile-based login restrictions | Also check org-wide/session/security policies and other controls |
| Password/session settings | Supported password and session controls | Exact controls can depend on Salesforce edition, identity setup, and org configuration |
| Administrative / general permissions | User administration, reports, dashboards, data management, and broad system capabilities | Assign and audit high-impact permissions using least privilege |

### Create vs. Read vs. Edit

- **Read:** Object-level permission to view existing records; the user still needs access to the specific record.
- **Create:** Allows creating a record, subject to required fields, validation, automation, and license constraints.
- **Edit:** Allows editing existing records, but access to the record and relevant field permissions are also required.
- **Ownership alone does not grant every action.** Being the owner does not guarantee Edit; object permissions, record access, FLS, business logic, and special constraints matter.

### Platform Events — publish vs. subscribe

Platform Events enable event-driven integrations. For example, CRM publishes `Account_Update__e`, and Billing, Warehouse, and ERP consumers subscribe to and process the event.

```mermaid
flowchart LR
    A[Salesforce CRM] -->|Publish event| B[Account Update Platform Event]
    B --> C[Billing subscriber]
    B --> D[Warehouse subscriber]
    B --> E[ERP subscriber]
```

- Platform Event **Create** permission is generally associated with publishing.
- **Read** permission is generally associated with subscribing/reading the event.
- Verify exact behavior against the event definition, API/integration path, license, and current Salesforce configuration. Do not blindly assume event permissions behave exactly like ordinary business-object CRUD.

## 3. Security Layers — Profile Alone Is Not Enough

```mermaid
flowchart TD
    A[User license and assignment] --> B[Profile + Permission Sets / Groups]
    B --> C[Object permissions and FLS]
    C --> D[Record-level sharing / OWD]
    D --> E[App, tab, layout and navigation experience]
    E --> F[Effective user experience]
```

**Note:** This is a conceptual diagram, not a strict runtime execution order. Effective access is the combined result of multiple security layers and specific permission grants.

## 4. Common Admin Audit — High-Risk Permissions

| Permission / area | Audit question |
|---|---|
| View All Data / Modify All Data | Does the user genuinely need org-wide access? |
| Object-level View All / Modify All | Should the user view or modify every record of this object? |
| Manage Users | Does the user need to create, update, or deactivate users? |
| Export Reports / report management | Can the user export or broadly share sensitive data? |
| Public dashboards/reports | Are both folder access and underlying data access intended? |
| FLS and Page Layouts | Are sensitive fields protected by FLS rather than merely hidden by a layout? |
| Connected apps / OAuth | Do the user and integration have only the required scopes and approved access? |

**Important correction:** `Manage Reports`, `View Dashboards in Public Folders`, and `Export Reports` do not all automatically grant unrestricted access to every underlying record. Actual data visibility still depends on report/dashboard behavior, folder access, running-user context, object permissions, sharing, and the specific permission. Investigate the specific permission path rather than assuming every report permission bypasses record security.

## 5. Salesforce Current Status — 2026

| Area | Current design takeaway | Admin / Architect impact |
|---|---|---|
| Profiles and Permission Sets | Profiles provide baseline settings; permission sets and groups grant additional permissions | Prefer a minimal profile and modular permission sets where practical; follow org standards |
| Object permissions and FLS | CRUD and field access are distinct from record sharing and UI layout | Audit all layers, not only the profile page |
| Tabs, apps, layouts | Primarily shape navigation and user experience; they are not a replacement for data security | Do not treat a hidden tab or removed layout field as a security boundary |
| Platform Events | Publish/subscribe permissions govern access to event channels in supported configurations | Validate Create/Read access and the actual integration principal |
| Administrative permissions | Elevated permissions can significantly broaden access or administrative capability | Review View All/Modify All, View All Data/Modify All Data, Manage Users, and report/export privileges |
| 2026 release status | This section summarizes enduring Salesforce access-design principles; it does not assert a newly released 2026 feature | Check current Salesforce Help and release notes for configuration-specific changes |

**Verification note:** No new 2026 release change is asserted here. Exact labels and behavior can vary with Salesforce UI, license, feature enablement, and org configuration.

## 6. Practical Example

A manager creates appraisal records. The manager has Create and Read on the appraisal object, while a reviewer has only Read. The reviewer can view appraisal records they are permitted to access but cannot edit them merely because they can open the record or happen to own it.

To troubleshoot access, check:
1. User license and active status.
2. Profile and Permission Sets / Permission Set Groups.
3. Object CRUD permissions.
4. Field-Level Security.
5. Record access through OWD, ownership, hierarchy, sharing rules, teams, and other applicable grants.
6. App/tab visibility and Page Layout/record type assignment.
7. Administrative or broad permissions that may change the result.

## 7. Interview Q&A

**Q1. Does hiding a tab remove access to its records?**  
Not by itself. Tab visibility primarily affects navigation. Validate object permissions, record sharing, FLS, and API access separately.

**Q2. Does Public Read/Write OWD mean a user can use an object even without object permissions?**  
No. OWD controls the record-level baseline; it does not grant missing object CRUD permissions.

**Q3. What is the difference between FLS and Page Layout?**  
FLS is a security control on field access. Page Layout controls presentation in supported UI experiences; hiding a field on a layout does not replace FLS.

**Q4. Does record ownership automatically grant Edit?**  
No. Object permissions, record-level access rules, FLS, and business logic still matter.

**Q5. What are typical Platform Event permissions?**  
Create is generally associated with publishing, and Read with subscribing/reading. Verify the exact event and integration configuration.

**Q6. If a user sees unexpected data, should the admin check only object permissions?**  
No. Check elevated permissions, sharing, report/dashboard context, FLS, app configuration, and the user's actual permission assignments.

## 8. Common Gotchas

- Treating Profile as the only source of permissions when Permission Sets and Groups also contribute.
- Assuming OWD grants object-level Read/Create/Edit/Delete.
- Assuming a hidden tab or field removed from a Page Layout secures the data.
- Forgetting FLS when troubleshooting a missing or editable field.
- Assuming all report-related permissions bypass record-level security.
- Granting broad admin permissions to solve a narrow user problem.
- Treating Platform Event Create/Read exactly like ordinary custom-object CRUD without checking event-specific behavior.

## 9. Summary

- Profiles contain important app, tab, object, field, layout, login, session, and administrative settings.
- Object permissions, FLS, and record sharing solve different security problems.
- Tab and Page Layout visibility are not substitutes for security controls.
- Platform Event Create/Read commonly map to publishing/subscribing, but verify the exact integration setup.
- Audit elevated administrative permissions and all effective grants during an access incident.

## 10. Official Salesforce References

- Salesforce Help — Profiles: https://help.salesforce.com/s/articleView?id=sf.users_profiles.htm&type=5
- Salesforce Help — Permission Sets: https://help.salesforce.com/s/articleView?id=sf.perm_sets_overview.htm&type=5
- Salesforce Architects — Record-Level Security: https://architect.salesforce.com/docs/architect/fundamentals/guide/record-level-security
- Salesforce Developers — Platform Events Developer Guide: https://developer.salesforce.com/docs/platform/pub-sub-api/guide/intro.html

## 11. No-Skip Checklist

- [x] Custom App Settings and default app visibility preserved.
- [x] Connected Apps access preserved.
- [x] Three Tab Settings options preserved.
- [x] Standard/custom object and Platform Event permissions preserved.
- [x] FLS Read/Edit behavior preserved.
- [x] Record Types and Page Layouts preserved.
- [x] Login Hours, IP Ranges, password/session settings preserved.
- [x] Administrative/general permissions preserved.
- [x] Profile + OWD relationship and appraisal Create/Read/Edit example preserved.
- [x] Platform Event publish/subscribe example and audit gotcha preserved.
- [x] Additional 2026 status table, technical clarifications, diagrams, and interview Q&A added separately.
