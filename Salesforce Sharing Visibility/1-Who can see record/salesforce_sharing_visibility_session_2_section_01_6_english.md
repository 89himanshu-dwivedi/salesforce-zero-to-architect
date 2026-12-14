# 01.6 — Sharing Overrides: View All Data / Modify All Data

## 1. Your Original Content — Preserved

The **Sharing Overrides** section appears near the bottom of the Sharing Settings page, but the actual permissions are configured through a **Profile or Permission Set**.

| Permission | Scope | Effect |
|---|---|---|
| **View All** | One specific object | Read all records for that object, regardless of OWD/sharing |
| **Modify All** | One specific object | Read, edit, and delete records for that object; transfer/approval actions may also be available on supported objects |
| **View All Data** | Entire org | Organization-wide data access, ignoring sharing settings |
| **Modify All Data** | Entire org | Organization-wide data modification access, ignoring sharing settings |

⚠️ These permissions bypass the sharing model. Records can remain accessible even when OWD is `Private` and no sharing rule grants access. Assign them only when justified by a clear administrative or business need because they create audit and compliance risks.

💡 **Remember:** Ordinary object permissions—Read, Create, Edit, and Delete—do not override OWD. `View All Records` / `Modify All Records` are object-level exceptions; `View All Data` / `Modify All Data` are organization-wide exceptions.

## 2. Important Clarifications / Current Salesforce Guidance

| Point | Practical meaning |
|---|---|
| **Prefer least privilege** | If access is needed for only one object, consider `View All Records` / `Modify All Records` rather than granting organization-wide permissions. |
| **Field-Level Security (FLS) still matters** | These permissions override sharing, but they do not normally override field permissions. Continue to protect sensitive fields with FLS. |
| **Scope of “Modify All”** | It provides broad control over records for the object; transfer and approval capabilities may also apply on supported objects. Check Salesforce documentation for object-specific support. |
| **The Sharing Overrides list is not complete for Permission Sets** | The related list can show profile overrides, but it does not display overrides granted through permission sets. Audit assigned permission sets and Object Access as well. |
| **System permissions can enable many object permissions** | Enabling `View All Data` / `Modify All Data` can automatically grant numerous object permissions. Review the full impact before assigning them. |

## 3. Quick Decision Flow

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