# 🧩 Topic 42 — Field Types
## Salesforce Me Sahi Field Kaise Chunein?

Salesforce me field type choose karna simple configuration decision lagta hai, but **Senior Developer / Lead / Architect** ke liye ye data-modeling decision hai.

Wrong field type se future me:

- Reporting difficult ho sakti hai
- Integration problems aa sakti hain
- Data quality issues aa sakte hain
- Field conversion difficult ho sakta hai
- Automation/Flow/Apex complicated ho sakta hai
- AI/data integration me unnecessary transformation lag sakta hai

### 🧠 3 Core Questions

Har field banane se pehle poochho:

```text id="9f5d7q"
1. Kya capture karna hai?
        ↓
2. Kaise display/input karna hai?
        ↓
3. Future me reuse/report/integrate kaise hoga?
```

---

# 42.1 📋 Available Field Types — Ek Nazar Me

Relationship fields ko normal data fields se alag category me samjho.

---

## 🔢 1. Auto Number

Automatically generated/incrementing identifier.

Example:

```text id="a8r2xm"
JOB-00001
JOB-00002
JOB-00003
```

### Use When

Business ko human-readable sequential identifier chahiye.

### Example

```text id="c4n7ps"
Job Application
Application Number = APP-000123
```

### 👨‍💻 Senior Developer Tip

Auto Number ko business logic ke liye primary identifier samajhne ki galti mat karo.

Salesforce ka actual record identity **Record ID** hota hai.

### 🤖 AI Use Case

AI-generated response me:

> "Application APP-000123 ka status..."

jaisa user-friendly reference use kar sakte ho.

---

# ☑️ 2. Checkbox

Sirf:

```text id="y5m2qc"
TRUE / FALSE
```

represent karta hai.

Checkbox me value always set hoti hai.

### Example

```text id="p8v3kx"
IsActive__c
IsVerified__c
IsCustomer__c
```

### Use When

Business question genuinely binary ho:

> "Yes or No?"

### Important

Agar aapko **unknown / not answered / blank** distinguish karna hai, Checkbox ideal nahi ho sakta.

---

# 🔤 3. Text Types

Salesforce me multiple text-oriented types hain:

### Text

Short text.

Example:

```text id="k7s1vd"
Employee Code
Customer Code
External Reference
```

### Text Area

Multi-line text.

### Long Text Area

Large multi-line text.

### Rich Text Area

Formatted content, including rich formatting and supported images/hyperlinks.

Salesforce documentation ke according Rich Text Area ka maximum field size 32,768 characters hai; Text, Text Area aur related input types ke limits field type ke according vary karte hain.

### Example

```text id="z3q6nf"
Short Description → Text

Internal Notes → Text Area

Customer Feedback → Long Text Area

Knowledge Content → Rich Text Area
```

---

## 🚀 Connect, Share & Follow for Complete Learning Materials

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