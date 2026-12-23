# Salesforce Sharing & Visibility — Session 1, Section 02.8

# Price Book and User Object — Two Special OWD Cases

## 1. Your Original Content — Preserved

### 💵 Price Book Access

| Level | Meaning |
|---|---|
| **Use** | All users can view the price book and add its products to Opportunities. |
| **View Only** | Users can view the price book, but cannot use it on an Opportunity. |
| **No Access** | The price book is not visible, and users cannot report on it. Access is available only if someone manually shares it (and the user has Edit on Opportunity). |

💡 **Design pattern:** Keep `No Access` as the baseline, then unlock only the price books for specific regions/business units through manual sharing or sharing. This is common in multi-country organizations.

### 👤 User Object Access

| Level | Meaning |
|---|---|
| **Private** | A user can read only their own user record and records of users below them in the role hierarchy. Other users are not visible. |
| **Public Read Only** | Everyone can view one another’s user records, open detail pages, find users in lookups, and transfer record ownership. |

⚠ **Side effect of Private:** User lookups can become incomplete—people may be unable to assign work to one another, and finding queue/team members can become difficult. Therefore, Public Read Only is a good fit for roughly 90% of organizations in practice; use Private when the user directory genuinely must be hidden (for example, in multi-tenant or community-heavy organizations).

---

## 2. Easy Explanation and Technical Clarifications

### 2.1 The three special Price Book access levels

Price Book OWD does not use the usual record OWD values such as `Private / Public Read Only / Public Read/Write`. Its special levels are:

| Level | Visibility | Use on Opportunity | Reporting |
|---|---|---|---|
| **Use** | Price books are visible | Products can be added to Opportunities | Users can report on visible price-book data |
| **View Only** | Price books are visible | Adding products may require Opportunity Edit permission or a manually granted `Use` access; validate the exact org setup | Users can view and report on price books |
| **No Access** | Hidden by default | Cannot use by default | Cannot report through default access |

**Important nuance:** Current Salesforce Help says users with `View Only` can view and report on price books. Adding products to Opportunities is allowed for users with the relevant Opportunity Edit permission or users manually granted `Use` access. With `No Access`, selected price books can be shared manually. Some Price Book sharing configuration flows depend on Salesforce Classic.

**Recommended multi-region pattern**
1. Set Price Book OWD to `No Access` (or `View Only`, depending on policy).
2. Identify price books by region/business unit.
3. Grant the required access only to authorized users, roles, groups, or territories.
4. Test that users cannot see unauthorized price books and can add Opportunity products from authorized price books.
5. Audit **Edit on Price Books** on profiles and permission sets: this permission can grant access to all price books regardless of OWD.

### 2.2 User Object OWD

User-record visibility determines who can find employees, partners, or customer users in search, lookups, list views, and detail pages. This is not just profile-page visibility; it also affects finding users and assigning records.

| Setting | Practical meaning | Typical fit |
|---|---|---|
| **Private** | Users can read their own record and user records below them in the role hierarchy; additional access may come from sharing or permissions. | When restricting the user directory is a genuine requirement. |
| **Public Read Only** | Users can see other users' records; users can appear in lookups, search, list views, and ownership operations. | Common internal employee directory and assignment workflows. |

**Important:** Salesforce Help says the default User OWD is generally `Public Read Only` for internal access and `Private` for external access. External access must be equally or more restrictive than internal access. The `View All Users` permission grants read access to all user records regardless of sharing settings; users with `Manage Users` automatically receive `View All Users`.

### 2.3 How to treat the “~90% of organizations” claim

This is a practical estimate in the original notes, not an official Salesforce statistic. Do not treat it as a universal rule. Public Read Only can improve usability, but it must be evaluated against external-user privacy, tenant isolation, customer/partner visibility, and least-privilege requirements.

---

## 3. Salesforce Current Status — 2026

| Status / update | Meaning | Practical admin impact |
|---|---|---|
| Official Help continues to document `Use`, `View Only`, and `No Access` for Price Books | Price Books have a special access model, distinct from normal OWD values. | Design region/business-unit access with selective price-book sharing. |
| Salesforce Help article published **June 21, 2026** warns about the Price Book `Edit` permission | Users with Edit on Price Books can access all price books even if OWD is `No Access`. | Audit `Edit on Price Books` in profiles and permission sets using least privilege. |
| Official User Sharing documentation supports `Private` and `Public Read Only` | User records have limited OWD choices; internal and external defaults differ. | Review internal and external access separately. |
| Salesforce Help documents `View All Users` | This permission grants read access to all user records regardless of sharing settings. | Assign narrowly; also review users who have `Manage Users`. |
| No broader 2026 change to these two access models was verified in the sources checked | The verified update for this section is primarily a security caveat and current Help behavior. | Recheck release notes during implementation; do not claim an unverified new feature. |

