# 🔗 Topic 40 — Relationship Scenarios
## Master-Detail Ya Lookup?

Platform App Builder aur Salesforce ke multiple certification exams me direct definition ke bajay **scenario-based questions** aate hain.

Question usually ye hota hai:

> **"Is business requirement ke liye Lookup choose karein ya Master-Detail?"**

Iska answer sirf relationship definition yaad karke nahi, balki:

- Parent dependency
- Sharing
- Ownership
- Roll-up requirement
- Record lifecycle
- Existing relationship constraints

dekhkar decide karna hota hai.

---

# 40.1 📋 Scenario A — Survey Results → Master-Detail

## 🎯 Requirement

Global Logistics har customer ke **Logistics Manager** ko order complete hone ke baad survey bhejta hai.

Survey result Salesforce me store hona chahiye:

```text id="p1x2az"
Survey Result
      ↓
Contact
      ↓
Account
```

Aur survey results **sirf Account aur Contact owner** ko visible hone chahiye.

### Important Assumption

Salesforce standard data model use ho raha hai.

Yaani:

> **Contact access, Account access se controlled hai.**

---

## Q1 — Kya separate object chahiye?

### Requirement

Survey me:

- Multiple questions hain
- Same customer multiple times survey fill kar sakta hai

Example:

```text id="5w9h4f"
Customer
   ↓
Survey #1
Survey #2
Survey #3
Survey #4
```

Isliye ek single field enough nahi hai.

### Answer

**Haan — separate Survey object chahiye.**

Example:

```text id="f3v7eq"
Survey_Result__c
```

---

## Q2 — Kya Survey Response bina Contact ke ban sakta hai?

### Requirement

Company ko pata hona chahiye:

> "Survey kis customer/contact ne submit kiya?"

Follow-up ke liye Contact mandatory hai.

Therefore:

```text id="n0h8f3"
Survey Result
     ↓
Contact
```

Survey response **Contact ke bina meaningful nahi hai**.

### Answer

**No — Parent mandatory hai.**

Ye Master-Detail ka strong signal hai.

---

## Q3 — Kis ko access milna chahiye?

Requirement:

> Sirf Account aur Contact owner survey results dekh saken.

Agar Survey relationship Master-Detail hai, to child record parent ke sharing context ko inherit kar sakta hai.

Concept:

```text id="g2v7cu"
Account
   ↓
Contact
   ↓
Survey Result
```

Access chain:

```text id="q9j1lc"
Account / Contact Access
          ↓
Survey Result Access
```

Separate sharing rules ki need reduce ho sakti hai.

---

# 🏆 Verdict — Master-Detail

**Master-Detail** strong candidate/appropriate choice hai because:

```text id="e7m4kl"
Survey requires Contact
        +
Parent is mandatory
        +
Sharing should follow parent
        +
Child has no independent ownership requirement
        ↓
Master-Detail
```

### 🔥 Exam Reason

Question me agar ye combination aaye:

> **Child cannot exist without parent + sharing should inherit from parent**

→ **Master-Detail**

### 🤖 AI Use Case

Suppose AI survey-analysis system banana hai:

```text id="f0a4si"
Account
   ↓
Contact
   ↓
Survey Results
   ↓
AI Sentiment / Feedback Analysis
```

AI customer feedback analyse karke:

- Satisfaction trend
- Common complaints
- Service issues

identify kar sakta hai.

Data relationship correct hone se AI ko correct customer context milta hai.

---

# 40.2 🚚 Scenario B — Preferred Shipping Provider → Lookup

## 🎯 Requirement

Global Logistics ke multiple shipping providers hain.

Customers ke paas:

> **Preferred Shipping Provider**

hona chahiye.

Important detail:

**Customer aur Shipping Provider dono Account records hain.**

Different Account Record Types ho sakte hain.

```text id="9u8p2k"
Account — Customer
        ↓
Preferred Shipping Provider
        ↓
Account — Provider
```

---

## Q1 — Kya multiple customers ka same provider ho sakta hai?

### Requirement

Haan.

Example:

```text id="a9s8t1"
Customer A → DHL
Customer B → DHL
Customer C → FedEx
Customer D → DHL
```

Same provider multiple customers ke liye preferred ho sakta hai.


------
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