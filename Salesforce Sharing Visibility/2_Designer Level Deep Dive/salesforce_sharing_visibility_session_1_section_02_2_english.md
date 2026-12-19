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

## 4. Permission Sets: The Similarity and the Difference

Profiles, permission sets, and permission set groups generally **grant** object, field, and user permissions; they are not deny-lists. If a permission is enabled through any applicable assignment, turning it off in another assignment does not negate that grant.

**Muting Permission Set exception:** A muting permission set can mute selected permissions **inside its associated Permission Set Group**. It does not remove the same permission if the user receives it from a profile, a directly assigned permission set, or another permission set group. A group can have at most one muting permission set.

To revoke a permission, identify and remove every applicable grant (or redesign assignments); muting is scoped to its group.

## 5. Salesforce Current Status — 2026

| Status / update | What it means | Practical admin impact |
|---|---|---|
| Current Salesforce Help continues to define OWD as the baseline and says other sharing tools grant additional access rather than restrict beyond OWD. | The central record-sharing principle remains valid. | Design from the least-permissive suitable baseline, then add access intentionally. |
| Current Salesforce documentation also describes Restriction Rules as a separate way to further scope record visibility for supported objects and users. | “Sharing never blocks” is a simplification, not a claim that Salesforce has no record-filtering feature. | Check object and feature support before relying on a Restriction Rule. |
| Current Help documents muting as scoped to one Permission Set Group; the same permission granted elsewhere remains effective. | Muting is not a global deny permission. | Audit every profile, direct permission set, and other PSG assignment when revoking access. |
| **No specific 2026 change to this core principle was verified in the official references checked for this section.** | This table records current documented behavior, not an invented release-note claim. | Re-check release notes for the target org's release and enabled features before a production redesign. |

## 6. Interview Q&A

**Q1. Can a sharing rule deny access to a record?**  
No. Sharing rules grant access; they are not deny rules. Use an appropriately restrictive baseline and review other access paths.

**Q2. If Opportunity OWD is Public Read Only, can a sharing rule hide selected Opportunities from one group?**  
No. The broad OWD already grants record visibility to users who have object Read permission. A sharing rule cannot subtract that access. Reconsider a Private baseline if the business requirement calls for segmentation.

**Q3. Does Private OWD guarantee that only the owner can see a record?**  
No. Role hierarchy (where applicable), administrators, broad permissions such as View All/Modify All, implicit access, and explicit sharing can grant access.

**Q4. A profile grants Edit, but a permission set doesn't. Does the permission set remove Edit?**  
No. Assignments are additive. To revoke Edit, remove the grant from the profile and every other applicable assignment.

**Q5. Can a muting permission set remove a permission granted by the user's profile?**  
No. Muting affects only permissions contributed through its associated permission set group.

**Q6. What should you check after tightening OWD?**  
Sharing recalculation, roles/hierarchy, sharing rules, teams, manual and Apex shares, implicit sharing, object-level permissions, broad permissions, Restriction Rules where appropriate, and real-user test results.

## 7. Summary — Remember This

- **OWD is the baseline** for record access; choose it based on the most restrictive legitimate business requirement.
- **Sharing grants additional access; it does not subtract access already granted.**
- **Public Read Only means broad record visibility**, not “visible only to the right group.”
- `Private` still has exceptions and is not a substitute for auditing all access paths.
- Permission grants from profiles, permission sets, and PSGs are additive; muting only scopes permissions within its PSG.
- Restriction Rules are a separate feature that can further filter record visibility for supported scenarios.
- Test **effective access**, not just individual Setup settings.

## 8. Official References

1. [Salesforce Help — Organization-Wide Sharing Defaults](https://help.salesforce.com/s/articleView?id=sf.security_sharing_owd_about.htm&language=en_US&type=5)
2. [Salesforce Help — Sharing and Record Access Features](https://help.salesforce.com/s/articleView?id=sf.faq_getstart_how_does_the_sharing.htm&language=en_US&type=5)
3. [Salesforce Help — Sharing Considerations](https://help.salesforce.com/s/articleView?id=platform.security_sharing_considerations.htm&language=en_US&type=5)
4. [Salesforce Help — Revoke Permissions and Access](https://help.salesforce.com/s/articleView?id=permissions_revoking_access.htm&language=en_US&type=5)
5. [Salesforce Help — Muting Permission Sets](https://help.salesforce.com/s/articleView?id=perm_set_groups_muting.htm&language=en_US&type=5)
6. [Salesforce Architects — Platform Sharing Architecture](https://architect.salesforce.com/docs/architect/fundamentals/guide/platform-sharing-architecture.html)
7. [Salesforce Developers — Access Grants Under the Hood](https://developer.salesforce.com/docs/platform/salesforce-record-access-under-the-hood/guide/uth-grants.html)
