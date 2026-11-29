# Section 2.5 — Lightning Login: A Confusing Name, a Different Purpose

## Core Concept
Lightning Login is not exclusive to Lightning Experience. Salesforce Help says it is available in both Salesforce Classic and Lightning Experience. It is a password-free login option: the user selects/enters a username, approves a Salesforce Authenticator notification, and verifies identity on the phone with a fingerprint or PIN.

## Ideal Flow
Select/enter username → Skip password → Salesforce Authenticator push → Approve on phone → Fingerprint/PIN verification → Login successful.

## Flow

### Normal / Success Path
1. Admin makes the user eligible for Lightning Login.
2. User opens personal settings / Advanced User Details and selects **Enroll in Lightning Login**.
3. Salesforce Authenticator version 2 or later is installed and connected to the Salesforce account.
4. On the login page, select the saved Lightning Login-enabled username, or enter the username and skip the password.
5. A push arrives; the user approves it.
6. The user verifies with a fingerprint or PIN on the phone.
7. Login completes.

### Failure / Error Path
- Phone unavailable, push missing, request denied, or phone verification fails: password-free approval does not complete.
- An enrolled user can still log in with username and password when the mobile device is unavailable.
- If Salesforce Authenticator is disconnected from the Salesforce account, Lightning Login is unavailable until it is connected again.

### Watch-outs
- Lightning Login is not Lightning Experience-only.
- The user self-enrolls; an admin cannot enroll on the user's behalf.
- Salesforce Authenticator v2 or later is required.
- Lightning Login is not supported for external / Experience Cloud users.
- The default session security level is **Standard**, not High Assurance.
- If org MFA is enabled, enrollment can require an additional username/password login; select **Allow Lightning Login next time**.

## Reality Check — Session Experience
The session observed a password prompt followed by a Lightning Login push in some cases. Current Salesforce Help documents a specific scenario: when org MFA is enabled, the user might need one more username/password login during enrollment and must select **Allow Lightning Login next time**. Therefore, do not automatically classify every password-then-push experience as a defect. Test repeated unexpected behavior.

## Source Comparison

| Item | Training source |
|---|---|
| Enrollment | User selects Enroll in Lightning Login |
| Requirement | Salesforce Authenticator app + connected account |
| Works in | Classic and Lightning Experience |
| Naming confusion | Not Lightning Experience-only |
| Ideal behavior | Username → push → approve → login; no password typed |
| Reality check | Sometimes password prompt appeared before push |

## Current Salesforce Comparison (2026)

| Training statement | Current Salesforce behavior / correction |
|---|---|
| Lightning Login is passwordless | Confirmed. Salesforce Authenticator v2+ and phone-side PIN or fingerprint are used. |
| Classic and Lightning supported | Confirmed by Salesforce Help. |
| User must enroll | Confirmed. Admin makes the user eligible; the user self-enrolls. |
| Push then approve | Correct, with phone PIN/biometric verification as part of the process. |
| Password before push | Salesforce documents a one-time username/password step during enrollment when org MFA is enabled; select **Allow Lightning Login next time**. |
| Available to all users | Correction: internal users only; not supported for Experience Cloud/external users. Eligibility can be restricted with Lightning Login User permission. |
| Creates High Assurance session | Correction: default session level is Standard. |
| Replaces every MFA/security control | Do not assume this. Salesforce says it satisfies the contractual MFA factor requirement through phone possession plus PIN/biometric, but transaction security policies requiring MFA do not support Lightning Login. |
| Device activation | If device activation is required, enrolled users are directed to username/password and identity verification instead. |

## Additional / Missing Knowledge

