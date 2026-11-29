# Section 2.6 — My Domain: Setup and Login Policies

## Core Concept
**My Domain is free as a standard Salesforce platform capability**; normal Salesforce org licensing/subscription still applies. My Domain gives an org a custom subdomain used for org-specific URLs, login-page branding, authentication services and login policies.

In Setup, search for **My Domain**.

## My Domain Setup — Show & Tell Click Path

### Step 1 — Register the Domain
1. Setup → My Domain.
2. Enter the desired custom subdomain.
3. Click **Check Availability**.
4. If available, click **Save**.

### Step 2 — Email / Confirmation
The source says Salesforce emails the admin when the domain is ready. Complete the confirmation/activation instructions. Current provisioning documentation says the admin receives an email when the new My Domain URLs are ready to deploy.

### Step 3 — Deploy to All Users
The current domain-change workflow uses **Deploy New Domain** (labels can differ between initial setup and later domain changes). After deployment, the new My Domain URLs become available to users and third parties.

### Step 4 — Configure / Brand
- Logo, colors and login-page branding
- Login-page settings
- Authentication services / SSO
- Login and redirect policies

## Flow

### Normal Setup Flow
Setup → My Domain → Enter custom subdomain → Check Availability → Save → Provisioning/confirmation email → Admin confirms deployment → Deploy New Domain / Deploy to Users → Configure branding, authentication and login policies.

### Success Path
- Unique subdomain accepted.
- Provisioning completes.
- Admin receives confirmation that new URLs are ready.
- Admin deploys the domain.
- New domain URLs become available; users access the org through its My Domain URL.

### Failure / Error Path
- Subdomain unavailable → choose another unique subdomain.
- Provisioning/confirmation incomplete → deployment cannot proceed; check Setup status and admin email.
- Old URL used with redirects disabled → user may see a restricted-domain/login error.
- Domain deployment can terminate active sessions and reset Salesforce connections; users may need to authenticate again.

## Timing / Deployment Watch-out
The training source recommends after-hours deployment because the domain may be briefly unavailable. Current Salesforce guidance recommends testing in a sandbox and deploying when org traffic is minimal (for example, a weekend). Active sessions can be terminated and connections reset. Do not assume identical downtime for every deployment; plan user communication and recovery.

## Login Policies — Main Decision

| Option | Behavior |
|---|---|
| **Prevent login from login.salesforce.com** | Users cannot log in through the generic production login page; they must use the org's custom My Domain URL. Current policy can also prevent login through `welcome.salesforce.com`. |
| **Redirect to same page within domain** | Redirects old/standard or instance-specific URL requests to the corresponding page on My Domain. |
| **Redirect with a warning** | Displays a warning telling users to use the new URL, then redirects. |
| **Do not redirect** | Does not redirect; users on generic, old or incorrect URLs may receive an error. Salesforce currently labels the no-redirect choice as recommended in relevant redirect settings, so identify the exact URL redirection setting being edited. |

## “Do Not Redirect” — Real-World Problem
The presenter's company had **Do not redirect** configured. As a new employee, the presenter repeatedly used the old/incorrect URL. Because no redirect occurred, an error appeared; they had to request password resets repeatedly and could access the org only through the email link.

**Learning:** This is the presenter's experience, not universal Salesforce behavior. Do not assume password reset is the root fix. Verify the correct My Domain URL, redirect policy, browser bookmarks, SSO launch URL and login-history error.

## Common-Sense Recommendation
Blocking `login.salesforce.com` after My Domain deployment can make sense for security and governance, **but first** migrate/test users, SSO, bookmarks, mobile login server, integrations/API clients, connected apps and support processes. The source mentions a “big trap” in the next section but does not describe it here, so it is not invented.

## Current Salesforce Comparison (2026)

