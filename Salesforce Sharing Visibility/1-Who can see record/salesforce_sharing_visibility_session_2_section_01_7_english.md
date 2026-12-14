# 01.7 — Manual Sharing: Sharing an Individual Record

## 1. Your Original Content — Preserved

Sharing Rules are automatic. Sometimes, however, access is needed for **one specific record** and one specific person. In that case, manual sharing through the record page's **Sharing** action can be useful.

### Who can manually share a record?

| Person | When can they share? |
|---|---|
| **Record Owner** | Can share their own record. |
| **System Administrator** | With the `Modify All Data` permission. |
| **User with full access** | A user with full access to the record, such as Read/Write/Transfer where supported and applicable. |
| **User above the owner** | A user above the owner in the role hierarchy who has access to the record. |

### With whom can a record be shared?

- 👤 **User**
- 🏆 **Role**
- 👥 **Public Group**

A manual share can create a row in the backend share table/object (for example, `AccountShare`) with **RowCause = `Manual`**.

⚠️ **Important gotcha:** When record ownership changes, standard manual shares are generally removed. After an ownership transfer, re-establish any required access using sharing rules, teams, groups, or another supported durable sharing mechanism.

## 2. Important Clarifications

| Point | Why it matters |
|---|---|
| **Manual sharing is an exception, not a scalable default** | It is useful for one-off access. For repeated or business-wide access, prefer sharing rules, teams, or another maintainable model. |
| **Ownership-change behaviour** | Standard manual shares are generally removed during ownership transfer. Custom Apex-managed sharing can behave differently when it uses a custom Row Cause on supported custom objects. |
| **Share-table details vary by object** | `AccountShare` is an Account example. Not every object has the same share table or supports manual sharing; check the object-specific Salesforce documentation. |
| **UI options depend on access and configuration** | The Sharing action, recipients, and access levels can vary with the org setup, object, user permissions, and record context. |

## 3. Quick Flow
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