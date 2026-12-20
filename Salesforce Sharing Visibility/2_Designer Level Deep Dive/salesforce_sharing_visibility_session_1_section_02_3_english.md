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


### 🤝 Let's Build a Learning Community

If you find this content useful, take a moment to:

- 🔗 **Connect with me** for access to complete learning materials and additional resources.
- 📤 **Share** this content with friends, colleagues, and anyone who might benefit from it.
- ❤️ **Follow me** to stay connected and receive updates on upcoming content and learning resources.

**Your support helps us share knowledge, learn together, and grow as a community.**

---

### 🌟 Learn More. Share More. Grow Together.

*Connect | Share | Follow | Keep Learning*
