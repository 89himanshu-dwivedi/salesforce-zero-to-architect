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

### 🤝 Let's Build a Learning Community

If you find this content useful, take a moment to:

- 🔗 **Connect with me** for access to complete learning materials and additional resources.
- 📤 **Share** this content with friends, colleagues, and anyone who might benefit from it.
- ❤️ **Follow me** to stay connected and receive updates on upcoming content and learning resources.

**Your support helps us share knowledge, learn together, and grow as a community.**

---

### 🌟 Learn More. Share More. Grow Together.

*Connect | Share | Follow | Keep Learning*
