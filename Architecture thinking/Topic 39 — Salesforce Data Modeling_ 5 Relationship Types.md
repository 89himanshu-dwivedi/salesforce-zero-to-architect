# 🧩 Topic 39 — Data Modeling
## Salesforce Ke 5 Relationship Types

Salesforce Data Model samajhna **Senior Developer → Lead → Architect** journey ka core topic hai.

Salesforce me important relationship types:

1. **External Lookup**
2. **Indirect Lookup**
3. **Hierarchical**
4. **Lookup**
5. **Master-Detail**

### 🧠 Quick Memory

```text
External Lookup
→ Internal Salesforce Object ↔ External Object

Indirect Lookup
→ External Object ↔ Salesforce Standard Object

Hierarchical
→ User ↔ User

Lookup
→ Loose relationship

Master-Detail
→ Tight relationship
```

---

# 39.1 🏗️ Core Schema — Account, Contact, Opportunity

Ye Salesforce ka fundamental data model hai aur exam/interview me bahut important hai.

### Basic Model

```text
                 Account
                /       \
               /         \
        Contacts       Opportunities
```

### 🏢 Account

Account ko central business entity ke roop me samajh sakte hain.

Example:

```text
ABC Corporation
```

### 👥 Contacts

Ek Account ke multiple Contacts ho sakte hain.

```text
ABC Corporation
   ├── Rahul
   ├── Priya
   └── Amit
```

### 💼 Opportunities

Ek Account ke multiple Opportunities ho sakte hain.

```text
ABC Corporation
   ├── Opportunity A
   ├── Opportunity B
   └── Opportunity C
```

### 🔹 Simple Example

```text
Account
   ↓
Contacts
   ↓
People working for Account

Account
   ↓
Opportunities
   ↓
Potential business/deals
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