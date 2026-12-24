# Section 02.10 — Sharing Recalculation: Changes Do Not Apply Instantly (Order of Operations)

## 1. Your Original Content — Preserved

Sharing Recalculation — Change Turant Apply Nahi Hota (Order of Operations)

Changing OWD is not just changing a dropdown. In the backend, Salesforce recalculates sharing rows.

1. **You change OWD** — Save the dropdown.
2. **Asynchronous recalculation starts** — The Salesforce backend engine runs.
3. **Intermediate window** — During this time, users may still see the old access.
4. **Email confirmation** — The admin / org primary contact receives an email — the change is now effective.

Analogy: Like uploading a change set, the change may not be available immediately. Salesforce processes it and sends a “ready” email. Sharing recalculation is similarly asynchronous.

Classic confusion: An admin changes OWD, tests immediately, and the user can still see records. The admin assumes the setting is not working.

Reality: recalculation may still be running. The larger the volume, the longer it may take.

Specifically, pay attention to this: when Account/Contact access is Controlled by Parent and you change Account default access, the changes are not effective until recalculation completes.

### Practical checklist — Before tightening OWD

- Write the replacement sharing rules first (plan them, but keep them ready rather than activating prematurely).
- Run full regression tests in a sandbox — determine who loses what access.
- Communicate the change to users — loss of access is also a change-management issue.
- Make the change during an off-peak / maintenance window.
- Wait for the recalculation confirmation email, then verify.
- Do all of this before a portal/community launch, not afterward.

## 2. Explanation

Changing Organization-Wide Defaults (OWD) may require Salesforce to recalculate existing record access. This process is called **sharing recalculation**. It can run asynchronously in the background, so do not assume that the final access state will be reflected for every user immediately after saving.

### Order of operations

```mermaid
flowchart LR
    A[OWD update and save] --> B[Background sharing recalculation]
    B --> C[Transition period: access may not yet reflect final state]
    C --> D[Recalculation completes]
    D --> E[Verify access and communicate completion]
```

**Important qualification:** Treat an email confirmation as a useful signal, but validate the actual completion signal and access behavior available in your org. There is no single fixed duration for every OWD update; time can depend on org size, sharing complexity, object relationships, and the amount of recalculation work.

## 3. Change Plan Before Tightening OWD

| Step | Action | Why |
|---|---|---|
| 1. Inventory | Document current OWD, role hierarchy, sharing rules, teams, manual/programmatic shares, and elevated permissions | Understand existing access paths |
| 2. Target design | Define and review required replacement sharing | Avoid accidentally breaking legitimate business access |
| 3. Sandbox testing | Test positive and negative access with representative personas | Validate intended access and confidential-data boundaries |
| 4. Communication | Inform impacted users, support teams, and owners | Access reduction can affect workflows and support load |
| 5. Schedule | Plan during a low-usage window if the impact warrants it | Reduce disruption and confusion |
| 6. Apply and monitor | Apply the approved change; monitor recalculation status/completion and errors | Avoid mistaking an intermediate state for the final state |
| 7. Verify | Test access with real user personas after completion | Confirm the design behaves as intended |
| 8. Rollback plan | Prepare recovery/rollback steps and identify the decision owner | Handle unexpected business impact safely |

## 4. Key Architecture Clarifications

- **Not every setting change has identical recalculation behavior or duration.** Check object-specific Salesforce documentation and the actual processing status in your org.
- **OWD is only the baseline.** Existing role hierarchy, sharing rules, teams, manual shares, Apex-managed sharing where applicable, and broad permissions can affect effective access.
- **Tightening OWD may remove access after recalculation**, but users may retain access through other valid grants or permissions. Verify record access and object permissions.
- **Controlled by Parent matters.** For supported child objects, access may follow the parent. A change to parent access can have downstream implications; validate the specific relationship and supported behavior.
- **Do not rely only on one user's immediate test.** Test representative roles and both allowed and denied scenarios after processing completes.
- **Avoid claiming a universal SLA.** Processing time depends on org-specific volume and complexity. Do not promise a fixed number of minutes or hours without authoritative, org-specific evidence.

## 5. Salesforce Current Status — 2026

