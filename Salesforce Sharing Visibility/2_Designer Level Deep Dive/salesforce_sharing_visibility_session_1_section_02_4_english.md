# Salesforce Sharing & Visibility — Session 1, Section 02.4
## The Real Definition of OWD — It Applies to Records You Do Not Own

> **Core principle:** Organization-Wide Defaults establish baseline record access for records a user does **not own**. Ownership does not automatically grant every possible action; object permissions and other security controls still apply.

## 1. Your Original Content — Preserved

## 02.4 OWD ki Asli Definition — "Jab aap Owner NAHI ho" tab kaam karta hai

Zyadatar log OWD ko aise samajhte hain: *"by default kitna access milega"*. Ye **aadha sach** hai.

🔑

**Precise definition:** Organization-Wide Defaults ye determine karta hai ki user ko un records par kya access milega **jo wo OWN nahi karta**.  
Agar aap **owner ho**, to OWD ka control kam ho jaata hai — wahan steering wheel **Profile / Permission Set** ke haath mein hota hai.

🎓👤 **Aap OWNER ho**  
Kya kar sakte ho ye Profile / Perm Set decide karega (Create, Read, Edit, Delete).  
Owner hone ka matlab automatically Edit nahi hai! Agar profile mein sirf Read hai, to apna hi record edit nahi kar paoge.

👥 **Aap OWNER nahi ho**  
Yahan OWD bolta hai — Private / Public Read Only / Public Read-Write / Controlled by Parent / Full Access.

**Ye ek gehra insight** hai jo exam mein trap questions banata hai: "User apne hi record ko edit nahi kar pa raha, kyun?" → Answer OWD nahi, **Profile ka Edit permission missing** hai.

### OWD page par kya-kya milta hai

OWD page par kya-kya milta hai  
Column | Kya karta hai  
Object | Saare standard + custom objects ki list  
Default Internal Access | Internal (employee) users ka baseline  
Default External Access | Community/Portal users ka baseline — ye column sabhi orgs mein dikhta nahi  
Grant Access Using Hierarchies | Owner se upar wale role ko automatic access⚠

**Notice kiya?** OWD list mein **saare objects nahi** dikhte. Jo objects **master-detail ke detail side** par hain (Controlled by Parent), wo yahan list hi nahi hote — kyunki unka access parent decide karta hai. Sirf parent/master objects hi editable dikhte hain.

## 2. Explanation: Separate the Access Questions

| Question | Main control | Important nuance |
|---|---|---|
| Can the user access the object at all? | License + object permissions | If object Read is missing, record sharing alone will not make records readable. |
| What baseline access does the user have to records they do not own? | OWD | Private, Public Read Only, Public Read/Write, Controlled by Parent, or Full Access where applicable |
| What can the user do to a record they can access? | Object permissions + record-level access + field-level security + other controls | Edit requires the relevant permissions and record Edit access; FLS can prevent editing particular fields. |
| Does the record owner always have Edit? | No | Ownership is not a substitute for object Edit permission or other required permissions. |

### Important nuance: “Owner = profile controls everything” is shorthand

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