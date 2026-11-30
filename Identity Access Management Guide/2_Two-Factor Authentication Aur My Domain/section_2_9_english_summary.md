# Section 2.9 — What’s Next: Session Security, Licenses, and IdP vs SP

## 1. Section Purpose

This section is a roadmap / preview. Its purpose is to identify three topics to study before Monday. It is not yet a detailed implementation guide for those topics.

## 2. Original Source — Preserved

### 2.9
**What’s Next — Session Security, Licenses, and IdP vs SP**  
Three things to study before Monday

**Study these three topics before Monday**

**1 · Session Security**  
This is where  
High Assurance sessions  
come in — meaning which parts of the org can receive extra protection through 2FA.

**2 · Identity and External Identity Licenses**  
A short section — which licenses are available for authentication.

**3 · Identity Provider vs Service Provider**  
This is the foundation for the Single Sign-On deep dive. For now, just a first look.

## 3. Simple Explanation — Roadmap Preview

### 3.1 Session Security

Session Security helps determine the security level assigned to the current Salesforce session. A High Assurance session can enforce an additional verification requirement for sensitive resources or operations.

This does not mean that 2FA is prompted again for every action. An administrator can define which sensitive operations require a High Assurance session.

**Preview example:** Normal Salesforce access may use a Standard session, while a sensitive report/export or privileged setup action may require High Assurance.

### 3.2 Identity and External Identity Licenses

Some identity-related services are included with certain paid Salesforce editions. Additional license options are available for users who do not need full Salesforce application access, or for external/customer identity use cases.

When studying this topic, understand the **user type, object access, use case, and limits** associated with each license—not just its name.

For preview purposes, current Salesforce Help documents these license categories:
- Identity Only License — for employee identity services such as SSO.
- External Identity License — for Experience Cloud/customer identity users.
- Identity Verification Credits Add-On — for mobile SMS verification credits.

### 3.3 Identity Provider (IdP) vs Service Provider (SP)

Two roles are essential to understanding SSO:

- **Identity Provider (IdP):** authenticates the user.
- **Service Provider (SP):** trusts the IdP and provides access to its application/service.

Example:
- Google/Okta authenticates the user → Google/Okta is the IdP.
- Salesforce trusts that authentication and grants access to the org → Salesforce is the SP.

These are roles, not permanent product labels. Salesforce can act as an IdP, an SP, or both, depending on the use case.

## 4. Study Flow — Before Monday

### Step 1: Session Security
1. Understand the meaning of Standard vs High Assurance.
2. Review Session Security Levels in Session Settings.
3. Understand how the session level associated with a login method affects sensitive operations.
4. Understand the difference between MFA, SSO, and High Assurance.

**Expected outcome:** Be able to explain how a High Assurance session can enforce step-up authentication for sensitive operations.

### Step 2: Identity & External Identity Licenses
1. Review identity services included with standard paid Salesforce licenses.
2. Understand the difference between Identity Only and External Identity.
3. Understand the purpose of the Identity Verification Credits Add-On.
4. Compare licenses by user type, object access, and business use case.

**Expected outcome:** Be able to explain the appropriate license category for an employee SSO use case versus a customer/Experience Cloud identity use case.

### Step 3: Identity Provider vs Service Provider
1. Understand the IdP and SP definitions.
2. Draw one SSO login flow.
3. Understand the example of Google/Okta as IdP and Salesforce as SP.
4. Understand the reverse direction: Salesforce as IdP and an external application as SP.

**Expected outcome:** Be able to identify the IdP, SP, user, and authentication response in an SSO architecture diagram.

## 5. Current Salesforce Comparison (2026)

| Roadmap topic | What the source says | Clarification from current Salesforce documentation |
|---|---|---|
| Session Security | High Assurance sessions provide extra 2FA protection to parts of the org | Session Security Levels classify login methods as Standard or High Assurance. Policies can require High Assurance for sensitive resources/operations. |
| High Assurance and MFA | High Assurance is introduced in the context of 2FA | MFA login is High Assurance by default. SAML and Authentication Provider methods are Standard by default; a SAML assertion’s `SessionLevel` attribute can signal the session level. |
| Identity licenses | A short section about available authentication licenses | Salesforce documents Identity Only, External Identity, and Identity Verification Credits Add-On license categories. |
| Identity services in paid licenses | The source does not provide details | Salesforce Help says platform identity services are included with paid Enterprise, Unlimited, Performance, and Developer Edition licenses. |
| Identity Only | The source only names the topic | Intended for employees who need identity services such as SSO but not the full Salesforce application. The license has object-access restrictions; verify current contract/edition entitlements. |
| External Identity | The source only names the topic | Intended for external/customer identity use cases, commonly Experience Cloud users who don't already have a community license. Object access and active-user pricing/limits matter. |
| IdP vs SP | Foundation for the SSO deep dive | The IdP authenticates the user; the SP trusts the IdP's authentication and provides application access. Salesforce can act as IdP, SP, or both. |
| Protocols | The source does not provide protocol details yet | Salesforce SSO documentation covers SAML and OpenID Connect. Protocol choice and configuration belong to the later deep dive. |

### 2026 Corrections / Clarifications