| Area | Current design takeaway | Admin / Architect impact |
|---|---|---|
| Sharing recalculation | Some sharing-setting changes require background recalculation | Plan the change, monitor processing, and verify final access |
| OWD changes | Changing the baseline can affect many records and downstream access relationships | Treat high-impact changes as controlled deployments, not casual dropdown edits |
| Controlled by Parent | Parent access can affect access to supported related records | Test the exact parent-child relationship and relevant users |
| Completion signals | Salesforce may provide processing status or notifications depending on the operation | Use available org-specific signals, then verify behavior with test users |
| Release status | This section describes ongoing platform behavior, not a newly verified 2026 feature launch | Consult current Salesforce Help/release documentation for current specifics |

**Verification note:** No new 2026 feature change is asserted here. The operational advice is based on durable Salesforce sharing-design principles; exact recalculation behavior and notifications can vary by operation and should be checked against current official documentation.

## 6. Practical Example

An administrator changes Account OWD from Public Read/Write to Private in a Sales + Support org. Support agents still need access to certain Accounts and Cases.

A safe rollout might be:

1. Document the access users currently receive and the access they must retain.
2. Design and validate narrowly scoped replacement sharing mechanisms.
3. Test the proposed model in a sandbox with Sales, Support, Manager, and Admin personas.
4. Schedule and communicate the production change.
5. Apply the change and monitor the applicable recalculation process or status.
6. Wait for the operation to complete before concluding that the new sharing model has settled.
7. Verify intended access and ensure confidential records are no longer visible to unauthorized personas.
8. Investigate any remaining access through other sharing grants, object permissions, or elevated permissions.

## 7. Interview Q&A

**Q1. Why might a user still see records immediately after OWD is tightened?**  
A sharing recalculation or related processing may still be underway, or another valid access grant may continue to provide access. Verify completion and inspect all access paths.

**Q2. Does every OWD change complete in a fixed amount of time?**  
No. Duration can vary with the operation, data volume, sharing complexity, and org configuration. Do not assume a universal time.

**Q3. What should an admin do before tightening OWD?**  
Inventory current access, define replacement sharing, test in a sandbox, communicate the impact, plan the rollout, monitor processing, and verify with real user personas.

**Q4. If a user still sees a record after recalculation, does that prove OWD failed?**  
No. Check role hierarchy, sharing rules, teams, manual/programmatic shares where applicable, and broad permissions such as View All or Modify All.

**Q5. Why should Controlled by Parent relationships be tested carefully?**  
Access to supported child records can depend on the parent. A parent-access change may have downstream consequences that require relationship-specific validation.

## 8. Common Gotchas

- Testing immediately after saving and assuming the final state is already available.
- Treating an email as a replacement for actual access verification.
- Forgetting other grants that may still provide access after OWD is tightened.
- Ignoring sharing rules or replacement access design before reducing access.
- Testing only as an administrator instead of using representative users.
- Promising a fixed recalculation time without evidence.
- Making high-impact changes immediately before a portal/community launch without regression testing.

## 9. Summary

- OWD changes can trigger background sharing recalculation.
- During processing, access may not yet reflect the final intended state.
- Duration varies; do not assume a fixed SLA.
- Plan replacement sharing, test in a sandbox, communicate, monitor completion, and verify as real users.
- Explicitly check Controlled by Parent relationships and other access grants.

## 10. Official Salesforce References

- Salesforce Help — Sharing Settings: https://help.salesforce.com/s/articleView?id=sf.security_sharing.htm&type=5
- Salesforce Help — Sharing Rules: https://help.salesforce.com/s/articleView?id=sf.security_sharing_rules.htm&type=5
- Salesforce Architects — Record-Level Security: https://architect.salesforce.com/docs/architect/fundamentals/guide/record-level-security
- Salesforce Help: Search current Salesforce Help for “sharing recalculation” and the specific object/setting changed, because operation-specific behavior and notifications may differ.

## 11. No-Skip Checklist

- [x] OWD change and background sharing-row recalculation preserved.
- [x] Four-step sequence, intermediate access window, and email-confirmation note preserved.
- [x] Change-set analogy and classic admin confusion preserved.
- [x] Controlled by Parent scenario preserved.
- [x] All six original checklist items preserved.
- [x] Additional rollout plan, 2026 status table, interview Q&A, and gotchas added separately.