---

## 4. Decision Flow (Mermaid)

```mermaid
flowchart TD
    A[Choose access model] --> B{Price Book or User?}
    B -->|Price Book| C{Who needs access?}
    C -->|Everyone can use| D[Use]
    C -->|View/report only by default| E[View Only]
    C -->|Only selected regions or teams| F[No Access baseline + selective sharing]
    F --> G[Audit Edit on Price Books]
    B -->|User| H{Must users see the directory?}
    H -->|Normal internal assignment and search| I[Public Read Only]
    H -->|Directory must be restricted| J[Private + explicit access design]
    I --> K[Check external OWD and View All Users]
    J --> K
```

---

## 5. Interview Q&A / Exam Traps

**Q1. What are the special Price Book OWD levels?**  
`Use`, `View Only`, and `No Access`.

**Q2. How would you restrict price books by region in a multi-country organization?**  
Use `No Access` as the baseline and selectively share the required price books with authorized users/groups/roles/territories. Also audit `Edit on Price Books`, which can grant access to all price books.

**Q3. Does `View Only` mean users cannot report on price books?**  
No. Official Help says users can view and report on price books. Adding products to Opportunities may require the relevant Opportunity Edit permission or manually granted `Use` access.

**Q4. What can happen if User OWD is set to `Private`?**  
Users may not be able to find other users in search/lookups unless access is available. Assignment, ownership-change, and team workflows can be affected.

**Q5. Does `Public Read Only` mean every user has access to everything in Salesforce?**  
No. It controls visibility/read access for User records; it is not blanket object, field, or system permission. Other permissions and external sharing controls still matter.

**Q6. Is `No Access` Price Book OWD enough by itself?**  
Not necessarily. Check `Edit on Price Books`; Salesforce Help warns that this permission can grant access to all price books regardless of OWD.

**Q7. Is “90% of organizations use Public Read Only” an official Salesforce statistic?**  
No. It is a practical estimate from the source notes, not a verified official statistic.

---

## 6. Practical Admin Checklist

- [ ] Create a business/region matrix for Price Book access.
- [ ] Choose `No Access`, `View Only`, or `Use` according to the business requirement.
- [ ] Audit `Edit on Price Books` in profiles and permission sets.
- [ ] Test authorized and unauthorized Price Books with representative users.
- [ ] Review internal and external User OWD separately.
- [ ] Review `View All Users` and `Manage Users` permissions using least privilege.
- [ ] Test user lookup, assignment, ownership changes, and team workflows.
- [ ] Validate tenant-isolation and privacy requirements for external/community scenarios.

---

## 7. Summary

- **Price Book:** `Use` = view and use on Opportunities; `View Only` = view/report; `No Access` = hidden by default, selectively share as needed.
- **Price Book security gotcha:** `Edit on Price Books` can expose all price books regardless of OWD.
- **User:** `Public Read Only` supports common internal directory/search/assignment workflows; `Private` is appropriate when user-record visibility must be restricted.
- **Do not treat “90%” as a universal rule.** Decide based on privacy, external access, and least privilege.

## 8. Official References

1. [Salesforce Help — Organization-Wide Default Access Settings](https://help.salesforce.com/s/articleView?id=sharing_model_fields.htm&language=en_US&type=5)
2. [Salesforce Help — User Sharing Considerations](https://help.salesforce.com/s/articleView?id=security_sharing_users_concept.htm&language=en_US&type=0)
3. [Salesforce Help — Set the Org-Wide Sharing Defaults for User Records](https://help.salesforce.com/s/articleView?id=platform.security_sharing_owd_users.htm&language=en_US&type=5)
4. [Salesforce Help — Users Can See Price Books They Don't Have Access To (published June 21, 2026)](https://help.salesforce.com/s/articleView?id=000386177&language=en_US&type=1)
5. [Salesforce Trailhead — Control Access to Price Books and Products](https://trailhead.salesforce.com/content/learn/projects/manage-products-prices-quotes-orders/control-access-price-books-products)

## 9. No-Skip Checklist

- [x] Original Price Book access table retained.
- [x] Original multi-country design pattern retained.
- [x] Original User Object access table retained.
- [x] Original Private side-effect and “~90%” statement retained and clearly qualified.
- [x] 2026 status table included.
- [x] Practical recommendations, interview Q&A, checklist, and official sources added separately.
