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

```mermaid
flowchart TD
    A[User has access to a child record] --> B[Check standard parent implicit-sharing rule]
    B --> C[Eligible parent Account: Read access may be granted]
    D[User has Account access] --> E[Check Role child-access settings]
    E --> F[Contact / Opportunity / Case: configured View or Edit access]
    C --> G[Verify object permissions, FLS, and actual record access]
    F --> G
```

## 4. Interview Q&A

**Q1. What is Implicit Sharing?**  
**Answer:** It is built-in Salesforce record-access behaviour that can provide access to parent or child records through certain standard-object relationships.

**Q2. In which direction does parent implicit sharing work?**  
**Answer:** Child to parent. Eligible access to a Contact, Opportunity, or Case can provide Read access to its related Account.

**Q3. In which direction does child implicit sharing work?**  
**Answer:** Parent to child. Account access can provide configured access to related Contacts, Opportunities, or Cases.

**Q4. Can implicit sharing be completely disabled?**  
**Answer:** The built-in implicit-sharing behaviour cannot be turned off as a whole. Some child-access settings can be configured through Roles.

**Q5. Does the same implicit sharing apply to custom objects?**  
**Answer:** Do not assume standard-object implicit-sharing rules apply to custom objects. Verify the custom relationship and sharing configuration separately.

## 5. Short Summary

- **Parent implicit:** access to a child record may provide Read access to its related parent Account.
- **Child implicit:** Account access can provide related standard child-record access according to Role settings.
- Child-access options can include `No Access`, `View`, and `Edit`.
- The built-in behaviour cannot be disabled as a whole, though some child-access settings are configurable.
- Continue to check object permissions and FLS.

## 6. Official References

- [Salesforce Help — Implicit Sharing](https://help.salesforce.com/s/articleView?id=sf.security_sharing_implicit.htm&language=en_US&type=5)
- [Salesforce Help — Controlling Access Using Hierarchies](https://help.salesforce.com/s/articleView?id=sf.security_controlling_access_using_hierarchies.htm&language=en_US&type=5)
- [Salesforce Architects — Platform Sharing Architecture](https://architect.salesforce.com/docs/architect/fundamentals/guide/platform-sharing-architecture.html)
