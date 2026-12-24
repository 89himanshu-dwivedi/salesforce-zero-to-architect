# Section 02.11 — OWD Limitations: You May Be Blocked from Changing Private Back to Public (Apex Sharing Dependency)

## 1. Your Original Content — Preserved

**OWD Limitations — You cannot change Private back to Public (Apex Sharing lock)**

### Limitation 1 — Master-detail detail side
When a custom object is on the detail side of a master-detail relationship, its OWD remains `Controlled by Parent` and the field is not editable.

### Limitation 2 — Private → Public change is blocked

**Step 1**  
Set the custom object's OWD to `Private`.

**Step 2**  
Because it is Private, Salesforce creates a share object (for example, `MyObject__Share`).

**Step 3**  
Write Apex code that inserts rows into that share table (programmatic sharing).

**Step 4 — Blocked**  
You can no longer change OWD from `Private` to `Public` because the share object and its Apex references still exist.

Memorable analogy: This is like trying to delete a field that is still used by an Apex class. Salesforce complains that “the field is still referenced.” Similarly, clear the share-object references before changing OWD.

**Design implication:** If the object might become public in the future, think carefully before depending heavily on Apex sharing. Apex sharing effectively locks your OWD.

## 2. Explanation and Important Nuance

This section covers two different concepts:

1. **Master-detail constraint:** Access to a detail-side custom object's records is controlled by the parent. Therefore, the detail object cannot have an independent OWD setting; Setup shows `Controlled by Parent`.
2. **Apex-managed sharing dependency:** Programmatic sharing on a custom object can use a share table (`ObjectName__Share`) and Apex code. If Apex-managed sharing infrastructure or code references block an OWD change, dependent Apex references and share-table usage may need to be resolved before switching from `Private` to a less restrictive setting.

### Important nuance

Do not oversimplify this to “Apex sharing always permanently locks OWD.” The exact restriction depends on the custom object's share object, Apex references, and current metadata/dependency state. Before changing OWD, inspect Setup/dependency errors and follow current official documentation. Deleting share rows alone may not be enough; references can also exist in Apex code, triggers, tests, metadata, deployments, and integrations.

## 3. The Two Limitations — Comparison

| Limitation | What happens | Admin / Architect action |
|---|---|---|
| Master-detail detail side | Detail records inherit sharing from the parent; there is no independent OWD | Carefully assess structural changes such as converting the relationship to a lookup; do not try to solve it by editing OWD |
| Apex-managed sharing dependency | A custom object's share table and Apex references may block an OWD transition | Identify dependencies, update code/metadata, regression-test, and then plan the OWD change |

## 4. Dependency Flow

```mermaid
flowchart TD
    A[Custom object OWD = Private] --> B[Share object / programmatic sharing used]
    B --> C[Apex classes or other metadata reference sharing]
    C --> D[Attempt to change OWD]
    D --> E{Any blocking dependency remains?}
    E -->|Yes| F[Resolve references and retest]
    E -->|No| G[Validate OWD change in sandbox]
```

## 5. Safe Change Checklist

1. Confirm whether the object is a standalone custom object or the detail object in a master-detail relationship.
2. Inspect the object's current OWD and share-object support in Setup.
3. Search Apex classes, triggers, tests, relevant flows/integrations, metadata, and deployment packages for sharing-related references.
4. Understand `__Share` rows and `RowCause` usage; do not delete production records without impact analysis.
5. Test code/reference changes and the OWD transition in a sandbox.
6. Run sharing regression tests for owners, role hierarchy, sharing rules, manual/programmatic sharing, and intended users.
7. Prepare a rollback plan and stakeholder approval before deployment.
8. Verify access after the production change.

## 6. Salesforce Current Status — 2026

| Area | Current design takeaway | Admin / Architect impact |
|---|---|---|
| Master-detail detail OWD | Detail-side access is controlled by the parent | Editing independent OWD is not the solution; review the relationship model |
| Custom-object sharing | Supported custom objects can have a share object for record-level sharing | Understand share-table and Apex dependencies before changing the sharing model |
| Apex-managed sharing | Programmatic sharing relies on supported share-object structures and code references | Review `__Share`, `RowCause`, and Apex references before OWD transitions |
| 2026 release status | This note describes platform constraints and design cautions, not a newly verified 2026 feature launch | Check current Salesforce Help/release notes and the exact metadata error for current specifics |

**Verification note:** No new 2026 release change is asserted here. Confirm the precise blocking condition against current Salesforce documentation and dependency/error details in the target org.

## 7. Practical Example

A custom object `Territory_Plan__c` is Private. Apex code inserts `Territory_Plan__Share` rows to let selected regional managers see plans owned by other users. Later, the business wants the object to become Public Read Only.

Before changing OWD, the architect should:
- locate Apex and metadata references to `Territory_Plan__Share`;
- review how share rows and `RowCause` are created and maintained;
- determine which dependencies Salesforce requires to be removed or changed;
- update and test the code in a sandbox;
- verify that the target OWD can be saved;
- retest access for owners, regional managers, and other users.

Do not blindly delete share records or remove Apex code in production just to make the OWD dropdown editable.

## 8. Interview Q&A

**Q1. Why is OWD not editable for the detail side of a master-detail relationship?**  
Because the detail record inherits record access from its master. It does not have an independent OWD setting.

**Q2. What is the purpose of a custom object's `__Share` object?**  
It stores record-sharing entries for supported custom-object sharing scenarios, including Apex-managed sharing where configured.

**Q3. Can Apex-managed sharing make a future OWD change more complicated?**  
Yes. Share-object usage and Apex/metadata references may need to be resolved before changing the sharing model. Inspect the exact dependency and error rather than assuming a universal rule.

**Q4. Is the rule simply “Apex sharing permanently locks OWD”?**  
No. That is an oversimplification. The actual constraint depends on the custom object and its share-object/code/metadata dependencies.

**Q5. What should an architect do before changing OWD?**  
Inventory dependencies, inspect share-object and `RowCause` usage, test changes in a sandbox, run access regression tests, and plan rollback.

## 9. Common Gotchas

- Trying to edit OWD on the detail side of a master-detail relationship.
- Assuming every custom object has identical sharing behavior regardless of configuration.
- Treating the share object as the only possible dependency; Apex and metadata references also matter.
- Deleting share rows or Apex code without understanding the business logic and `RowCause`.
- Assuming that a change that saves successfully automatically produces the intended access; test the final sharing behavior.

## 10. Summary

- Master-detail detail records inherit access from the parent and do not have independent OWD.
- Apex-managed sharing can create dependencies that complicate changing a custom object's OWD.
- “Apex sharing permanently locks OWD” is too broad; confirm the exact dependency and platform error.
- Inspect code and metadata, test in a sandbox, and verify access after the change.

## 11. Official Salesforce References

- Salesforce Help — Sharing Settings: https://help.salesforce.com/s/articleView?id=sf.security_sharing.htm&type=5
- Salesforce Apex Developer Guide — Sharing a Record Using Apex: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_bulk_sharing.htm
- Salesforce Architects — Record-Level Security: https://architect.salesforce.com/docs/architect/fundamentals/guide/record-level-security

## 12. No-Skip Checklist

- [x] Master-detail detail-side OWD limitation preserved.
- [x] Private → Public scenario and all four original steps preserved.
- [x] Share-object and Apex-reference analogy preserved.
- [x] Design implication about future public access preserved.
- [x] Nuance, 2026 status table, dependency flow, and change checklist added separately.
