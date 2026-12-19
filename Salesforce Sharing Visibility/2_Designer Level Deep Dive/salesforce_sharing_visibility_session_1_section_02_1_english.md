# Session 1 — Section 02.1: Sharing & Visibility Exam Blueprint

> English study notes. The supplied lesson is preserved below; exam details are separately checked against Salesforce material available as of **21 October 2026**.

## 1. Purpose of this session

This is a group-learning deep dive focused not only on **how to configure** Salesforce security, but **why a setting exists, when to use or avoid it, and what happens in the backend**. It introduces the exam structure, the declarative-sharing foundation (Licenses → OWD → Profile → Permission Set), and the debate **“Who wins: OWD or Profile?”**, along with real-project trade-offs.

## 2. Who is this certification for?

This is architect-/designer-level material rather than a beginner-only configuration guide. It is useful for architects, solution designers, senior or advanced administrators, and consultants who maintain Salesforce applications and make security recommendations aligned with business and industry requirements.

The historical credential was called **Salesforce Certified Sharing and Visibility Designer**. Salesforce currently lists **Salesforce Certified Platform Sharing and Visibility Architect**. Use the live Architect exam guide when preparing or booking; do not memorize the retired Designer blueprint as if it were the current exam specification.

## 3. Exam facts — supplied lesson versus current status

| Item | Original lesson notes | Current verification / interpretation |
|---|---|---|
| Questions | 60 multiple-choice; some multi-select and true/false | The current official Platform Sharing and Visibility Architect guide says 60 multiple-choice questions. Exam format and unscored questions can change; consult the live guide before booking. |
| Time | About 90 minutes | The current official exam guide lists **120 minutes**. Treat 90 minutes as historical, not current. |
| Passing score | 68% | The current official guide surfaced by Salesforce lists **58%** for the Architect credential. The old 68% belongs to the retired Designer exam guide. Verify the live guide at booking time. |
| Cost | US$400; retake about US$200 | The current official exam listing shows US$400 registration and US$200 retake, plus applicable taxes; regional pricing may differ. Check the checkout page for your date and region. |
| Unscored items | Not specified clearly | Salesforce exam guides may include unscored questions. Follow the current guide instead of relying on historical notes. |

## 4. Historical Designer weightage supplied in the lesson

| Topic | Supplied weightage | Study implication for the historical blueprint |
|---|---:|---|
| Declarative Sharing | 67% | OWD, role hierarchy, sharing rules, teams, groups, external/community access. |
| Programmatic Sharing | 25% | Apex-managed sharing, share objects, code-based record access. |
| Performance & Scale | 8% | Sharing recalculation, performance implications, data skew and scale. |

**Important:** The 67/25/8 figures are the historical Designer blueprint supplied in this lesson, not the current Architect exam outline. The current official guide organizes its objectives differently. Use that current outline for final exam planning.

## 5. Study for conceptual clarity, not dumps

Because a retake is expensive, shortcuts are a poor strategy. Build scenario-based understanding:

- **Why** does a setting exist?
- **When** should it be used—and when should it be avoided?
- What happens in the backend: share tables, recalculation, group-membership expansion, and possible locking?
- What are the performance and long-term maintenance trade-offs?
- Which license restrictions affect the design?
- Can native configuration meet the requirement before custom code is introduced?

## 6. Foundation: security layers are not interchangeable

The lesson previews this sequence:

1. **License** — defines broad feature and object capabilities available to a user.
2. **Profile and Permission Sets / Permission Set Groups** — grant object-level permissions (CRUD), field-level permissions, and other capabilities.
3. **OWD** — establishes the organization-wide baseline for record-level access.
4. **Role hierarchy, sharing rules, teams, manual sharing, and programmatic sharing** — can open record access where supported.

### “Profile vs OWD: who wins?”

They are not directly competing because they govern different layers:

- Profiles and permission sets determine whether a user has object permission, such as Read or Edit.
- OWD and record-sharing mechanisms determine which records the user can reach.
- **Effective access requires both object permission and record access.** A record share does not grant object Read/Edit permission. Object permission alone does not make every record visible when OWD is Private.
- Field-level security is another independent layer; record access does not override field restrictions.

**Example:** A user has Account Read permission from a permission set, but Account OWD is Private and no sharing path exposes a particular Account. The user can read Accounts they can access, but cannot see that unshared record. Conversely, a sharing rule may share an Account, but a user without Account Read cannot use that share to read it.

## 7. Group learning: design debates

A strong design discussion states the requirement, recommends the least-complex native mechanism, and explains the trade-off. Useful prompts include:

- Should OWD be Private or Public Read Only, and what business risk follows?
- Is the role hierarchy appropriate, or would it grant broader visibility than necessary?
- Would a sharing rule meet the requirement more maintainably than manual shares?
- Could large numbers of owners, groups, or sharing rows create recalculation or locking pressure?
- Is the requirement actually record-level access, or is it object permission/FLS?

## 8. Quick decision flow

```mermaid
flowchart TD
    A[Define business access requirement] --> B[Check license capability]
    B --> C[Grant required object permission and FLS]
    C --> D[Set restrictive-enough OWD baseline]
    D --> E{Need additional record access?}
    E -- No --> F[Test positive and negative access]
    E -- Yes --> G[Choose role, rule, team, manual or Apex sharing]
    G --> H[Assess scale, recalculation and maintenance]
    H --> F
```

## 9. Interview / exam Q&A

**Q1. Does a Permission Set make a user see every record?**  
No. It grants permissions such as object CRUD and FLS; record visibility is controlled by OWD and applicable sharing mechanisms.

