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

### Meaning

Relationship:

**Many Customers → One Provider**

Lookup is suitable for this type of reference.

---

# Q2 — Kya Shipping Provider bina Customer ke exist kar sakta hai?

### Answer

**Haan.**

Provider independent business entity hai.

Example:

```text id="4u7zqn"
DHL
FedEx
UPS
Local Carrier
```

Even agar currently kisi customer ka preferred provider nahi hai, provider ka Account record Salesforce me reh sakta hai.

Reasons:

- New provider
- Future relationship
- Previous business relationship
- Business temporarily inactive
- Historical record

### 🔑 Important Signal

Parent/related record ka independent existence required hai.

Ye **Lookup** ka strong signal hai.

---

# Q3 — Kya Shipping Provider ko apna owner/Account Manager chahiye?

### Requirement

Yes.

Staff ko dekhna hai:

> "Is shipping provider relationship ko kaun manage karta hai?"

Example:

```text id="k0x7nv"
DHL
 ↓
Account Manager = Rahul
```

Yaani Provider Account ko **apna owner** chahiye.

---

# ⚠️ Constraint

Dono records **Account** hain:

```text id="f3b1xr"
Customer Account
      ↓
Shipping Provider Account
```

Aur Account ka existing data model/relationship constraints bhi consider karne padte hain.

Scenario me given constraint ke according Master-Detail suitable nahi hai.

---

# 🏆 Verdict — Lookup

Customer Account par:

```text id="v6t3zq"
Preferred_Shipping_Provider__c
```

ek **Lookup → Account** field create ki ja sakti hai.

Concept:

```text id="9q8e1m"
Customer Account
       │
       │ Lookup
       ↓
Provider Account
```

### Why Lookup?

Because:

```text id="b4h6yu"
Provider can exist independently
        +
Provider needs own owner
        +
Provider has independent lifecycle
        ↓
Lookup
```

---

# 🔥 Key Insight — Owner Field

Ye exam ka very important clue hai.

### Master-Detail

Child ka independent Owner field nahi hota.

Ownership parent/master se inherit hoti hai.

### Lookup

Related records independent ownership rakh sakte hain.

Therefore:

> **Agar scenario explicitly bolta hai ki child/related record ka apna Owner/Manager chahiye, to Master-Detail eliminate karne ka strong reason hai.**

### 🧠 Memory Trick

```text id="9x4m2s"
Own Owner?
   ↓
YES → Lookup candidate

Parent Owner inherit?
   ↓
YES → Master-Detail candidate
```

---

# 40.3 🧠 Decision Framework — Ye 4 Sawaal Poochho

Har Master-Detail vs Lookup scenario me ye framework apply karo.

## Question 1 — Kya Relationship Really Required Hai?

Pehle ye mat assume karo ki har relationship ke liye new object chahiye.

Ask:

> "Kya multiple/repeat records store karne hain?"

### Multiple values / repeated entries

Separate child object useful ho sakta hai.

Example:

```text id="z0y6g8"
Customer
   ↓
Survey 1
Survey 2
Survey 3
```

### Sirf ek value

Maybe relationship field hi sufficient hai.

Example:

```text id="2s7q4a"
Account
Preferred Provider
```

Ek provider hi required hai → separate child object ki zarurat nahi ho sakti.

---

# Question 2 — Kya Child Bina Parent Ke Ban Sakta Hai?

### ❌ No

```text id="q4m8ts"
Child cannot exist
without Parent
```

→ **Master-Detail signal**

### ✅ Yes

```text id="h1x6rc"
Child can independently exist
```

→ **Lookup signal**

---

# Question 3 — Access Kis Se Control Hoga?

### Parent Se Access Inherit Karna Hai

```text id="v3x8pc"
Parent Sharing
      ↓
Child Access
```

→ **Master-Detail signal**

### Child Ki Independent Sharing Chahiye

```text id="n5c0sy"
Parent Sharing

Child Sharing
```

→ **Lookup signal**

---

# Question 4 — Kya Child Ka Apna Owner Chahiye?

