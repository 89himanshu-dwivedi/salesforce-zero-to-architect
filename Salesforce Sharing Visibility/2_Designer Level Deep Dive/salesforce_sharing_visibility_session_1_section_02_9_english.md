# Section 02.9 — Salesforce Case Recommendations vs. Sales Reality: A Genuine Conflict

## 1. Your Original Content — Preserved

Salesforce Case Recommendation vs Sales Reality — a Genuine Conflict

The Case object does not operate in isolation. It is related to Account and may also relate to Contact, Contract, Asset, and Opportunity.

1. Account — Which customer's case it is
2. Contact — Who reported it
3. Contract / Asset — Which product or agreement it concerns
4. Case — The actual ticket

Salesforce's official recommendation: “To use Cases effectively, set the OWD for Account, Contact, Contract, and Asset to Public Read/Write.”

Rationale: a support agent may need to handle any customer's case, so the agent should be able to see the underlying records.

However, here is the conflict: in a sales-heavy org, Public Read/Write means every sales rep may be able to see another rep's customer, negotiation, and deal context. That is not acceptable in many sales organizations.

This is where the designer's job matters: do not blindly follow a generic Salesforce recommendation. Consider the nature of the business:
- Pure support org → the recommendation may fit.
- Sales and Support together → keep OWD Private where appropriate, and grant the support team access through Public Groups + Sharing Rules or Case Teams rather than blanket Read/Write.

## 2. Explanation

A Case is a support ticket, but an agent may need related records to understand and resolve it. For example, the agent may need to view the customer's Account, the reporting Contact, the relevant Asset, and the Contract.

**The architectural tension:** Support needs sufficient access to resolve issues, while Sales may need to protect customer relationships, pricing, negotiations, and Opportunity details. Giving every user broad read/write access across the org can violate least-privilege design.

**Architectural principle:** Design permissions and record sharing around the business requirement and the precise access required. Generic setup guidance should not be treated as a universal rule for every org.

### Access design options

| Requirement | Possible design | Important consideration |
|---|---|---|
| Support agents need to work on Cases | Case object permissions + Case ownership/queues/teams + appropriate sharing | Validate Case access and related-record access separately |
| Support needs to view related Accounts/Contacts | Criteria-based or owner-based sharing, public groups, teams, or supported account/contact access mechanisms | Sharing a Case alone does not automatically grant access to every related record |
| Sales records must remain confidential | Private OWD where appropriate, minimum object permissions, narrowly scoped sharing | Private OWD is not zero access; check additional sharing and permissions |
| Cross-functional collaboration on selected Cases | Case Teams / targeted sharing | Verify the scope and supported related records for the configured team access |

## 3. Access Model Diagram

```mermaid
flowchart TD
    A[Business requirements] --> B{Org profile}
    B -->|Support-centric| C[Validate broader access needs]
    B -->|Sales + Support| D[Keep sensitive sales data restricted]
    C --> E[Set object permissions and sharing]
    D --> F[Grant support access selectively]
    E --> G[Test as each user persona]
    F --> G
    G --> H[Verify Case and related-record access separately]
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
