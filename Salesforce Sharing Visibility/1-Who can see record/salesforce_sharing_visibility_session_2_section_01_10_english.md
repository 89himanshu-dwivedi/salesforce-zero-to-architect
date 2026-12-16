# 01.10 — Profiles: Object Access (CRED), Tabs, and Role vs Profile

## 1. Your Original Content — Preserved

### Role vs Profile

| Topic | Role | Profile |
|---|---|---|
| **What it controls** | Which records users can see, in the context of hierarchy and sharing | What users can do with objects and fields |
| **How many can be assigned** | Role assignment is optional; generally, a user has one role at a time | Every user is assigned exactly one profile |
| **Can multiple users share it?** | Yes, a role can be assigned to multiple users | Yes, a profile can be assigned to multiple users |

### What does a Profile contain?

- Object Permissions (CRED)
- Field-Level Security (FLS)
- Tab Settings
- Record Type and Page Layout assignments
- App / Apex Class / Visualforce Page access
- Login Hours and IP Ranges
- Session Settings and Password Policies
- Connected App / Service Provider access, where relevant

🎓 **For the PAB exam:** Focus primarily on **Object Access** and **Field-Level Access**.

### Object Access — CRED (or CRUD)

Both terms refer to the same permission family:

- **C**reate
- **R**ead
- **E**dit (called **U**pdate in CRUD)
- **D**elete

| Permission | What is also required? |
|---|---|
| **Read** | — (base permission) |
| **Create** | Read is also required |
| **Edit** | Read is also required |
| **Delete** | Both Read and Edit are required |

Therefore, when Delete is selected, Salesforce can also select the required Read and Edit permissions.

### Standard vs Custom Profiles

- **Standard profiles** (such as System Administrator and Standard User) have many settings that cannot be directly edited.
- Common practice: **clone** a standard profile to create a custom profile when profile-level customization is required.
- Ordinary profile CRUD permissions do **not** override OWD/sharing. Object-level exceptions are `View All Records` / `Modify All Records`; organization-wide exceptions are `View All Data` / `Modify All Data`.
- A Profile provides **baseline access**. Use **Permission Sets** to grant additional permissions.

## 2. Important Clarifications

| Point | Practical meaning |
|---|---|
| **Role ≠ Profile** | A Profile defines object/field permissions and app/tool access; Role hierarchy affects record visibility. |
| **Tab visibility ≠ object permission** | Making a tab visible does not itself grant access to the object’s records. Object permissions and record access are still required. |
| **FLS is separate from CRUD** | Read access to an object does not mean every field is readable. FLS can restrict sensitive fields. |
| **Permission Sets extend access** | For additional permissions, a Permission Set or Permission Set Group is often more flexible than cloning a profile. |
| **Profile cloning is not always mandatory** | If only an extra permission is needed, a Permission Set is usually preferable. Clone a profile when baseline settings genuinely need to differ. |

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