### ❌ No

Parent ownership enough hai.

→ **Master-Detail signal**

### ✅ Yes

Child ko independent ownership chahiye.

→ **Lookup signal**

---

# Question 5 — Kya Roll-Up Summary Chahiye?

### ✅ Yes

Example:

```text id="w4q7vn"
Account
  ↓
Orders
  ↓
Total Order Amount
```

Standard Salesforce **Roll-Up Summary** requirement Master-Detail ka strong signal hai.

→ **Master-Detail**

### ❌ No

Roll-up requirement nahi hai.

→ Lookup possible.

Agar Lookup ke upar aggregation required hai, alternatives evaluate karne pad sakte hain, such as:

- Flow
- Apex
- DLRS (Declarative Lookup Rollup Summaries)
- Other supported architecture patterns

---

# 📊 Complete Decision Table

| Sawaal | Master-Detail Signal | Lookup Signal |
|---|---|---|
| Kya separate object chahiye? | Multiple values / repeat entries | Ek hi value → shayad field hi enough |
| Child bina parent ke ban sakta hai? | **Nahi** | **Haan** |
| Access kis se control ho? | **Parent se inherit** | **Independent sharing** |
| Child ka apna owner chahiye? | **Nahi** | **Haan** |
| Roll-up summary chahiye? | **Haan** | **Nahi / alternative mechanism** |
| Child lifecycle parent-dependent? | **Haan** | Generally independent |
| Parent delete hone par child? | Cascade behaviour | Independent lifecycle |
| Parent mandatory? | **Yes** | Generally No |

---

# 🧩 Scenario-Based Exam Shortcut

Question padho aur keywords identify karo.

### 🟢 Master-Detail Keywords

Agar question me aaye:

- Must have parent
- Cannot exist without parent
- Inherit sharing
- Parent controls access
- Roll-up summary
- Child doesn't need own owner
- Parent-child dependency
- Cascade deletion required

→ **Master-Detail**

---

### 🔵 Lookup Keywords

Agar question me aaye:

- Optional parent
- Independent record
- Own owner
- Separate sharing
- Independent lifecycle
- Parent can exist without child
- Child can survive parent
- Loose relationship

→ **Lookup**

---

# ⚠️ Important Gotchas

## Gotcha 1 — "Parent-Child" word dekhkar automatically Master-Detail mat choose karo

Lookup bhi parent-child style relationship represent kar sakta hai.

Actual question dekho:

**Ownership + Sharing + Lifecycle + Roll-Up**

---

## Gotcha 2 — Own Owner = Strong Lookup Signal

Agar requirement:

> "Child record ka apna owner hona chahiye."

To Master-Detail generally fit nahi karega because child independent ownership nahi rakhta.

---

## Gotcha 3 — Roll-Up Required = Master-Detail Signal

Standard Roll-Up Summary chahiye:

```text id="q4j6yt"
Master-Detail
```

Lookup par standard roll-up summary available nahi hoti.

Alternative automation/custom roll-up solution evaluate karna padega.

---

## Gotcha 4 — Parent Optional vs Mandatory

```text id="4j8s0x"
Mandatory Parent
      ↓
Master-Detail candidate

Optional Parent
      ↓
Lookup candidate
```

---

## Gotcha 5 — Existing Relationship Constraints

Existing object ko Master-Detail me convert/create karne se pehle:

- Existing relationships
- Existing data
- Null parent values
- Existing Master-Detail dependencies
- Ownership/sharing impact

check karo.

**Conversion rules ko scenario ke exact configuration ke according verify karo.**

---

# 👨‍💻 Senior Developer / Lead Perspective

Aapke level par interviewer ko sirf:

> "Master-Detail because parent is required."

bolna enough nahi hai.

Better answer:

> "I would first evaluate the business lifecycle. If the child cannot exist independently, should inherit sharing from the parent, doesn't require independent ownership, and needs roll-up aggregation, I would choose Master-Detail. If the related record has an independent lifecycle, owner, or sharing model, I would prefer Lookup."