1. **High Assurance is a session security level, not another name for MFA.** MFA is one authentication method that can produce a High Assurance session.
2. **High Assurance is not automatically required for every page/action.** Administrators configure policies for selected sensitive resources and operations.
3. **The SSO provider’s session level matters.** If an external IdP performs MFA, Salesforce session-level configuration and the authentication signals from the IdP must align.
4. **Identity Only and External Identity are not interchangeable.** Their intended users and object access differ.
5. **IdP/SP are roles in a trust relationship.** Salesforce can act as either role, or both in different SSO integrations.

## 6. Additional / Missing Knowledge

| Additional point | Why it matters |
|---|---|
| Standard vs High Assurance | Prevents the common mistake of treating every authenticated session as equally trusted. |
| Step-up authentication | A user may already be logged in but still need stronger verification before a sensitive operation. |
| MFA signals from IdP | For SSO, Salesforce may need supported authentication-method signals to recognize MFA completed at the external IdP and avoid an unnecessary second challenge. |
| License object access | A license name alone is not enough; verify which standard/custom objects and features the user can access. |
| Active-user licensing | External Identity licensing may be based on blocks of active users; model expected login volume and contract terms. |
| SAML vs OpenID Connect | Both support federated SSO but use different message/token formats and configuration patterns. This is part of the later SSO deep dive. |

## 7. Recommended Study Order

1. First understand **Session Security**: Standard, High Assurance, and session-level policies.
2. Then study **Identity Licenses**: Identity Only vs External Identity vs verification credits.
3. Finally study **IdP vs SP**: understand the trust relationship before learning SAML/OIDC configuration.

Do not jump directly into detailed SAML setup before the IdP/SP roles are clear.

## 8. Quick Revision

| Term | One-line meaning |
|---|---|
| Session Security | Controls the security level associated with an authenticated Salesforce session. |
| Standard Session | Default/lower session security level for many login methods. |
| High Assurance | Stronger session level that can be required for sensitive operations. |
| Identity Only | Identity services for users who do not need the full Salesforce application. |
| External Identity | Identity licensing for external/customer identity scenarios. |
| IdP | System that authenticates the user. |
| SP | Application that trusts the IdP and provides access. |
| SAML / OIDC | Federated authentication protocols used for SSO. |

## 9. Interview Q&A — Preview Level

**Q1. What is a High Assurance session?**  
A Salesforce session assigned a stronger security level that can be required for selected sensitive operations.

**Q2. Is High Assurance the same as MFA?**  
No. MFA is an authentication method; High Assurance is the session security level that can result from an authentication method or trusted SSO signal.

**Q3. What is the difference between Identity Only and External Identity?**  
Identity Only is intended for employee identity services such as SSO without full Salesforce application access. External Identity is intended for external/customer identity use cases.

**Q4. What is an Identity Provider?**  
The system that authenticates the user and provides an authentication result to a relying application.

**Q5. What is a Service Provider?**  
The application that trusts the Identity Provider's authentication result and grants access to its service.

**Q6. Can Salesforce be both IdP and SP?**  
Yes. Salesforce can act as an SP when users sign in to Salesforce through an external IdP, and as an IdP when users use Salesforce credentials to access another application.

## 10. Board-Level Answer

“The next study block builds the foundation for secure Salesforce identity architecture. Session Security explains how we assign trust levels to authenticated sessions and protect sensitive operations with High Assurance requirements. Identity licensing explains which license model fits employee identity-only access versus external customer identity. Finally, IdP and SP clarify the trust relationship behind SSO and prepare us for the SAML and OpenID Connect deep dive.”

## 11. Official Salesforce References

1. [Modify Session Security Settings](https://help.salesforce.com/s/articleView?id=xcloud.admin_sessions.htm&language=en_US&type=5)
2. [Understand the Relationship Between MFA and a High Assurance Login Session](https://help.salesforce.com/s/articleView?id=sf.understand_mfa_high_assurance_login_session.htm&language=en_US&type=5)
3. [Salesforce Identity Licenses](https://help.salesforce.com/s/articleView?id=xcloud.identity_licenses.htm&language=en_US&type=5)
4. [Single Sign-On](https://help.salesforce.com/s/articleView?id=sf.sso_about.htm&language=en_US&type=5)
5. [MFA with an SSO Identity Provider](https://help.salesforce.com/s/articleView?id=xcloud.mfa_sso_thirdparty_idp.htm&language=en_US&type=5)

## 12. No-Skip Checklist

- [ ] Section title: What’s Next — Session Security, Licenses, and IdP vs SP.
- [ ] Three topics to study before Monday.
- [ ] Topic 1: Session Security.
- [ ] High Assurance sessions.
- [ ] Which parts of the org can receive extra protection through 2FA.
- [ ] Topic 2: Identity and External Identity Licenses.
- [ ] License categories available for authentication.
- [ ] Topic 3: Identity Provider vs Service Provider.
- [ ] Foundation for the SSO deep dive.
- [ ] Preserve the source scope: “for now, just a first look.”
- [ ] Study flow for all three topics.
- [ ] Current Salesforce 2026 comparison.
- [ ] High Assurance vs MFA clarification.
- [ ] Identity Only vs External Identity distinction.
- [ ] IdP vs SP roles and Salesforce can act as either/both.
- [ ] Additional / Missing Knowledge.
- [ ] Recommended study order.
- [ ] Quick Revision.
- [ ] Interview Q&A.
- [ ] Board-Level Answer.
- [ ] Official Salesforce references.
