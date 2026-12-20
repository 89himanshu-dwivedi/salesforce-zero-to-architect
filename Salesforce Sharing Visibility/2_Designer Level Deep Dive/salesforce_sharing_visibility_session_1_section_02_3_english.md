# Salesforce Sharing & Visibility — Session 1, Section 02.3
## User Licenses — The First Boundary for Sharing

> **Core principle:** A user license defines the maximum functionality that may be available to a user. Profiles and permission sets configure permissions within that licensed functionality; OWD and sharing control record-level access.

## 1. Your Original Content — Preserved

## 02.3 User Licenses — Sharing ki Sabse Pehli Deewar (jo license nahi deta, wo share bhi nahi hoga)

Har user ke paas ek **license** hota hai, aur wahi decide karta hai ki **kaun se apps, tabs aur objects** tak wo pahunch bhi sakta hai ya nahi.

🔒  
**1 — License**  
Kya cheez exist bhi karti hai user ke liye?  
⟶  
**2 — Profile / Perm Set**  
Us object par kya kar sakte ho?  
⟶  
**3 — OWD + Sharing**  
Kaun se records dikhenge?

**Sharing sirf usi feature/object par apply hoti hai jiska access license de raha ho.**  
Agar license Account / Contact / Case ka access hi nahi deta, to us object par **sharing rule likhne ka koi matlab hi nahi** — user wo object dekh hi nahi sakta.

Teenon layers ko **upar se neeche** paas karna zaroori hai. Ek bhi layer band = access nahi.

### Designer ki responsibility

- Naya org set up karte waqt **license types ki proper study** karo — ye ek architecture decision hai, procurement decision nahi.
- Sabko sabse mehenga license de dena **kaam to kar jayega**, par ye **optimized solution nahi** hai (cost + governance dono kharab).
- Architect / solution designer ka role hai **license mix recommend karna** — kaun Sales Cloud, kaun Platform, kaun Community, kaun Chatter.

💡

Sales Cloud user ko alag apps/objects dikhenge, Platform user ko alag, Chatter user ko bilkul alag. Sharing design karne se **pehle** license map bana lo.

## 2. Explanation: The Three Gates

| Gate | Main question | What it controls |
|---|---|---|
| User license (+ any required permission-set or feature license) | Is this functionality/object within the user's licensed entitlement? | Maximum eligible functionality and supported permissions |
| Profile + Permission Sets / Permission Set Groups | Which licensed actions can this user perform? | Object permissions (Read/Create/Edit/Delete), field permissions, app/feature permissions |
| OWD + sharing | Which records can the user access, and at what record level? | Default record access and additional record-level grants |

A record-sharing grant cannot create an object entitlement that the user's license does not support. Conversely, object-level Read/Edit permission does not automatically make every record visible; record-level access is evaluated separately.

```mermaid
flowchart TD
    A[Choose user license] --> B{Is required object or feature supported?}
    B -- No --> C[Choose a suitable license or supported entitlement]
    B -- Yes --> D[Configure profile and permission sets]
    D --> E{Required object and field permissions granted?}
    E -- No --> F[Fix object / field permissions]
    E -- Yes --> G[Configure OWD and sharing]
    G --> H[Test effective access with a representative user]
```

## 3. Important Nuance: Do Not Overgeneralize Object Availability

A license does not simply mean “all standard objects” or “no standard objects.” Exact entitlement depends on the specific license, product, edition, add-ons, and sometimes Permission Set Licenses (PSLs).

| Example license family | General positioning | Design caution |
|---|---|---|
| Salesforce / full CRM | For users who need broad standard CRM and custom-app functionality | Still apply least-privilege object, field, and record access |
| Salesforce Platform | For custom-app/platform use without the full standard CRM entitlement | Some core objects such as Accounts and Contacts may be available, while objects such as Leads, Opportunities, and Campaigns have historically been excluded from the standard Platform entitlement; verify the current license and any add-on/PSL combination |
| Chatter-only / collaboration-focused licenses | For users who mainly need collaboration functionality | Do not assume full CRM object access |
| Experience Cloud external-user licenses | For external users accessing site/community functionality | Available objects and sharing mechanisms depend on the exact external license type and configuration |

**Correction to the shorthand in the original notes:** Do not assume every license lacking full CRM access also lacks Account, Contact, or Case access. For example, Salesforce Help documents some Platform licenses as including Accounts and Contacts, while not entitling users to certain CRM objects such as Opportunities and Leads. Check the exact current license matrix for the org before designing sharing.

## 4. Designer Responsibility — A Practical License-Mapping Exercise

Before designing sharing, create a role-to-license matrix. Validate each persona against actual job tasks rather than job title alone.