| Training/source statement | Current Salesforce behavior / correction |
|---|---|
| My Domain is free | My Domain is a standard Salesforce platform capability; official setup pages do not specify a separate My Domain fee. Normal Salesforce licensing/subscription applies. |
| Register custom subdomain, Check Availability, Save | Managed through Setup → My Domain; Salesforce validates availability and provisions the domain. UI wording/release flow can vary. |
| Admin receives an email | Current provisioning docs say the admin receives email when new My Domain URLs are ready to deploy. |
| Deploy to all users | Current domain-change workflow uses **Deploy New Domain**; after deployment new URLs are available to all users and third parties. Initial setup labels can differ. |
| Configure branding/authentication | Supported: custom login-page branding, login policy and SSO/authentication services. Related settings can be in adjacent Setup pages. |
| Prevent login from login.salesforce.com | Current policy can block `login.salesforce.com` and `welcome.salesforce.com`; it can also affect instance-URL login. SOAP API login restriction is a separate setting. |
| Redirect same page / warning / do not redirect | Current Setup distinguishes My Domain URL redirections from instance-specific URL redirection. Confirm the exact URL type and policy before changing it. |
| Deploy after hours because domain is briefly down | Current guidance: test in sandbox, deploy during minimal traffic; active sessions can be terminated and connections reset. Salesforce does not promise identical fixed downtime for every org. |
| Do not redirect means user gets error | Confirmed for old/generic/incorrect URLs when login is restricted and redirects are disabled; Salesforce's 2026 troubleshooting article documents Restricted Domain errors. |
| Blocking login.salesforce.com blocks every SSO/API path | Not necessarily. Salesforce notes SAML/OAuth endpoints can continue to work; SOAP API login restriction is a separate setting. Validate each integration/authentication flow. |

## Additional / Missing Knowledge (Relevant Only)

