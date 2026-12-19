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

The source notes capture a useful exam distinction, but the complete rule is broader:
- Object permissions determine whether the user can Read/Create/Edit/Delete the object.
- Record access controls whether the user can access a particular record and at what level.
- Ownership commonly gives the owner access to their record, but **does not override missing object permissions**, field-level security, record-type/business-process constraints, validation rules, or other applicable controls.
- The effective outcome depends on the object and full security configuration; do not treat Profile/Permission Set as the only control.

## 3. OWD Settings — What They Mean

| OWD option | Typical meaning |
|---|---|
| Private | Users generally see records they own or that are shared with them, plus access granted through hierarchy, permissions, and other supported mechanisms. |
| Public Read Only | Users with object Read permission can see all records, but editing still requires the relevant permissions and access. |
| Public Read/Write | Users with the necessary object permissions can read and edit all records. |
| Controlled by Parent | The detail record's access is derived from its master/parent relationship. Common for the detail side of master-detail relationships. |
| Full Access | Available only for particular objects/settings; grants broad access and should not be assumed to be a general OWD choice for every object. |

**Exam caution:** Available values differ by object. Not every object supports every OWD setting, and `Controlled by Parent` is not a general setting that can be applied to any object.

## 4. What the OWD Setup Page Shows

- **Object:** objects for which Salesforce exposes an independently configurable organization-wide default.
- **Default Internal Access:** baseline for internal users.
- **Default External Access:** baseline for external users, when that setting is applicable and displayed in the org.
- **Grant Access Using Hierarchies:** for supported objects, controls hierarchy-based access behavior. Standard objects have built-in hierarchy behavior; the configurable checkbox is associated with supported custom-object settings. Do not confuse it with queue-level hierarchy behavior.

### Why master-detail detail objects may be absent

For a detail object in a master-detail relationship, access is controlled by the master record. The detail object does not have an independent OWD setting, so it normally does not appear as an independently configurable row on the OWD page. Configure and test access at the master record and relationship level.

## 5. Diagnostic Example: “I Own It, Why Can't I Edit It?”

1. Verify the user's license and any required feature/permission-set license.
2. Check object-level **Edit** permission on the profile and assigned permission sets/permission set groups.
3. Check whether the record is actually owned by the user and whether the object has special behavior.
4. Check field-level security for the field being edited.
5. Check validation rules, record types, page/record access, flows, and other business logic that may block the update.
6. Test with the user's actual session or a representative test user.

OWD is usually not the reason an owner lacks **object-level Edit permission**. However, do not stop at the profile: permissions can come from multiple assignments, and business logic can also prevent a save.

## 6. Salesforce Current Status — 2026

| Status / update | What it means | Practical admin impact |
|---|---|---|
| Current Salesforce Help continues to describe OWD as the organization-wide baseline for record access. | The distinction between baseline record access and object permissions remains foundational. | Diagnose object permission and record access separately. |
| Master-detail detail records continue to inherit access from the master record rather than having an independent OWD baseline. | A detail object may not have its own editable OWD row. | Audit the master relationship and master record access when detail records are unexpectedly visible or hidden. |
| Internal and external access defaults are separate where external OWD settings apply. | External-user record access must be designed independently from internal-user access. | Check the actual OWD page and license model in the target org; the external column is not displayed identically in every org. |
| **No specific 2026 release change to the core OWD definition was verified in the official references checked for this section.** | This section reflects current documented behavior, not an invented release note. | Confirm current release notes and object-specific settings before production changes. |

## 7. Interview Q&A

**Q1. What does OWD determine?**  
It sets baseline record access for records users do not own. It does not replace license, object permissions, field security, or other controls.

**Q2. A user owns an Account but cannot edit it. Is OWD the likely cause?**  
Usually not if the user lacks object-level Edit permission. Check the license, object permissions from all assignments, FLS, and business logic. Effective access depends on the full configuration.

**Q3. If OWD is Private, can a manager see a subordinate's record?**  
Potentially yes, through role hierarchy where applicable, explicit sharing, permissions, or other supported access mechanisms. Private does not mean owner-only in every circumstance.

**Q4. Why is a master-detail detail object often missing from the OWD page?**  
Because its record access is controlled by the master record; it does not have an independent OWD setting.

**Q5. Does Public Read Only let users edit records?**  
It grants broad record visibility to users who have object Read permission, but it does not by itself grant Edit permission.

**Q6. Are Default Internal Access and Default External Access the same setting?**  
No. Where external OWD applies, Salesforce can configure separate baselines for internal and external users.

## 8. Summary

- OWD sets the baseline for records a user does **not own**.
- Ownership does **not** automatically grant every action; object permissions and other controls still apply.
- Diagnose object access, record access, and field access separately.
- OWD choices vary by object; do not assume every object supports every value.
- Master-detail detail records inherit access from their master and do not have an independent OWD setting.
- Internal and external OWD may differ.
- Verify effective access using a real or representative user.

## 9. Official References

1. [Salesforce Help — Organization-Wide Defaults](https://help.salesforce.com/s/articleView?id=sf.security_sharing_owd_about.htm&language=en_US&type=5)
2. [Salesforce Help — Sharing Settings](https://help.salesforce.com/s/articleView?id=sf.security_sharing_settings.htm&language=en_US&type=5)
3. [Salesforce Help — Object Permissions](https://help.salesforce.com/s/articleView?id=sf.permissions_object_perms.htm&language=en_US&type=5)
4. [Salesforce Help — Master-Detail Relationships](https://help.salesforce.com/s/articleView?id=sf.relationships_considerations.htm&language=en_US&type=5)
5. [Salesforce Architects — Platform Sharing Architecture](https://architect.salesforce.com/docs/architect/fundamentals/guide/platform-sharing-architecture.html)
6. [Salesforce Help — Field-Level Security](https://help.salesforce.com/s/articleView?id=sf.users_profiles_field_perms.htm&language=en_US&type=5)
