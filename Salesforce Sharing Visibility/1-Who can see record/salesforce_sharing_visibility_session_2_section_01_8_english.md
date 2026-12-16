# 01.8 — Role Hierarchy: Access Upward, Not to Siblings

## 1. Your Original Content — Preserved

Go to **Setup → Users → Roles**. Role hierarchy is primarily designed for **data access**; it does not have to mirror the company’s actual organizational chart exactly.

🏆 **Design mindset:** When creating a role, ask, “Whose data should this user be able to see?” Do not base the role only on job title.

### Sample Hierarchy

```text
                    CEO
                     |
        +------------+------------+
        |                         |
   Support Director             CFO
        |
   Support Manager
        |
   Support Agents
        |
   Support Associates
```

### Who can see whose Cases?

| User | Can see | Cannot see |
|---|---|---|
| **CEO** | Cases owned by users below them, through applicable hierarchy access | — |
| **Support Manager** | Cases owned by Support Agents and Support Associates | Other Support Managers (siblings), and Support Director/CEO/CFO cases unless separately shared |
| **Support Agent** | Cases owned by Support Associates | Cases owned by other Support Agents (same role = peers), unless separately shared |

⚠️ **Common exam trap:** Users in the same role do not automatically see one another’s records. Peer-to-peer access requires a Sharing Rule, Public Group sharing, team access, or another suitable sharing mechanism. Role hierarchy normally provides vertical access—users higher in the hierarchy can gain access to records owned by users below them.

**Important condition:** Hierarchy-based access applies when enabled/applicable for the relevant object and configuration. For standard objects, hierarchy access is generally built in and always enabled; for eligible custom objects, the setting can be disabled.

## 2. Important Clarifications

| Point | Practical meaning |
|---|---|
| **Role hierarchy does not grant every permission** | It extends record-level access; the user still needs the required object permissions and field access. |
| **Sibling roles are peers** | Users in the same role or parallel branches do not gain access to one another’s records just because of the hierarchy. |
| **The hierarchy can differ from the HR org chart** | Design roles around data-visibility requirements; job title alone is not enough. |
| **The custom-object setting has constraints** | `Grant Access Using Hierarchies` can be disabled for eligible custom objects, subject to relationship and configuration constraints. |

## 3. Quick Flow

```mermaid
flowchart TD
    A[User cannot see a record] --> B{Is the owner below the user in the hierarchy?}
    B -->|Yes| C{Is hierarchy access enabled/applicable?}
    C -->|Yes| D[Check object permissions and FLS]
    C -->|No| E[Use Sharing Rule, Group, Team, or another sharing method]
    B -->|No, peer/sibling| E
    D --> F[Confirm effective access]
    E --> F
```

## 4. Interview Q&A

**Q1. Can users in the same role see one another’s records?**  
**Answer:** Not automatically. Peer access requires a Sharing Rule, Public Group, team, or another sharing mechanism.

**Q2. What is the primary purpose of role hierarchy?**  
**Answer:** To allow managers and users higher in the hierarchy to access records owned by users below them, subject to object configuration and permissions.

**Q3. Must the role hierarchy exactly match the company org chart?**  
**Answer:** No. It should be designed around the business’s data-access requirements.

**Q4. If the CEO is at the top of the role hierarchy, can the CEO automatically see every record in the org?**  
**Answer:** The CEO can gain hierarchy-based access to records owned by users below them, but “every record in the org” depends on additional access paths, ownership situations, and object permissions. `View All Data` is a separate organization-wide permission.

**Q5. Does hierarchy access remove the need for object permissions or FLS?**  
**Answer:** No. Record access, object permissions, and field-level security are separate layers.

## 5. Short Summary

- Role hierarchy is designed around **data access**, not simply job titles.
- Hierarchy-based access is mainly **vertical**; peers/siblings do not get automatic access.
- Use Sharing Rules, Public Groups, Teams, or another suitable mechanism for peer access.
- Object permissions and FLS are still required.
- `Grant Access Using Hierarchies` can be configurable for eligible custom objects.

## 6. Official References

- [Salesforce Help — Controlling Access Using Hierarchies](https://help.salesforce.com/s/articleView?id=sf.security_controlling_access_using_hierarchies.htm&language=en_US&type=5)
- [Salesforce Help — Roles](https://help.salesforce.com/s/articleView?id=sf.admin_userprofiles.htm&language=en_US&type=5)
- [Salesforce Architects — Platform Sharing Architecture](https://architect.salesforce.com/docs/architect/fundamentals/guide/platform-sharing-architecture.html)
