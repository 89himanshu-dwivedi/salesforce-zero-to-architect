# Salesforce Sharing & Visibility — Session 2, Section 01.5

# 01.5 Sharing Rules — Owner-Based, Criteria-Based, and Guest User Rules (Automatic Sharing)

## 1. Your Original Content — Preserved

Sharing rules are **automatic**: when a condition matches, access is granted automatically. They **only open up access**; they never reduce it.

### Owner-Based

“Records owned by these people” → share those records. The rule is based on the owner’s role, group, or queue.

### 🔍 Criteria-Based

“Records with this field value” → share those records. The record owner does not determine whether the record matches the rule.

### 🌐 Guest User Sharing Rule

Used to grant record access to public (unauthenticated) site visitors. Read Only is the only available access level.

### Example 1 — Owner-Based Rule

```text
Rule: Compliance Team records → grant to Accounts Manager
Share records owned by : Public Group = "Compliance Team"
With                   : Role and Internal Subordinates = "Accounts Manager"
Access level           : Read Only
```

This makes Compliance Team records visible as **read-only** to the Accounts Manager and the internal roles below that role (for example, the Accounts Team Leader and Accounts Team Member, if those are the actual subordinate roles in the org).

### Example 2 — Criteria-Based Rule

```text
Rule: High-priority cases → share with Support Agents
Criteria     : Priority EQUALS High
With         : Role = "Support Agents"        <-- this role only; NOT subordinates
Access level : Read/Write
```

☝ **The difference between “Roles” and “Roles and Internal Subordinates” is a common exam topic:**

- **Roles** → users in that role only.
- **Roles and Internal Subordinates** → that role plus all roles below it.
- **Roles, Internal and Portal Subordinates** → the above plus portal/community roles, where that category is available.

### Example 3 — Site Guest User Sharing Rule

```text
Object     : Customer_Document__c
Criteria   : Show_In_Community__c EQUALS True
Share with : "Company One Site" Guest User
Access     : Read Only (the only option)
```

🚨 **Salesforce’s warning:** A guest user sharing rule can make data **publicly accessible on the internet**. Do not create one casually. Use a strict criteria field (for example, a “Show in Community” checkbox) so that only approved records are exposed.

---

## 2. Current Salesforce Status — October 2026

- Sharing rules grant **additional record access** beyond OWD; they cannot make access more restrictive than OWD.
- Owner-based rules select records by ownership. Criteria-based rules select records by field values, regardless of ownership. Access from role or territory hierarchies can still apply separately.
- Guest user sharing rules are a special criteria-based rule that grants **Read Only** access to matching records for unauthenticated visitors. Salesforce explicitly warns that matching records become accessible without login credentials.
- Salesforce’s guest-user security model keeps guest record access private by default. Guest users can receive record access only through guest user sharing rules; they cannot be granted record access through manual or Apex-managed sharing and cannot be added to public groups or queues under the enforced security model.
- The documented limit is up to **300 total sharing rules per object**, including a combined maximum of **50 criteria-based and guest-user sharing rules**, subject to object and feature availability.

## 3. Additional Points — Only What Matters

```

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