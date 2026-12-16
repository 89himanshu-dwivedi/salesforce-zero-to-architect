# 01.10 — Profiles: Object Access (CRED), Tabs, and Role vs Profile

## 1. Your Original Content — Preserved

### Role vs Profile

| Topic | Role | Profile |
|---|---|---|
| **What it controls** | Which records users can see, in the context of hierarchy and sharing | What users can do with objects and fields |
| **How many can be assigned** | Role assignment is optional; generally, a user has one role at a time | Every user is assigned exactly one profile |
| **Can multiple users share it?** | Yes, a role can be assigned to multiple users | Yes, a profile can be assigned to multiple users |

### What does a Profile contain?

- Object Permissions (CRED)
- Field-Level Security (FLS)
- Tab Settings
- Record Type and Page Layout assignments
- App / Apex Class / Visualforce Page access
- Login Hours and IP Ranges
- Session Settings and Password Policies
- Connected App / Service Provider access, where relevant

🎓 **For the PAB exam:** Focus primarily on **Object Access** and **Field-Level Access**.

### Object Access — CRED (or CRUD)

Both terms refer to the same permission family:

- **C**reate
- **R**ead
- **E**dit (called **U**pdate in CRUD)
- **D**elete

| Permission | What is also required? |
|---|---|
| **Read** | — (base permission) |
| **Create** | Read is also required |
| **Edit** | Read is also required |
| **Delete** | Both Read and Edit are required |

Therefore, when Delete is selected, Salesforce can also select the required Read and Edit permissions.

### Standard vs Custom Profiles

- **Standard profiles** (such as System Administrator and Standard User) have many settings that cannot be directly edited.
- Common practice: **clone** a standard profile to create a custom profile when profile-level customization is required.
- Ordinary profile CRUD permissions do **not** override OWD/sharing. Object-level exceptions are `View All Records` / `Modify All Records`; organization-wide exceptions are `View All Data` / `Modify All Data`.
- A Profile provides **baseline access**. Use **Permission Sets** to grant additional permissions.

## 2. Important Clarifications

| Point | Practical meaning |
|---|---|
| **Role ≠ Profile** | A Profile defines object/field permissions and app/tool access; Role hierarchy affects record visibility. |
| **Tab visibility ≠ object permission** | Making a tab visible does not itself grant access to the object’s records. Object permissions and record access are still required. |
| **FLS is separate from CRUD** | Read access to an object does not mean every field is readable. FLS can restrict sensitive fields. |
| **Permission Sets extend access** | For additional permissions, a Permission Set or Permission Set Group is often more flexible than cloning a profile. |
| **Profile cloning is not always mandatory** | If only an extra permission is needed, a Permission Set is usually preferable. Clone a profile when baseline settings genuinely need to differ. |

## 3. Quick Flow

```mermaid
flowchart TD
    A[User needs access] --> B[Profile: baseline permissions]
    B --> C[Check object CRUD/CRED]
    C --> D[Check Field-Level Security]
    D --> E[Check record access: OWD, hierarchy, sharing]
    E --> F[Check tab, app, record type, and page access]
    F --> G[Grant extra permissions with Permission Set when suitable]
```

## 4. Interview Q&A

**Q1. What is the main difference between a Role and a Profile?**  
**Answer:** A Profile defines what actions a user can perform (object/field/app permissions); Role hierarchy affects record visibility.

**Q2. Is a Role mandatory for every user?**  
**Answer:** No. Role assignment can be optional. Every user must have one Profile.

**Q3. Does making a tab visible grant object access?**  
**Answer:** No. Tab visibility controls navigation; object permissions and record-level access are separate requirements.

**Q4. Which permissions are required with `Delete`?**  
**Answer:** Under Salesforce permission dependencies, Read and Edit may also be required/selected.

**Q5. How would you grant extra access instead of changing a standard profile?**  
**Answer:** I would usually assign a Permission Set. I would consider cloning the standard profile when baseline profile settings need to differ.

**Q6. Can a Profile override OWD Private?**  
**Answer:** Ordinary CRUD permissions cannot. `View All Records` / `Modify All Records` are object-level sharing exceptions; `View All Data` / `Modify All Data` are organization-wide exceptions.

## 5. Short Summary

- **Profile = baseline permissions; Role = hierarchy-based record visibility.**
- Every user needs exactly one Profile; Role assignment can be optional.
- CRED/CRUD = Create, Read, Edit/Update, Delete.
- Tab visibility, object permissions, FLS, and record access are separate layers.
- Permission Sets are usually preferred for extra access; clone a profile only when baseline settings must differ.

## 6. Official References

- [Salesforce Help — Profiles](https://help.salesforce.com/s/articleView?id=sf.users_profiles.htm&language=en_US&type=5)
- [Salesforce Help — Object Permissions](https://help.salesforce.com/s/articleView?id=sf.users_profiles_object_perms.htm&language=en_US&type=5)
- [Salesforce Help — Permission Sets](https://help.salesforce.com/s/articleView?id=sf.perm_sets_overview.htm&language=en_US&type=5)
- [Salesforce Architects — Platform Sharing Architecture](https://architect.salesforce.com/docs/architect/fundamentals/guide/platform-sharing-architecture.html)