| Persona / job need | Validate before selecting license |
|---|---|
| Sales representative | Leads, Accounts, Contacts, Opportunities, activities, reports, forecasting needs |
| Service agent | Cases, Accounts/Contacts, service console and knowledge needs |
| Internal custom-app user | Required custom objects, any required standard objects, reports/dashboards, automation |
| External customer or partner | Required Experience Cloud capabilities, account/contact relationship, external sharing model |
| Collaboration-only user | Chatter/collaboration needs versus actual CRM data access |

Then test:
1. Required objects and features are supported by the assigned license/entitlements.
2. Object and field permissions are granted only where needed.
3. OWD is appropriate for the object's record sensitivity.
4. Sharing rules, teams, roles, and other mechanisms grant only the required record access.
5. The user can complete real tasks without receiving unnecessary access.

## 5. Salesforce Current Status — 2026

| Status / update | What it means | Practical admin impact |
|---|---|---|
| Current Salesforce Help states that every user requires one user license, which establishes a baseline level of available functionality. | A license is a prerequisite, not a replacement for permission configuration. | Confirm the license entitlement before troubleshooting a missing object or feature. |
| Salesforce documents Permission Set Licenses and feature licenses as ways to add eligible functionality beyond the base user license. | Some capabilities require additional entitlements; a normal permission set alone cannot bypass licensing. | Validate user license + PSL/feature license + permission assignment as a combined set. |
| Salesforce distinguishes seat-based and login-based licensing for supported license types. | Cost optimization may depend on frequency of access, not only the user's role. | Model regular versus occasional users and check the applicable contract/SKU. |
| Current Salesforce documentation describes Salesforce Platform users as having access to core platform functionality including Accounts and Contacts, while some CRM objects such as Leads and Opportunities are not included in the standard Platform entitlement. | “Platform user cannot access Account/Contact/Case” is too broad; entitlement is license-specific. | Check the exact current license, edition, add-ons, and PSLs before promising access. |
| **No specific 2026 release change to the three-layer principle was verified in the official references checked for this section.** | The table summarizes current documented licensing behavior, not an invented release update. | Revalidate the org's purchased SKUs and current Salesforce license matrix before procurement or migration. |

## 6. Interview Q&A

**Q1. Can a sharing rule grant access to an object the user's license does not support?**  
No. Sharing controls record access for supported functionality; it does not override license entitlements.

**Q2. A user has Read on an object in a permission set, but the object still cannot be assigned or accessed. What should you check?**  
Check the user's base license and any required Permission Set License or feature license, then verify object permissions and app/tab visibility.

**Q3. Does a Salesforce Platform license mean the user cannot access Accounts or Contacts?**  
Not as a blanket rule. Salesforce documentation lists Accounts and Contacts among core platform functionality for the Platform license, while some CRM objects such as Leads and Opportunities are excluded from the standard entitlement. Verify the exact current license combination.

**Q4. Does object Read permission mean the user can see every record?**  
No. Object permission allows the user to read records they are authorized to access. OWD and sharing determine record-level visibility, subject to other security controls.

**Q5. Why shouldn't every user receive the most expensive full CRM license?**  
It can create unnecessary cost and over-entitlement. Match licenses to actual duties and validate the required object/feature set.

**Q6. What should a designer deliver before sharing configuration begins?**  
A persona-to-license matrix listing required objects, features, permission-set/feature entitlements, record-access needs, and validation tests.

## 7. Summary

- **License first:** establishes the functionality the user is entitled to use.
- **Profile / Permission Sets next:** configure actions and object/field permissions within licensed boundaries.
- **OWD + sharing last:** determine which records are visible or editable.
- Sharing cannot bypass licensing or create unsupported object access.
- Never generalize object availability across all Platform, Chatter, or Experience Cloud licenses.
- Choose the least-cost license that fully supports the user's legitimate tasks, then apply least privilege.
- Validate the actual license/SKU/PSL combination against current Salesforce documentation.

## 8. Official References

1. [Salesforce Help — User Licenses](https://help.salesforce.com/s/articleView?id=platform.users_understanding_license_types.htm&language=en_US&type=5)
2. [Salesforce Help — Standard User Licenses](https://help.salesforce.com/s/articleView?id=platform.users_license_types_available.htm&language=en_US&type=5)
3. [Salesforce Help — Licenses Overview](https://help.salesforce.com/s/articleView?id=001115646&language=en_US&type=1)
4. [Salesforce Help — Manage User Access](https://help.salesforce.com/s/articleView?id=xcloud.security_user_access_overview.htm&language=en_US&type=5)
5. [Salesforce Trailhead — Understand How Licenses Work](https://trailhead.salesforce.com/content/learn/modules/salesforce-licensing/understand-how-licenses-work)
6. [Salesforce Trailhead — Give Users the Functionality They Need](https://trailhead.salesforce.com/content/learn/modules/salesforce-licensing/give-users-the-functionality-they-need)
7. [Salesforce Help — Standard User Licenses (license listing)](https://help.salesforce.com/s/articleView?id=users_license_types_available.htm&language=en_US&type=0)
