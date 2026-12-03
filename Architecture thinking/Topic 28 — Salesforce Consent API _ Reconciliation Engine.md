# 🔐 Topic 28 — Salesforce Consent API
## Bikhre Hue Consent Ka Reconciliation Engine

### 🎯 Core Idea

Topic 27 me humne dekha ki Salesforce consent multiple levels aur objects me spread ho sakta hai:

```text
Broad Preference
       ↓
Channel
       ↓
Contact Point
       ↓
Purpose
       ↓
Legal Basis
```

Problem:

> **Consent information multiple records/objects me available ho sakti hai.**

Ab question hai:

> **"Actual decision kya hai — YES ya NO?"**

Yahin **Consent API** ka role aata hai.

### 🧠 Simple Definition

> **Consent API multiple consent sources ko evaluate/reconcile karke effective consent decision provide karta hai.**

Basic answer:

```text
TRUE  → Allowed
FALSE → Not Allowed
```

---

# 28.1 📖 Read API — Simple Question, Simple Answer

## Business Question

> **"Kya main is person ko email kar sakta hoon?"**

Aapko internally multiple consent records check karne pad sakte hain.

Instead Consent API ko question diya ja sakta hai:

```text
Can I email Lee?
+
Person / Record ID
```

API internally relevant consent information traverse/reconcile karta hai.

Conceptually:

```text
Question
   ↓
Consent API
   ↓
Individual
   ↓
Contact / Lead / Person-related records
   ↓
Consent Objects
   ↓
Reconciliation
   ↓
TRUE / FALSE
```

---

# 🔥 Rule — Most Restrictive Wins

Ye sabse important concept hai.

Suppose:

```text
Contact → Email = YES
Lead    → Email = YES
Purpose → Email = YES
```

Result:

```text
TRUE
```

But agar kahin relevant consent says:

```text
Contact → Email = YES
Lead    → Email = NO
Purpose → Email = YES
```

Then restrictive response:

```text
FALSE
```

### 🧠 Memory Trick

> **"Ek relevant NO mil gaya → overall decision NO."**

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