Ye answer **developer se architecture-level thinking** show karta hai.

---

# 🤖 AI / Agentforce Perspective

Relationship choice AI architecture ko indirectly affect karti hai.

Example:

```text id="6q3m7n"
Account
   ↓
Contact
   ↓
Survey
   ↓
AI Analysis
```

Agar Survey correctly related hai:

```text id="f5r1xz"
Account
  ↓
Contact
  ↓
Survey History
  ↓
AI
```

AI customer-specific feedback ko correctly ground kar sakta hai.

### Another Example

```text id="s6m9qa"
Customer Account
       ↓
Lookup
       ↓
Provider Account
       ↓
Provider Information
```

AI shipping assistant customer ka preferred provider identify karke relevant shipping information retrieve kar sakta hai.

### 🧠 AI Architect Rule

> **Good relationship model → reliable context → better retrieval → better AI response.**

---

# 🎯 Interview Questions

### Q1. Survey Result scenario me Master-Detail kyu?

**Answer:**

Because survey response Contact ke bina meaningful nahi hai, parent mandatory hai, aur access parent/account ownership se inherit hona chahiye.

---

### Q2. Preferred Shipping Provider me Lookup kyu?

**Answer:**

Because provider independently exist kar sakta hai aur provider record ko apna owner/account manager chahiye. Isliye tightly coupled Master-Detail ownership model suitable nahi hai.

---

### Q3. Scenario me "own owner" keyword kyu important hai?

**Answer:**

Master-Detail child ka independent Owner nahi hota. Ownership master/parent context se derive hoti hai. Independent ownership requirement Lookup ko indicate karti hai.

---

### Q4. Agar roll-up required ho?

**Answer:**

Standard Salesforce Roll-Up Summary ke liye Master-Detail relationship evaluate karenge.

---

### Q5. Agar child parent ke bina exist kar sakta hai?

**Answer:**

Lookup relationship generally appropriate candidate hai.

---

# 🏗️ Architect-Level Decision Flow

```text id="j5v4qu"
                Relationship Required?
                       │
                      YES
                       ↓
              Separate Child Needed?
                  /          \
                NO            YES
                │              │
         Maybe Field       Continue
                               ↓
                    Child without Parent?
                       /             \
                     NO               YES
                     │                 │
              Master-Detail       Lookup Candidate
                     │                 │
                     ↓                 ↓
             Parent Sharing?      Own Sharing?
                     │                 │
                Roll-Up?           Own Owner?
                     │                 │
                     ↓                 ↓
               Final Decision   Final Decision
```

---

# 🧠 Final Summary

## Scenario A — Survey

```text id="3b6k2h"
Survey
  ↓
Contact
  ↓
Account
```

Requirements:

- Multiple survey responses
- Contact mandatory
- Parent-based access
- No independent child ownership

### → Master-Detail

---

## Scenario B — Preferred Shipping Provider

```text id="4k7z9p"
Customer Account
       ↓
    Lookup
       ↓
Provider Account
```

Requirements:

- Same provider can serve many customers
- Provider independently exists
- Provider needs own owner/manager
- Independent lifecycle

### → Lookup

---

# 🔥 4+1 Question Formula

Scenario ko dekhte hi ye poochho:

```text id="6t0v3e"
1. Parent mandatory?
2. Parent sharing inherit?
3. Child ka own owner chahiye?
4. Roll-up summary chahiye?
5. Child ka independent lifecycle hai?
```

### Quick Decision

```text id="0v8n4p"
Mandatory Parent
+ Parent Sharing
+ No Own Owner
+ Roll-Up
+ Dependent Lifecycle
          ↓
    MASTER-DETAIL


Independent Lifecycle
+ Own Owner
+ Own Sharing
+ Optional Parent
          ↓
       LOOKUP
```

### 🎯 One-Line Architect Memory

> **“Relationship type field create karne se pehle business lifecycle decide karo: dependent child hai to Master-Detail; independently managed record hai to Lookup.”**