| Additional point | Why relevant | Salesforce reference |
|---|---|---|
| Test My Domain changes in sandbox before production | URL changes can affect Salesforce-hosted domains, features, sessions and connected clients | [Deploy My Domain Changes](https://help.salesforce.com/s/articleView?id=domain_name_testing_and_rollout.htm&language=en_US&type=5) |
| Blocking generic login can require mobile login-server update | Users may need to select the org's My Domain login server in Salesforce mobile | [My Domain FAQ and Troubleshooting](https://help.salesforce.com/s/articleView?id=000390086&language=en_US&type=1) |
| SOAP API login restriction is separate | Blocking browser login does not mean every API login path is restricted identically | [Require SOAP API Calls to Log In with My Domain](https://help.salesforce.com/s/articleView?id=release-notes.rn_security_domains_soap_login.htm&language=en_US&release=234&type=5) |
| Incorrect instance URLs are no longer redirected starting Spring '26 | Use canonical My Domain URLs; instance names can change during refresh/migration | [My Domain Considerations](https://help.salesforce.com/s/articleView?id=domain_name_considerations.htm&language=en_US&type=5) |
| Redirect settings have been reorganized | Current Setup has Routing and Policies / Redirections sections; identify the exact URL redirection setting | [Manage My Domain Redirections](https://help.salesforce.com/s/articleView?id=release-notes.rn_security_domains_manage_redirections.htm&language=en_US&release=246&type=5) |

## Verification Matrix

| Test | Expected result |
|---|---|
| Subdomain availability | Salesforce accepts a unique available subdomain |
| Provisioning/confirmation | Admin sees domain ready for deployment |
| Deploy new domain | New URLs become active for users and third parties |
| Prevent generic login | `login.salesforce.com` / `welcome.salesforce.com` login is restricted as configured |
| Redirect same page | Old URL lands on matching My Domain page |
| Redirect with warning | Warning appears before redirect |
| Do not redirect | Old/generic URL does not redirect; restricted-domain error may appear |
| SSO/SAML/OAuth | Identity-provider login works as designed |
| SOAP API | API login endpoint behavior matches separate SOAP policy |
| Mobile app | Login server points to correct My Domain URL |
| Sessions/connections | Users can reauthenticate after deployment if sessions/connections reset |

## Gotchas
- My Domain is not a separately priced add-on; normal Salesforce licensing still applies.
- Do not block generic login before testing SSO, integrations, SOAP API, mobile, bookmarks and user communications.
- **Do not redirect** can cause Restricted Domain errors for users with old links/bookmarks.
- Do not use password resets to solve a wrong-login-URL issue.
- Deployment can terminate sessions and reset connections; test in sandbox and deploy at low traffic.
- Browser login restriction and SOAP API login restriction are separate controls.
- The “next section trap” is mentioned in the source but not described here; do not invent it.

## Recommended Architect Approach
1. Register/configure My Domain and test the change in a sandbox.
2. Validate branding, login page, authentication services and SSO/SAML/OAuth.
3. Inventory user entry points: bookmarks, email links, mobile login server, SSO launch URLs, integrations and API clients.
4. Communicate the canonical My Domain URL and update entry points.
5. Use appropriate redirect behavior during migration; test old links and deep links.
6. Only then restrict generic login; evaluate SOAP API login restriction separately.
7. Deploy in a low-traffic window with communication, monitoring and recovery plan.

## Interview Q&A

**Q1. What is My Domain?**  
A custom org-specific Salesforce domain used for stable org URLs, login-page branding, login policies and authentication/SSO configuration.

**Q2. Does My Domain cost extra?**  
It is a standard Salesforce platform capability, not a separately priced feature; normal org licensing applies.

**Q3. What does Prevent login from login.salesforce.com do?**  
It requires users to use the org's My Domain login URL instead of the generic production login page. The current policy also mentions `welcome.salesforce.com`.

**Q4. Difference between redirect to same page and redirect with warning?**  
Same-page mode redirects silently; warning mode displays a message before redirecting.

**Q5. What is the risk of Do not redirect?**  
Users with old/incorrect URLs may receive a Restricted Domain/login error and fail to reach the org.

**Q6. Does blocking login.salesforce.com automatically block SOAP API and all SSO?**  
No. SOAP API login restriction is separate, and Salesforce documents that SAML/OAuth endpoints can continue to work. Test each flow.

## Board-Level Answer
My Domain gives the org a dedicated custom Salesforce URL and enables controlled login, branding and authentication policies. We test the domain change in a sandbox, validate SSO and every user/integration entry point, communicate the canonical URL, and select redirect behavior carefully. Only after validation do we restrict generic login; SOAP API restrictions are evaluated separately. Production deployment is scheduled during low traffic because sessions and connections can be reset.

## Quick Revision
- Setup → My Domain → register subdomain → check availability → save → provision/confirm → deploy.
- My Domain is a standard capability; normal Salesforce licensing applies.
- Prevent generic login forces My Domain login.
- Same-page redirect = silent; warning redirect = message then redirect; do not redirect = old URL may fail.
- Test sandbox, SSO, mobile, API, bookmarks and deep links.
- Deployment can terminate sessions/reset connections; use a low-traffic window.
- Browser login and SOAP API login restrictions are separate.

## No-Skip Checklist
- [ ] My Domain is free / licensing clarification
- [ ] Setup navigation and subdomain registration
- [ ] Check Availability and Save
- [ ] Provisioning email/confirmation
- [ ] Deploy to users / Deploy New Domain terminology
- [ ] Branding, login page and authentication services
- [ ] After-hours / low-traffic deployment caution
- [ ] All four login policy options
- [ ] Do not redirect presenter experience
- [ ] Recommendation before blocking generic login
- [ ] Current Salesforce comparison (2026)
- [ ] Additional knowledge table
- [ ] Verification matrix
- [ ] Gotchas and architect approach
- [ ] Interview Q&A and Board-Level Answer

## Official Salesforce References
- [My Domain Overview](https://help.salesforce.com/s/articleView?id=domain_name_overview.htm&language=en_US)
- [Set the My Domain Login Policy](https://help.salesforce.com/s/articleView?id=sf.domain_name_setting_login_policy.htm&language=en_US&type=5)
- [My Domain Provisioning and Deployment](https://help.salesforce.com/s/articleView?id=domain_name_setup.htm&language=en_US&type=0)
- [Deploy My Domain Changes](https://help.salesforce.com/s/articleView?id=domain_name_testing_and_rollout.htm&language=en_US&type=5)
- [My Domain Considerations](https://help.salesforce.com/s/articleView?id=domain_name_considerations.htm&language=en_US&type=5)
- [My Domain FAQ and Troubleshooting (2026)](https://help.salesforce.com/s/articleView?id=000390086&language=en_US&type=1)
- [Restricted Domain Login Error (2026)](https://help.salesforce.com/s/articleView?id=000387792&language=en_US&type=1)
