# Salesforce Sharing & Visibility — Session 1, Section 02.5
## Internal vs. External Users — Definitions, Licenses, and the “Think About the Roadmap First” Rule

> **Core principle:** Deliberately design internal and authenticated external record access from the start. External OWD can be stricter than internal OWD, but changing OWD can trigger asynchronous recalculation, and the external sharing model cannot be disabled after it has been enabled.

## 1. Your Original Content — Preserved

## 02.5 Internal vs External Users — Definition, Licenses aur "Roadmap Pehle Socho" Rule

### Simple definition

🏢 **Internal User**  
Jo login.salesforce.com se login karta hai. Organization ka employee / staff — permanent ho ya contract par.

🌐 **External User**  
Partners (jo business mein help karte hain), customers (apne orders/cases dekhein), B2C consumers, aur site visitors (guest users).

### External license types

- Chatter External
- Community / Experience User
- Customer & Partner User
- Guest User
- Partner Portal User

### External Access column enable/disable

External sharing model ek setting hai:

- **Disabled** → har object ke liye ek hi "Default Access" — internal aur external dono ke liye same.
- **Enabled** → do alag columns — aap internal ko khula rakh sakte ho aur external ko poori tarah lock.

### Sabse bada real-world trap — Roadmap

**Din 1**  
MVP launch. Community abhi scope mein nahi hai, isliye external access enable nahi kiya. Account ka OWD = **Public Read Only** rakh diya (internal ke liye theek lagta hai).

**6–12 mahine baad**  
Partner Portal / Community roadmap par aa gaya. Ab external access enable karna hai aur defaults tighten karne hain.

**Problem 1 — Timing**  
OWD change karte hi Salesforce **backend recalculation** chalata hai. Ye **turant nahi** hota. Agar portal pehle live ho gaya, to us window mein external users ko **galti se records dikh sakte hain**.

**Problem 2 — Access chheenna**  
Internal users ko jo access mil chuka hai, wo wapas lena change management ka nightmare hai — plus aapko replacement sharing rules likhne + test karne padenge.

🚨 **Designer recommendation:** Internal vs External access aur uska baseline pehle din set karo, apne future roadmap ko dekh kar — sirf aaj ke MVP ko dekh kar nahi. Ye "baad mein theek kar lenge" wali cheez nahi hai.

## 2. Precision Notes: Who Counts as External?

The source's definition is a useful simplification, but distinguish these categories:

- **Internal authenticated users:** employees/staff using internal Salesforce access.
- **Authenticated external users:** customers, partners, and other licensed Experience Cloud/portal users who sign in.
- **Guest users:** unauthenticated visitors. Salesforce explicitly says guest users are **not considered external users** for external OWD; their record access follows separate guest-user security controls, including private defaults and guest-user sharing rules.

“Login.salesforce.com” is a helpful mental model, not a complete technical definition. Login URL, identity provider, and authentication flow do not by themselves determine a user's license or sharing category.

## 3. Internal vs. External OWD

| Setting | What it controls | Design implication |
|---|---|---|
| Default Internal Access | Baseline record access for internal users | Can be more open where internal collaboration requires it |
| Default External Access | Baseline record access for authenticated external users, when available | Must be as restrictive as or more restrictive than internal access |
| Guest-user access controls | Access for unauthenticated site visitors | Do not assume guest users inherit authenticated external-user OWD; use dedicated guest-user security and sharing rules |

For supported objects, external access can be set separately from internal access. Salesforce Help states that the external default cannot be more permissive than the internal default. The external column is automatically enabled in orgs created in Spring ’20 or later and in orgs where Experiences/portals are enabled. In older orgs, an admin may enable it in Sharing Settings.

**One-way-door warning:** Once the External Sharing Model is enabled, Salesforce Help says it cannot be disabled. You can still set internal and external defaults to the same access level for each object.

## 4. Roadmap Scenario — Safer Architecture

### Risky design

```mermaid
flowchart TD
    A[MVP: only internal users considered] --> B[Account OWD set to Public Read Only]
    B --> C[Months later: Experience Cloud portal planned]
    C --> D[External sharing enabled and OWD tightened]
    D --> E[Sharing recalculation runs asynchronously]
    E --> F[Risk: portal launch and access changes are poorly sequenced]
```

### Recommended design

```mermaid
flowchart TD
    A[Map internal, authenticated external and guest personas] --> B[Confirm licenses and object needs]
    B --> C[Review future portal / partner roadmap]
    C --> D[Set least-permissive suitable internal and external baselines]
    D --> E[Create only required sharing grants]
    E --> F[Test internal, external and guest users separately]
    F --> G[Monitor sharing recalculation and verify access before launch]
```


### 🤝 Let's Build a Learning Community

If you find this content useful, take a moment to:

- 🔗 **Connect with me** for access to complete learning materials and additional resources.
- 📤 **Share** this content with friends, colleagues, and anyone who might benefit from it.
- ❤️ **Follow me** to stay connected and receive updates on upcoming content and learning resources.

**Your support helps us share knowledge, learn together, and grow as a community.**

---

### 🌟 Learn More. Share More. Grow Together.

*Connect | Share | Follow | Keep Learning*
