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