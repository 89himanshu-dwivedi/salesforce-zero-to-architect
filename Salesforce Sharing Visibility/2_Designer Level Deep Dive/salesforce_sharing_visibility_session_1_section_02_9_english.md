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

## 4. Important Architecture Clarifications

- **Object permissions and record sharing are separate layers.** Read/Edit on the Case object does not, by itself, make every Case record visible.
- **Case visibility does not guarantee access to every related record.** Evaluate Account, Contact, Contract, Asset, and Opportunity access separately.
- **Public Read/Write is broad.** Do not apply it merely because a support workflow may need access to related customer information.
- **Private OWD is only the baseline.** Ownership, role hierarchy, sharing rules, teams, View All/Modify All permissions, and other supported mechanisms may expand access.
- **Sharing does not replace object permissions or field-level security (FLS).** Users need appropriate object permissions and field access as well as record access.
- **Case Teams can support targeted collaboration**, but verify exactly which records and actions the team configuration grants in the target org.

## 5. Salesforce Current Status — 2026

| Area | Current design takeaway | Admin / Architect impact |
|---|---|---|
| OWD | OWD establishes the record-sharing baseline for supported objects | Choose the least-permissive baseline that satisfies the business requirement |
| Related records | Access to a Case and access to related Account, Contact, Contract, Asset, or Opportunity records must be evaluated separately | Test each relationship and user persona; do not assume access to related records |
| Sharing Rules and Groups | Sharing Rules can grant record access to defined users/groups when supported by the object's sharing model | Prefer targeted grants over org-wide Public Read/Write when confidentiality matters |
| Case Teams | Case Teams support collaboration on individual Cases | Use them where appropriate while validating the exact access they provide |
| Least privilege | Broad permissions can override the practical restrictions expected from sharing baselines | Audit View All/Modify All, object permissions, FLS, and special permissions |

**Verification note:** This table summarizes durable Salesforce security-design principles; it does not claim a newly introduced 2026 release change. Check current Salesforce Help and release documentation for object-specific behavior and org-specific features.

## 6. Practical Example

A company has 100 sales reps and 20 support agents. Sales Opportunities contain confidential pricing and negotiation details. Support agents need to resolve product issues and may need selected customer and asset information.

A sensible design process is:

1. Keep sensitive sales records on a restrictive sharing baseline where the business requires it.
2. Give support agents the minimum object permissions needed for Cases and required related objects.
3. Use queues, Case Teams, groups, sharing rules, and other supported mechanisms to grant access to the specific records needed.
4. Determine whether a support agent needs read access, edit access, or only a limited subset of fields.
5. Test with representative Sales Rep, Support Agent, Support Manager, and Admin users.
6. Verify both positive access (can perform the job) and negative access (cannot see unrelated confidential records).

## 7. Interview Q&A

**Q1. Should Account, Contact, Contract, and Asset OWD always be Public Read/Write because Cases may relate to them?**  
No. Treat generic recommendations as context-dependent guidance. Choose access based on business needs, confidentiality, and least privilege.

**Q2. If a support agent can open a Case, can they automatically see its Account and Contact?**  
Do not assume so. Validate the user's access to each related record and the relevant object and field permissions.

**Q3. Why can Public Read/Write be risky in a combined Sales + Support org?**  
It can expose customer and deal context beyond the intended audience and may allow users to edit records they do not own.

**Q4. What alternatives can provide targeted support access?**  
Depending on the object and requirement: public groups with sharing rules, ownership/queues, Case Teams, and other supported sharing mechanisms.

**Q5. Does setting OWD to Private guarantee that no other user can access the record?**  
No. OWD is the baseline. Role hierarchy, sharing rules, teams, manual or programmatic sharing where supported, and elevated permissions can expand access.

## 8. Common Gotchas

- Confusing object-level Read/Edit with access to every individual record.
- Assuming Case access automatically provides access to all related records.
- Granting Public Read/Write to solve one support use case without assessing sales confidentiality.
- Forgetting that field-level security can restrict fields even when record access exists.
- Testing only as an administrator, whose elevated permissions may hide access-design defects.

## 9. Summary

- Cases rely on related customer and product records, but each access path must be validated.
- A support-centric org may justify broader access; a combined Sales + Support org often needs more selective sharing.
- Do not blindly apply Public Read/Write. Start with business requirements and least privilege.
- Use targeted sharing and collaboration features, then test access as real user personas.

## 10. Official Salesforce References

- Salesforce Help — Sharing Settings: https://help.salesforce.com/s/articleView?id=sf.security_sharing.htm&type=5
- Salesforce Help — Case Teams: https://help.salesforce.com/s/articleView?id=sf.case_teams.htm&type=5
- Salesforce Help — Sharing Rules: https://help.salesforce.com/s/articleView?id=sf.security_sharing_rules.htm&type=5
- Salesforce Help — Object Permissions: https://help.salesforce.com/s/articleView?id=sf.perm_sets_object_perms.htm&type=5

## 11. No-Skip Checklist

- [x] Case's relationship with Account, Contact, Contract, Asset, and Opportunity preserved.
- [x] Original Public Read/Write recommendation and its stated rationale preserved.
- [x] Sales confidentiality conflict preserved.
- [x] Pure support vs. Sales + Support distinction preserved.
- [x] Selective access options, 2026 status table, examples, and interview Q&A added separately.
