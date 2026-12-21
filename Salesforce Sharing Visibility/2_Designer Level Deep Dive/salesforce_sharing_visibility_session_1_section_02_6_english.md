# Salesforce Sharing & Visibility — Session 1, Section 02.6
## OWD Values Deep Dive — Private, Read Only, Read/Write, Transfer, Controlled by Parent, Full Access

> **Core principle:** Choose the least-permissive OWD that meets the business requirement, then grant justified exceptions. Available values differ by object, and broad access options must be treated carefully.

## 1. Your Original Content — Preserved

## 02.6 OWD Values Deep Dive — Private, Read Only, Read/Write, Transfer, Controlled by Parent, Full Access

| Value | Kab use karo | Risk / Note |
|---|---|---|
| Private | Jab kisi ek bhi user ko sab records nahi dikhne chahiye. Owner + upar wale hi dekhein. | Sabse safe starting point. Baad mein khol sakte ho. |
| Public Read Only | Jab sabko dekhna hai par edit nahi karna | Sales orgs mein reps ek doosre ka data dekh lenge. Aur report bhi bana lenge. |
| Public Read/Write | Collaborative data, jaise shared reference records | Koi bhi kisi ka record badal sakta hai — audit nightmare |
| Public Read/Write/Transfer | Sirf Lead aur Case | Owner na hote hue bhi ownership transfer kar sakte ho — routing/queue workflows ke liye |
| Controlled by Parent | Master-Detail ka default; kuch standard objects (Campaign Member, Contact when account-driven) | Backend mein alag share object nahi banta — access parent se derive hota hai |
| Public Full Access | Sirf Campaign | 🚨 View + Edit + Transfer + Delete + report — sabke liye |

🚨 **Public Full Access ka "100 Questions" rule:** Jab bhi koi bole "isko Public Full Access kar do", khud se 100 sawal poocho ki kyun NAHI karna chahiye. Agar unme se ek bhi valid reason mil jaye, to mat karo. Ye sabse dangerous setting hai.

### Controlled by Parent — do raaste

🔗 **Master-Detail se**  
Automatically aata hai. Detail object ka OWD Controlled by Parent hi hoga aur editable nahi hoga.

⚙ **Standard objects par manually**  
Jaise Campaign → Campaign Member, ya Contact (jab account ke through control karna ho). Yahan aap ise choose kar sakte ho.

⚠ **Exam scenario jo aata hai:** "OWD Controlled by Parent hai, ab aap sharing rule likhoge to kya hoga?"  
→ Aapko sharing rule ka option milega hi nahi (ya wo apply nahi hoga), kyunki records ka access parent se derive ho raha hai. Behind the scenes separate share row banti hi nahi.

💡 **Contact ka OWD interesting hai** — agar Contact = Controlled by Parent, to contact visibility poori tarah Account se aayegi. Agar Private/Read Only rakha, to Contact independently behave karega. Requirement ke hisaab se choose karo.

## 2. Accuracy Notes — Values Are Object-Specific

The source table is a useful memory aid, but do not memorize every row as universal:
- OWD options vary by object and org configuration. Not every object supports every value.
- `Public Read/Write/Transfer` is associated with supported objects such as Leads and Cases; verify the available choices in Setup for the exact object.
- `Public Full Access` is a special Campaign sharing setting, not a generic OWD value available for all objects.
- “Everyone can edit” still does not grant object-level Edit permission to a user who lacks it. OWD controls record access; object and field permissions remain separate.
- `Private` does not mean strictly owner-only: role hierarchy where applicable, admins, `View All`/`Modify All`, implicit access, and explicit sharing can grant access.

## 3. OWD Options — Practical Meaning

| OWD value | Practical meaning | Design caution |
|---|---|---|
| Private | Users generally access records they own or that are shared with them, plus access from hierarchy and other supported mechanisms. | Strong baseline for sensitive data; plan required exceptions. |
| Public Read Only | Users with object Read permission can see all records. | Does not grant Edit; broad visibility may expose reports and list views. |
| Public Read/Write | Users with the required object permissions can read and edit all records. | Broad record edit access increases accidental changes and audit burden. |
| Public Read/Write/Transfer | Supported for particular objects such as Lead and Case. | Adds transfer capability to broad read/write access; confirm exact object behavior. |
| Controlled by Parent | Child/detail record access derives from its parent/master. | No independent OWD baseline for the controlled record; sharing follows the parent. |
| Public Full Access | Special Campaign access level with broad capabilities, including view, edit, transfer, and delete where supported. | Highly permissive; use only when the business requirement and platform behavior justify it. |

## 4. Controlled by Parent — The Two Patterns

### A. Master-detail relationship
In a master-detail relationship, the detail record inherits access from the master. The detail object's sharing is controlled by the parent, and it does not have an independently configurable OWD. The detail object's OWD is not a setting you can freely change to Private or Public Read Only.

### B. Supported standard-object behavior
Some standard objects or relationships offer a Controlled by Parent option in their sharing settings. The exact options are object-specific. For example, Campaign Members are related to Campaigns; Contact access can be configured to follow Account access in supported configurations. Verify current Setup options and Salesforce documentation for the target org.

### Does a sharing rule work when access is Controlled by Parent?
For a detail object whose access is controlled by its master, you do not independently open access with ordinary sharing rules on that detail object; access is inherited from the parent. The correct design question is usually whether the user should have access to the parent record. Do not generalize this to every standard object relationship without checking its supported behavior.

### Does Salesforce create a separate share row?
For master-detail detail records, access is inherited from the master rather than being managed by an independent share row in the same way as an independently shared object. The exact internal implementation can vary by object; avoid assuming every `Controlled by Parent` standard-object scenario has identical storage behavior.

## 5. Campaign Full Access — Treat as an Exception

The source's “100 Questions” rule is a good governance heuristic: challenge any request for Public Full Access before implementing it.

Before approving broad Campaign access, ask:
1. Does every eligible user really need to view every Campaign?
2. Must they edit, transfer, or delete campaigns?
3. Can a more restrictive Campaign OWD plus campaign sharing meet the requirement?
4. Which users have object-level permissions to perform these actions?
5. What is the impact on campaign reporting, auditability, data quality, and downstream automation?
6. Have internal and external users been evaluated separately where applicable?

**Remember:** OWD does not override object-level permissions or field-level security. Public Full Access is broad record-level access, not a universal grant of every permission to every user.

## 6. Salesforce Current Status — 2026

### 🤝 Let's Build a Learning Community

If you find this content useful, take a moment to:

- 🔗 **Connect with me** for access to complete learning materials and additional resources.
- 📤 **Share** this content with friends, colleagues, and anyone who might benefit from it.
- ❤️ **Follow me** to stay connected and receive updates on upcoming content and learning resources.

**Your support helps us share knowledge, learn together, and grow as a community.**

---

### 🌟 Learn More. Share More. Grow Together.

*Connect | Share | Follow | Keep Learning*
