# Topic 34 · Real Scenarios — Declarative, Programmatic Ya Dono?

> **Architect Exam Mindset:** Requirement ko dekho → capability identify karo → declarative possible hai ya nahi → customization/integration/UI complexity check karo → phir Declarative / Programmatic / Hybrid decide karo.

Ye topic important hai because exam direct nahi poochta:

> “Flow use karo ya Apex?”

Instead scenario deta hai aur poochta hai:

> **“Which approach/tool should be used?”**

---

# 34.1 Scenario 1 — Wizard Se Case + Credit Request → Fully Declarative

## Requirement

Business chahta hai:

- Wizard-style UI se **Case** create ho.
- Saath me associated **Credit Request** custom object record create ho.
- Case ko specific **Queue** ko assign karo.
- Queue selection **Account ki Customer Priority** field ke basis par ho.
- Credit Request ko Account ke **Finance Agent** ko assign karo.
- Finance Agent ko **Chatter notification** mile.

---

## Step 1 — Wizard chahiye

Wizard-style user experience ke liye:

→ **Screen Flow**

Example:

```text
Screen 1
Customer details
       ↓
Screen 2
Case information
       ↓
Screen 3
Credit Request information
       ↓
Create records
       ↓
Assignment
       ↓
Notification
       ↓
Confirmation
```

Screen Flow declaratively ye complete experience bana sakta hai.

---

## Step 2 — Do records create karne hain

Ek hi Flow ke andar:

```text
Create Case
     ↓
Create Credit Request
     ↓
Associate records
```

Flow multiple objects ke records create/update kar sakta hai.

**No Apex required.**

---

## Step 3 — Queue Assignment

Suppose Account ki Customer Priority:

```text
High   → Premium Support Queue
Medium → Standard Support Queue
Low    → General Support Queue
```

Flow:

```text
Get Account
    ↓
Decision
    ↓
Customer Priority?
    ├── High   → Premium Queue
    ├── Medium → Standard Queue
    └── Low    → General Queue
```

Phir Case OwnerId ko selected Queue ke ID se populate karo.

---

## Step 4 — Finance Agent identify karna

Agar Finance Agent information Salesforce data/configuration me available hai:

```text
Account
   ↓
Finance Agent
   ↓
Get User
   ↓
Assign Credit Request Owner
```

Configuration ko custom metadata/custom setting ya Account relationship ke through maintain kiya ja sakta hai, depending on architecture.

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