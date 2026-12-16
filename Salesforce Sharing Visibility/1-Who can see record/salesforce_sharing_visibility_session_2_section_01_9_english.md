# 01.9 — Implicit Sharing: Automatic Behaviour for Account / Contact / Opportunity / Case

## 1. Your Original Content — Preserved

Implicit sharing is built-in Salesforce behaviour. It cannot be switched off as a whole, although some aspects can be configured. It applies to relationships involving **standard objects** such as Account, Contact, Opportunity, and Case; the same standard implicit-sharing behaviour does not apply to custom objects.

### ⬆ Parent Implicit Sharing — Child to Parent

When a user has access to an Opportunity, Case, or Contact, the user may automatically receive **Read** access to the related parent Account under the applicable conditions. A separate sharing rule is not required for this built-in behaviour.

### ⬇ Child Implicit Sharing — Parent to Child

A user with Account access may receive access to related Contacts, Opportunities, and Cases. Child access is configured through Role settings:

- `No Access`
- `View`
- `Edit`

### Original examples

**Example 1 — Opportunity access → Parent Account Read**
A sales user receives access to an Opportunity → parent implicit sharing may automatically provide Read access to its Account.

**Example 2 — Account access → Child access**
A user has access to an Account / owns the Account → related Contact, Opportunity, or Case View/Edit access may be provided according to the Role's child-access settings.

### Where do you configure it?

Go to **Setup → Roles → Edit a Role**. Child-access dropdowns include:

- **Contact Access**
- **Opportunity Access**
- **Case Access**

Options generally include `No Access`, `View`, and `Edit`. Available options can vary with the Salesforce UI and object configuration; according to the original notes, `No Access` for Contact and Case is available when Account OWD is `Private`.

## 2. Important Clarifications

| Point | Practical meaning |
|---|---|
| **Implicit access follows specific rules** | Access to a child record does not mean every parent record is automatically accessible in every scenario. The result depends on the standard-object relationship and Salesforce implicit-sharing rules. |
| **Parent access is generally read-only** | Child-record access can provide implicit Read access to the parent Account; do not assume it grants Account Edit access. |
| **Child access is configurable** | Access to related Contacts, Opportunities, and Cases depends on Role settings and object/OWD configuration. |
| **Do not assume the same behaviour for custom objects** | Standard implicit-sharing rules for Account/Contact/Opportunity/Case should not be assumed for custom objects. Check the relationship type and sharing configuration. |
| **Other access layers still apply** | Object permissions and Field-Level Security (FLS) remain relevant; implicit record access does not replace them. |

## 3. Quick Flow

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