**Q2. If a sharing rule grants Read access, can a user without object Read open the record?**  
No. Record-level sharing does not grant object-level permission.

**Q3. Why start with OWD?**  
OWD establishes the default record-access baseline. Other sharing mechanisms are then designed to open only the access required by the business.

**Q4. Are 67% / 25% / 8% the current Architect exam weights?**  
No. They are the historical Designer figures supplied in this lesson. Check the current official Architect guide for the active outline.

**Q5. Which supplied exam facts should be rechecked?**  
Especially the 90-minute duration and 68% passing score; the current official Architect guide surfaced by Salesforce lists 120 minutes and 58%.

## 10. Salesforce Current Status — 2026

| Status/update | What it means | Practical impact |
|---|---|---|
| Credential naming | Salesforce currently lists **Platform Sharing and Visibility Architect**, replacing the historical Designer naming. | Search for and prepare against the current Architect exam guide. |
| Current exam facts | Salesforce official pages surfaced for the current Architect credential list 60 multiple-choice questions, 120 minutes, 58% passing score, and US$400 registration / US$200 retake (taxes and regional conditions may apply). | Do not use the old 90-minute / 68% figures as current booking guidance; verify again before payment. |
| Blueprint | The official Architect outline groups objectives around object/field permissions, record access, other data access, and implications of security-model choices. | Use current objective weights instead of the old Designer 67/25/8 breakdown. |
| Exam scoring | Salesforce says the overall percentage determines pass/fail; section percentages are feedback rather than separate pass thresholds. Multi-select questions require all correct options to earn the point. | Practice complete multi-select responses and manage time across the whole exam. |

## 11. Summary

- Designer is the historical credential name; the current Salesforce credential is **Platform Sharing and Visibility Architect**.
- Preserve the old facts as historical context, but check the current guide before booking.
- The current guide differs from the supplied notes on duration and passing score.
- Learn the layers: license → object/FLS permissions → OWD baseline → sharing mechanisms.
- Effective access is the intersection of object permission, record access, and field access—not a simple winner-takes-all contest between Profile and OWD.
- Architect-level thinking explains why a design is secure, scalable, maintainable, and suitable for the license model.

## 12. Official references

1. [Salesforce Certified Platform Sharing and Visibility Architect — official credential page](https://trailhead.salesforce.com/credentials/platformsharingandvisibility)
2. [Salesforce Platform Sharing and Visibility Architect Exam Guide](https://help.salesforce.com/s/articleView?id=005298977&language=en_US&type=1)
3. [Salesforce Certification Exam Scoring](https://help.salesforce.com/s/articleView?id=005298921&language=en_US&type=1)
4. [Architect Journey: Sharing and Visibility Trailmix](https://trailhead.salesforce.com/users/strailhead/trailmixes/architect-sharing-and-visibility)
5. [Historical Sharing and Visibility Designer exam guide PDF](https://developer.salesforce.com/resources2/certification-site/files/SGCertifiedSharingAndVisibilityDesigner.pdf)

---

## Your Original Content — Preserved

# Designer Level Deep Dive — Licenses, OWD ki Asli Definition aur "Profile vs OWD mein Boss Kaun?" (Real Project Debates)

Ye session ek **group-learning** style deep dive hai jahan focus sirf "setup kaise karein" par nahi, balki **"ye setting hai kyun, kab lagao, kab bilkul mat lagao, aur lagane ke baad backend mein kya hota hai"** par hai. Ismein **Sharing & Visibility Designer** exam ka structure, **declarative sharing** ki foundation (Licenses → OWD → Profile → Permission Set), aur sabse important sawaal — **OWD aur Profile ladein to jeetega kaun?** — sab detail mein cover hai, plus real projects se aaye hue debates aur trade-offs.

**Sharing & Visibility DesignerDeclarative SharingOWDProfiles & Perm SetsSession 1**

## 02.1Sharing & Visibility Designer Exam ka Blueprint — Kiske Liye, Kitne Marks, Kahan Focus

### Ye certification kiske liye hai?

Ye exam **basics sikhane ke liye nahi** hai. Ye un logon ke liye hai jo:

**ArchitectSolution DesignerSenior / Advanced AdminConsultant**

Yaani wo log jo Salesforce application ko **maintain** karte hain aur saath hi **recommendations + industry guidelines** dete hain.

### Exam Facts

| Item | Detail |
|---|---|
| Questions | 60 multiple choice (kuch mein multi-select, kuch true/false) |
| Time | ~90 minutes → roughly 1–1.5 min per question |
| Passing Score | 68% |
| Cost | $400 USD (retake ~$200) |

💰 Retake mehnga hai — isliye "shortcut/dump" approach se nahi, **concept clarity** se jao.

### Weightage — Yahin sabse bada clue hai

1. **Declarative Sharing — 67%**  
   Bina code ke sharing: OWD, roles, sharing rules, teams, groups, communities
2. **Programmatic Sharing — 25%**  
   Apex managed sharing, share objects, code se access dena
3. **Performance & Scale — 8%**  
   Sharing model ka system performance par asar, recalculation, data skew

Passing score **68%** hai aur **Declarative Sharing akela 67%** hai. Matlab: agar declarative part solid hai, aap passing line ke bilkul kinare pahunch jaate ho. **Yahi highest ROI area hai.**

### Group learning approach — kyun important hai

Standard Salesforce material sirf "how to configure" batata hai. Designer level par sawal aate hain:

- **Kyun** ye setting exist karti hai?
- **Kab** lagani chahiye aur **kab bilkul nahi**?
- Laga di to **backend mein kya hota hai** (share tables, recalculation, locking)?
- Isse **system performance / future roadmap** par kya asar padega?