| Additional point | Why relevant | Salesforce reference |
|---|---|---|
| Admin controls eligibility in Session Settings | Can allow all users or only Lightning Login User permission holders | [Enable Lightning Login](https://help.salesforce.com/s/articleView?id=sf.security_ll_enable.htm&type=5) |
| Monitor Login History and Identity Verification History | Helps rollout monitoring and troubleshooting | [Enable Lightning Login](https://help.salesforce.com/s/articleView?id=sf.security_ll_enable.htm&type=5) |
| Username/password remains fallback if phone unavailable | Recovery path | [Enroll in Lightning Login](https://help.salesforce.com/s/articleView?id=xcloud.security_ll_enroll.htm&type=5) |
| Passkey-based passwordless login is another 2026 option | Do not confuse passkeys with Lightning Login | [Passkey Login GA](https://help.salesforce.com/s/articleView?id=release-notes.rn_security_passkey_login.htm&release=260&type=5) |

## Verification Matrix

| Scenario | Expected verification |
|---|---|
| Eligible but not enrolled | Enroll option appears in personal settings |
| Normal login | Username → push → approve → PIN/biometric → login |
| Phone unavailable | Username/password fallback |
| Authenticator disconnected | Lightning Login unavailable until reconnected |
| MFA enabled during enrollment | One-time password login; select Allow Lightning Login next time |
| External user | Not supported |
| MFA transaction security policy | Lightning Login unsupported for that policy scenario |
| High Assurance resource | Confirm actual session level; default is Standard |

## Gotchas
- “Lightning” does not mean Lightning Experience-only.
- User self-enrolls; admin only grants eligibility.
- Authenticator v2+ is required.
- External users are unsupported.
- Standard is the default session level.
- Password prompt during MFA-enabled enrollment can be expected.
- Phone unavailable: username/password fallback.
- Transaction security policies requiring MFA are not supported with Lightning Login.

## Recommended Architect Approach
1. In Setup → Session Settings, verify Allow Lightning Login and decide whether to allow all users or only Lightning Login User permission holders.
2. Assign eligibility to intended internal users.
3. Have each user install Authenticator v2+, connect the account, and self-enroll.
4. Test Classic and Lightning Experience separately.
5. Test phone unavailable, deny/no-push, disconnected Authenticator, and MFA-enabled enrollment.
6. Review Standard vs High Assurance requirements and transaction-security policy compatibility before rollout.

## Interview Q&A
**Q1. What is Lightning Login?** Password-free login: username, Authenticator approval, then phone PIN/biometric.

**Q2. Does it require Lightning Experience?** No. Classic and Lightning Experience are both supported.

**Q3. Can an admin enroll a user?** No. Admin makes the user eligible; the user self-enrolls.

**Q4. Why might password be requested first?** With org MFA enabled, Salesforce may require a one-time username/password login during enrollment; select Allow Lightning Login next time.

**Q5. Does it create High Assurance?** No. Default session level is Standard.

## Board-Level Answer
Lightning Login is Salesforce's password-free login method for internal users. It works in Classic and Lightning Experience and uses Salesforce Authenticator v2+, push approval, and phone PIN/biometric verification. Users self-enroll after an admin grants eligibility. We validate fallback, transaction-security policy compatibility, and session assurance because Lightning Login defaults to Standard and is not supported for external users.

## Quick Revision
- Password-free; not Lightning Experience-only.
- Internal users only; user self-enrolls.
- Authenticator v2+; username → push → approve → PIN/biometric.
- Org MFA may cause a one-time password login during enrollment.
- Default session level = Standard.
- Phone unavailable: username/password fallback.

## No-Skip Checklist
- [ ] Misleading name clarified
- [ ] Password-free login flow
- [ ] Normal/success/failure/watch-outs
- [ ] Authenticator v2+ and connected account
- [ ] User self-enrollment
- [ ] Classic and Lightning support
- [ ] Password-then-push enrollment clarification
- [ ] Internal-user-only limitation
- [ ] Standard default session level
- [ ] Phone fallback and disconnected-app behavior
- [ ] Transaction security policy limitation
- [ ] Current Salesforce comparison and additional knowledge
- [ ] Verification matrix, gotchas, architect approach, Q&A

## Official Salesforce References
- [Lightning Login overview](https://help.salesforce.com/s/articleView?id=sf.security_ll_overview.htm&language=en_US&type=5)
- [Enable Lightning Login](https://help.salesforce.com/s/articleView?id=sf.security_ll_enable.htm&language=en_US&type=5)
- [Enroll in Lightning Login](https://help.salesforce.com/s/articleView?id=xcloud.security_ll_enroll.htm&language=en_US&type=5)
- [Modify Session Security Settings](https://help.salesforce.com/s/articleView?id=sf.admin_sessions.htm&language=en_US)
- [MFA User Experience](https://help.salesforce.com/s/articleView?id=xcloud.mfa_refine_experience.htm&language=en_US&type=5)
- [Passkey Login GA](https://help.salesforce.com/s/articleView?id=release-notes.rn_security_passkey_login.htm&language=en_US&release=260&type=5)
