# Salesforce Sharing & Visibility — Session 1, Section 02.2
## The Biggest Mindset: Sharing GRANTS Access; It Does Not DENY Access

> **Core principle:** Salesforce record-sharing mechanisms generally extend access beyond the baseline; they are not deny rules. Begin with a suitably restrictive baseline, then grant justified exceptions.

## 1. Your Original Content — Preserved

## 02.2 Sabse Bada Mindset — Sharing GRANT karta hai, BLOCK kabhi nahi

🔑

**THE golden rule:** Salesforce ka poora sharing model **access DENE** ke liye bana hai, **access CHHEENNE** ke liye nahi.  
Aap koi bhi sharing rule, koi bhi Apex sharing likh kar kisi ka access **block nahi** kar sakte.

Ye baat sunne mein simple lagti hai par iske consequences bahut bade hain:

🚨  
**1 — Starting point sab kuch hai**  
Aapka **OWD baseline** hi wo ek jagah hai jahan aap "restrict" kar sakte ho.

**2 — Upar sirf khulta hai**  
Roles, rules, teams, manual, Apex — sab sirf **ADD** karte hain.

**3 — Wapas lena mushkil**  
Zyada access de diya to sirf **OWD tighten** karke wapas milega — jo mehanga operation hai.

**Thumb Rule (exam mein baar-baar):** Agar org mein **ek bhi user** aisa hai jise saare records nahi dikhne chahiye — to OWD **Private** hi hoga. Public Read Only bhi nahi chalega.

💡

**Same logic Permission Sets par bhi:** Permission set sirf **naya access de sakta hai**, profile ka diya hua access **chheen nahi sakta**. (Muting perm sets ek narrow exception hain, par baseline rule yahi hai.)

## 2. Explanation: Record Access Is Not the Same as Object Permissions

| Layer | What it controls | Can it restrict? |
|---|---|---|
| Object permissions (Profile / Permission Set / Permission Set Group) | Whether the user can Read, Create, Edit, or Delete an object at all | A permission not granted remains unavailable, but assignments are additive. |
| OWD | The default record access a user has to records they don't own | **Yes — it establishes the record-level baseline.** |
| Role hierarchy, sharing rules, teams, manual sharing, Apex sharing | Which users get additional access to particular records | These are grants, not deny rules. |
| Restriction Rules (where supported) | Further filtering of records visible to eligible users | **Yes, as a separate filtering layer**; this qualifies the simplified “sharing only grants” slogan. |
| View All / Modify All and broad administrative permissions | Whether the user can bypass ordinary record-level restrictions | These can override intended restrictions and must be audited. |

**Exam precision:** “OWD is the only place to restrict” is useful shorthand for the *baseline sharing model*, but it is not a complete description of every Salesforce security feature. Restriction Rules can further limit record visibility for supported objects and users; object permissions and broad permissions also matter.

### Why Public Read Only is not enough when some records must remain hidden

- **Private:** records are accessible through ownership, hierarchy (where applicable), permissions, or explicit sharing grants.
- **Public Read Only:** all users with the required object-level Read permission can see all records for that object, even if they cannot edit them.
- Therefore, if some users must not see some records, `Public Read Only` is too broad as the baseline. Start with `Private` and selectively share records.
- `Private` does not mean “owner only under all circumstances”: role hierarchy, administrators, `View All`/`Modify All`, implicit access, and explicit sharing can still grant access.

## 3. Real-Project Decision Pattern

```mermaid
flowchart TD
    A[Define who must see which records] --> B{Must any eligible user be unable to see some records?}
    B -- No, broad visibility is intended --> C[Consider Public Read Only or Public Read/Write]
    B -- Yes --> D[Start with Private OWD where supported]
    D --> E[Grant required exceptions using roles, rules, teams, manual or Apex sharing]
    E --> F[Audit object permissions, View All / Modify All, hierarchy and implicit access]
    F --> G[Consider Restriction Rules if supported and appropriate]
    G --> H[Test with representative users and records]
```

### Practical example

**Requirement:** Sales reps should see their own Opportunities, regional managers should see their teams' records, and a specialist group should see only Opportunities explicitly shared with them.

1. Set Opportunity OWD to **Private** if that is the supported and appropriate baseline.
2. Use role hierarchy for manager visibility when its standard behavior matches the design.
3. Use sharing rules or teams for justified additional access.
4. Check `View All`, `Modify All`, broad system permissions, and implicit access.
5. Test effective access with users from each persona. Do not assume one setting alone describes the complete outcome.

---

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