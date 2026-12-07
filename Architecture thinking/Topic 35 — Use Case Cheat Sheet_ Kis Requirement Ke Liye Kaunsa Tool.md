# Topic 35 · Use Case Cheat Sheet — Kis Requirement Ke Liye Kaunsa Tool

> **Exam se pehle quick revision:** Requirement dekho → declarative capability check karo → agar capability/UX/complexity fit nahi hoti, tab programmatic approach choose karo.

---

# 35.1 Declarative Use Cases

## Requirement → Tool Mapping

| Requirement | Recommended Tool — 2026 | Why / Notes |
|---|---|---|
| Record change hone par record create/update karna | **Record-Triggered Flow** | Modern Salesforce automation |
| Record create/update/delete hone par automation chalana | **Record-Triggered Flow** | Flow record changes par automatically run kar sakta hai |
| Field ki value change hone par record delete karna | **Record-Triggered Flow** | Flow can perform Delete Records action |
| Custom criteria ke basis par records/users ko assign karna | **Flow** | Decision + Get Records + Update Records |
| Customised record pages | **Lightning App Builder + Lightning Pages + Dynamic Forms + Components** | UI customization |
| Wizard banana | **Screen Flow** | Multi-screen guided experience |
| Ek field bhare to doosra bhi bharna zaroori ho | **Validation Rule** | Declarative validation |
| Discount apply hone par Opportunity approval me bhejna | **Approval Process / Flow + Approval action, depending on design** | Approval requirement ke according |
| Related record ke fields se calculation dikhana | **Formula Field** | Cross-object formula/reference where supported |
| Related records ka count dikhana | **Roll-Up Summary** | Native roll-up requires Master-Detail |
| Lookup relationship par roll-up chahiye | **Flow / Apex / DLRS** | Standard Roll-Up Summary unavailable |
| Record clone karna including related records | **Flow** | Parent + child records can be handled declaratively |
| Scheduled automation | **Schedule-Triggered Flow / Scheduled Paths** | Requirement ke according |
| User ko guided data-entry experience dena | **Screen Flow** | Wizard-style UI |
| Multiple records process karna | **Flow collection/loop** | Volume and complexity ke according design |
| Custom notification/post-action | **Flow** | Available Flow actions ke through |

Salesforce ke current documentation ke according Record-Triggered Flow records ke **create, update aur delete** events par run kar sakta hai.

---

# 35.1.1 Original Point — Record Change → Create/Update

### Old Material

```text
Process Builder / Flow
```

### 2026 Answer

```text
Record-Triggered Flow
```

Example:

```text
Account Rating changes
        ↓
Record-Triggered Flow
        ↓
Update Account fields
        ↓
Create Task
        ↓
Send notification
```

### Architect Point

Aaj ke new implementation me **Process Builder select mat karo**.

Salesforce states that Process Builder support and updates ended on **December 31, 2025**. Existing processes continue to run, but Salesforce recommends Flow Builder and provides Migrate to Flow.

---

# 35.1.2 Field Change → Record Delete

### Requirement

> “Agar Status = Cancelled ho jaye, related temporary record delete kar do.”

### Solution

**Record-Triggered Flow**

```text
Record Updated
      ↓
Decision
      ↓
Status = Cancelled?
      ↓
Delete Records
```

Ye important hai because older declarative automation tools ke comparison me Flow ka capability set significantly broader hai.

### Exam Memory

> **Delete record declaratively → Think Flow.**

---

# 35.1.3 Custom Criteria → Assignment

Example:

```text
Account Priority
      ↓
Decision
 ┌────┼────┐
High Medium Low
 ↓      ↓     ↓
Queue1 Queue2 Queue3
```

### Tool

# 🚀 Connect, Share & Follow for Complete Learning Materials

**Want to explore the complete material, detailed notes, practical examples, and additional learning resources?**

Let's connect and grow together! 🤝

I regularly share valuable learning materials, technical insights, practical knowledge, and resources designed to help you strengthen your skills and expand your understanding.

### 📚 Get Access to Complete Materials
- 📖 **Detailed Notes:** Access comprehensive notes covering important concepts and topics.
- 💡 **Practical Examples:** Learn through real-world scenarios, use cases, and hands-on examples.
- 🛠️ **Technical Resources:** Explore useful tools, guides, and additional learning resources.
- 🚀 **Continuous Learning:** Stay updated with new content, insights, and knowledge.

### 🤝 Let's Build a Learning Community

If you find this content useful, take a moment to:

- 🔗 **Connect with me** for access to complete learning materials and additional resources.
- 📤 **Share** this content with friends, colleagues, and anyone who might benefit from it.
- ❤️ **Follow me** to stay connected and receive updates on upcoming content and learning resources.

**Your support helps us share knowledge, learn together, and grow as a community.**

---

### 🌟 Learn More. Share More. Grow Together.

*Connect | Share | Follow | Keep Learning*

---