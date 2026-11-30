# Section 2.8 — Do Bade Gotchas: SSO Lockout Aur Toota Hua Playground

## 1. Topic Overview

Is section mein do practical incidents cover hain:
1. SSO ke saath `Prevent login from login.salesforce.com` enable karne se emergency admin access ka risk.
2. Trailhead Playground mein My Domain change karne se Playground lockout ka risk.

Dono ko production/practice ke real-world lessons ke roop mein samjho. Presenter ka Playground incident ek real experience hai; Salesforce ki official guidance bhi Playground ke My Domain settings ko change na karne ki warning deti hai.

## 2. Original Source — Preserved

### 2.8
**Do Bade Gotchas — SSO Lockout Aur Toota Hua Playground**  
Ye dono production/practice me sach me hue

### Gotcha 1 — SSO + "prevent login.salesforce.com" = poora org lock
Ye session ka sabse important practical insight tha.

SSO ke saath login.salesforce.com band karna  
SSO setup ho gaya  
SAML / IdP  
My Domain policy  
"prevent login.salesforce.com"  
SSO provider down ho gaya to?  
failure scenario

**Success**  
login.salesforce.com khula rakha  
admins ke liye  
Admin andar aa sakta hai  
policy fix / SSO disable

**Failure**  
Checkbox tick kar diya tha  
koi alternate raasta nahi  
KOI org me nahi ghus sakta  
Salesforce support case

### Flow labels from source
- Normal step
- Success path
- Failure / error path
- Watch-out

**Best practice (jo team follow karti hai)**  
login.salesforce.com ka raasta admins ke liye khula rakho, aur baaki sab users ko SSO se force karo. Isse SSO down hone par bhi org recover ho sakta hai.

### Gotcha 2 — Trailhead Playground me My Domain mat badlo
Presenter ne live demo me apna Trailhead org hamesha ke liye tod diya.

**Kya hua tha**  
Trailhead Playground  
practice org  
Naya My Domain naam  
"available" bhi dikha  
Save dabaya  
org se logout ho gaya  
Infinite redirect loop  
phir 404 error

### Flow labels from source
- Normal step
- Success path
- Failure / error path
- Watch-out

**Kyun hua**  
Trailhead Playground aapke Trailhead profile aur challenges se tightly linked hota hai. My Domain badalne se wo link toot jaata hai. Playground "Manage Playgrounds" me dikhta hai par kholte hi 404 deta hai.

**Rule:** My Domain hamesha Developer Edition / Sandbox me practice karo — Trailhead Playground me kabhi nahi.

### Infinite loop me fanse to kya karein
- Incognito / private window kholo — isse purane session aur cookies bypass ho jaate hain
- Ya normal browser ki poori cache + session tokens clear karo
- URL dhyaan se dekho — purana domain ab exist hi nahi karta, isliye purana URL kabhi kaam nahi karega
- LastPass / password managers purana URL yaad rakhte hain — unme naya domain update karo

## 3. Simple Explanation

### Gotcha 1: SSO outage aur emergency access

SSO mein Salesforce user ko authenticate karne ke liye external Identity Provider (IdP), jaise corporate identity system, par depend kar sakta hai. Agar IdP unavailable ho aur admins ke paas koi direct Salesforce login route na ho, to admins org mein enter karke SSO configuration repair nahi kar paayenge.

Isliye admin accounts ke liye direct Salesforce authentication ka tested emergency route rakhna zaroori hai.

**Important distinction:** `Prevent login from login.salesforce.com` My Domain policy org-wide hai. Ye ek checkbox se generic login ko sirf admins ke liye open aur baaki users ke liye closed nahi karta. Salesforce ki documented recommendation hai ki System Administrators ko SSO users ke roop mein configure na kiya jaye; unke paas direct Salesforce login hona chahiye.

### Gotcha 2: Trailhead Playground aur My Domain

Trailhead Playground mein My Domain pehle se enabled hota hai. Salesforce ki official guidance ke mutabik Playground ke My Domain name/settings ko change nahi karna chahiye, kyunki isse lockout ho sakta hai.

Presenter ka exact infinite redirect loop aur 404 wala incident source ka personal demo experience hai. Official Salesforce Help lockout risk ko confirm karta hai, lekin har case mein exact same redirect/404 sequence guaranteed nahi batata.

## 4. Flow — Normal, Success, Failure

### 4.1 Gotcha 1: SSO Lockout

**Normal / Working Path**
1. SAML SSO aur Identity Provider configure karo.
2. Admin authentication design ko separately review karo.
3. System Administrator accounts ko SSO-dependent login se exclude rakho; direct Salesforce username/password login test karo.
4. Non-admin users ke liye organization-approved SSO approach configure aur test karo.
5. My Domain login policy ke effect ko samjho: `Prevent login from login.salesforce.com` production mein generic `login.salesforce.com` aur `welcome.salesforce.com` access ko block karta hai; instance URL login bhi affected hota hai.
6. Emergency recovery procedure document aur periodically test karo.

**Success Path**
- SSO provider healthy hai: regular users SSO se login karte hain.
- SSO provider down hai: admins apne direct Salesforce login route se org access kar sakte hain.
- Admin SSO configuration, IdP connectivity ya login policy ko repair/disable kar sakta hai, approved change process ke through.

**Failure / Error Path**
- Admin accounts bhi SSO par dependent hain.
- IdP outage ho gaya.
- Generic login route bhi blocked hai aur admin ke paas tested alternate direct login nahi hai.
- Admin org access nahi kar pata; recovery ke liye Salesforce Support case ki zaroorat pad sakti hai.

**Watch-outs**
- Org-wide login policy ko admin-only exception samajhna galat hai.
- Admin ko SSO se exclude karna aur generic login URL ko sabke liye allow rakhna alag controls hain.
- Direct Salesforce login ka matlab ye nahi ki security controls hata do; strong password, MFA, least privilege, monitoring aur emergency credential protection maintain karo.
- Production change se pehle admin break-glass account ko real browser session mein test karo.

### 4.2 Gotcha 2: Trailhead Playground Lockout

**Normal / Working Path**
1. Trailhead Playground launch karo.
2. Setup → My Domain open karo.
3. Agar My Domain already deployed/enabled hai, settings ko as-is chhodo.
4. My Domain rename, edit ya reconfigure mat karo.
5. My Domain experiments Developer Edition org ya Sandbox mein karo.

**Success Path**
- Playground ka preconfigured My Domain untouched rehta hai.
- Trailhead profile aur hands-on challenge launch association normal kaam karti rehti hai.
- My Domain experiments ke liye separate Developer Edition/Sandbox use hota hai.

**Failure / Error Path**
- Playground mein My Domain name/settings change kar diye.
- Playground lockout ho sakta hai.
- Presenter ke case mein logout ke baad infinite redirect loop aur phir 404 dikha.
- Official Salesforce recovery: agar Playground username/password pata hai, incognito window se Trailhead open karke profile → Settings → Salesforce Hands-on Orgs → Connect an org use karo; credentials se sign in karo; phir kisi hands-on challenge se Launch karo.
- Agar username/password pata nahi hai, Salesforce Help ke mutabik locked Playground wapas access nahi ho sakta; naya Playground create karna pad sakta hai.

**Watch-outs**
- Sirf browser cache clear karna guaranteed recovery method nahi hai.
- Incognito official recovery process ka pehla step hai, lekin uske baad Playground ko Trailhead profile se reconnect karna aur credentials use karna hota hai.
- Password manager mein saved login URL/credentials stale ho sakte hain; current supported launch route aur correct credentials verify karo.
- Trailhead Playground ko rename karna aur My Domain rename karna alag actions hain. Playground display name rename feature ko My Domain setting change samajhkar avoid mat karo.

## 5. Practical Recovery Runbooks

### 5.1 SSO Provider Down

1. Admin break-glass/direct Salesforce login URL aur credentials identify karo.
2. Confirm karo ki admin account SSO-dependent nahi hai.
3. Direct login test karo before any production policy change.
4. If login is blocked by My Domain policy, use the approved My Domain login route and verify that the standard Login Form is available.
5. If no administrator can authenticate, open a Salesforce Support case through the organization's support process.
6. Restore IdP/SSO service, validate normal user login, then review the incident.

### 5.2 Trailhead Playground Locked Out

1. Incognito/private browser window kholo.
2. `trailhead.com` par jao.
3. Profile → Settings open karo.
4. **Salesforce Hands-on Orgs** ke andar **Connect an org** select karo.
5. Playground username/password se sign in karo.
6. Kisi hands-on challenge par jaakar **Launch** click karo.
7. Agar credentials available nahi hain, Salesforce Help ke according new Playground create karna pad sakta hai.

## 6. Current Salesforce Comparison (2026)

| Topic | Original source / presenter lesson | Current Salesforce behavior / clarification |
|---|---|---|
| Prevent login from login.salesforce.com | Checkbox tick karne par admin bhi lock ho sakta hai | Setting org-wide hai. Production mein generic `login.salesforce.com` aur `welcome.salesforce.com` login block hote hain; instance URL login bhi block hota hai. |
| SSO outage recovery | Admins ke liye generic login open rakho | Salesforce strongly recommends System Administrators ko SSO users ke roop mein configure na karna. Admins ke paas direct Salesforce login hona chahiye. |
| Admin-only exception on generic login URL | Source best practice ko “admins ke liye raasta khula” ke roop mein batata hai | The `Prevent login from login.salesforce.com` checkbox itself admin-specific exception provide nahi karta. Direct admin authentication and org-wide URL policy are distinct controls. |
| SSO user experience | Baaki sab users ko SSO se force karo | SSO configuration, user eligibility, login form visibility, and My Domain URL policy must be designed/tested separately. Do not assume one My Domain checkbox enforces every SSO rule. |
| Trailhead Playground My Domain | Rename/change karne se org toot sakta hai | Salesforce explicitly says My Domain is already enabled in every Trailhead Playground and warns not to change its name or settings because this can lock you out. |
| Playground lockout recovery | Incognito/cache clear/password-manager URL update | Official recovery requires known Playground credentials: incognito → Trailhead profile Settings → Salesforce Hands-on Orgs → Connect an org → sign in → launch from a hands-on challenge. |
| If Playground credentials are unknown | Source describes old domain/404 problem | Salesforce says if credentials are unknown, the locked Playground cannot be accessed again; create a new Playground. |
| Practice environment | Developer Edition / Sandbox | Correct and consistent with Salesforce guidance: do My Domain experiments in a separate Developer Edition org or Sandbox, not a Trailhead Playground. |

### 2026 Corrections

1. **Admin exception nuance:** `Prevent login from login.salesforce.com` is an org-level policy, not an admin-only toggle. Do not describe it as selectively allowing admins through the generic URL.
2. **Official SSO admin guidance:** Salesforce strongly recommends excluding System Administrators from SSO so they retain direct Salesforce login if the SSO server is unavailable.
3. **Direct login route must be tested:** Keep a documented and tested admin recovery route. If generic login is blocked, verify whether the admin can use the org's My Domain URL with the standard Login Form enabled.
4. **Playground warning is official:** Salesforce says My Domain is already on in Trailhead Playgrounds and explicitly warns not to change its name or settings.
5. **Incognito alone is not the complete official recovery:** Use the Trailhead Connect an org process with the Playground username/password. Clearing cache/session tokens may help with browser state but is not Salesforce's documented standalone recovery guarantee.
6. **The presenter’s exact 404 sequence is an anecdote:** Official guidance confirms lockout risk; it does not promise that every Playground modification produces the same infinite redirect and 404 behavior.

## 7. Additional / Missing Knowledge

| Additional point | Why it matters |
|---|---|
| Break-glass admin account | Provides a controlled emergency route when SSO/IdP is unavailable. Protect it with MFA, secure credential custody, monitoring and periodic tests. |
| Login Form visibility | A direct Salesforce username/password route may be unavailable on a login page if the Login Form authentication service is deselected. Check My Domain → Authentication Configuration. |
| My Domain URL vs generic login URL | Users may need the org's My Domain URL when generic login is blocked. Keep bookmarks and mobile login-server settings updated. |
| Sandbox policy difference | In a sandbox, `Prevent login from test.salesforce.com` can also affect the Setup → Sandboxes → Log In action. Test sandbox access paths before enabling it. |
| SSO and API integrations | SSO outages can affect interactive users and may also expose integration dependencies. Maintain separate, documented integration recovery plans. |
| Domain changes affect authentication | Salesforce warns that My Domain URL changes can disrupt SSO and MFA methods; verify backup authentication and update IdP endpoints before deployment. |

## 8. Recommended Architect Approach

### SSO resilience
- Keep at least one controlled System Administrator access path independent of the external IdP.
- Do not make all System Administrators dependent on SSO.
- Treat generic login URL restriction as an org-wide security decision, not an admin-specific control.
- Test the admin break-glass route before enforcing login restrictions.
- Document the IdP outage runbook, owners, approvals, and support escalation.

### Safe My Domain practice
- Never modify My Domain settings in a Trailhead Playground.
- Use a separate Developer Edition org or Sandbox for experiments.
- Before changing My Domain in a real org, review URL dependencies, SSO, MFA, API clients, connected apps, bookmarks, and mobile login settings.
- Test the change and rollback/recovery plan before production deployment.

## 9. Interview Q&A

**Q1. What happens if SSO is down and login.salesforce.com is blocked?**  
If administrators depend entirely on the unavailable IdP and have no tested direct Salesforce login route, they can lose access and may need Salesforce Support assistance.

**Q2. What does Salesforce recommend for System Administrators and SSO?**  
Salesforce strongly recommends that System Administrators are not configured as SSO users, so they can log in directly if the SSO server is down.

**Q3. Can the Prevent login from login.salesforce.com setting be enabled for everyone except admins?**  
No. That My Domain login-policy setting is org-wide. It is not an admin-specific exception switch.

**Q4. Why should we not change My Domain in a Trailhead Playground?**  
My Domain is already enabled in Trailhead Playgrounds. Salesforce warns that changing its name or settings can lock you out.

**Q5. How can you recover a locked Trailhead Playground?**  
If you know its username and password, use an incognito window, connect the org from Trailhead profile settings, sign in, and launch it from a hands-on challenge. If credentials are unknown, Salesforce says you may need a new Playground.

**Q6. Where should My Domain experiments be performed?**  
Use a separate Developer Edition org or Sandbox, not a Trailhead Playground.

## 10. Board-Level Answer

“We design SSO for resilience, not just convenience. System Administrators retain a tested direct Salesforce authentication path so an IdP outage does not prevent recovery. The generic login restriction is an org-wide policy and must not be mistaken for an admin-only exception. For learning and testing My Domain changes, we use a dedicated Developer Edition org or Sandbox; Trailhead Playgrounds are left unchanged because Salesforce warns that changing their My Domain settings can cause lockout.”

## 11. Official Salesforce References

1. [Considerations for Setting Up Salesforce My Domain with SSO](https://help.salesforce.com/s/articleView?id=000382364&language=en_US&type=1) — Salesforce recommends that System Administrators are not configured as SSO users.
2. [Set the My Domain Login Policy](https://help.salesforce.com/s/articleView?id=sf.domain_name_setting_login_policy.htm&language=en_US&type=5) — org-wide login restriction behavior.
3. [My Domain Is Already Turned On in Your Trailhead Playground](https://help.salesforce.com/s/articleView?id=005298851&language=en_US&type=1) — do not change Playground My Domain settings.
4. [Locked Out of Your Trailhead Playground](https://help.salesforce.com/s/articleView?id=005298907&language=en_US&type=1) — official recovery steps and credential caveat.
5. [Salesforce Login History Error: Restricted Domain](https://help.salesforce.com/s/articleView?id=000387792&language=en_US&type=1) — generic/incorrect domain login errors.
6. [Preserve Login Access During a My Domain Login URL Change](https://help.salesforce.com/s/articleView?id=xcloud.domain_name_login_change_preserve_access.htm&language=en_US&type=5) — authentication continuity during URL changes.

## 12. No-Skip Checklist

- [ ] Both real-world gotchas introduced.
- [ ] Gotcha 1: SSO + Prevent login from login.salesforce.com.
- [ ] SSO setup and SAML / IdP.
- [ ] My Domain login policy.
- [ ] IdP outage failure scenario.
- [ ] Success path: admin can access org and repair policy / SSO.
- [ ] Failure path: no alternate route, org access lost, Support case.
- [ ] Original team best-practice wording preserved.
- [ ] 2026 clarification: login restriction is org-wide, not admin-specific.
- [ ] Salesforce recommendation: System Administrators should retain direct Salesforce login.
- [ ] Gotcha 2: Trailhead Playground My Domain warning.
- [ ] Presenter’s live demo: available name, Save, logout, redirect loop, 404.
- [ ] Trailhead profile/challenge association explanation from source.
- [ ] Rule: practice in Developer Edition / Sandbox, not Playground.
- [ ] Source recovery suggestions: incognito, cache/session, URL, LastPass.
- [ ] Official Trailhead recovery path and known-credentials requirement.
- [ ] Normal / working path for both gotchas.
- [ ] Success path for both gotchas.
- [ ] Failure / error path for both gotchas.
- [ ] Watch-outs for both gotchas.
- [ ] Current Salesforce 2026 comparison and corrections.
- [ ] Additional / Missing Knowledge.
- [ ] Recommended architect approach.
- [ ] Interview Q&A.
- [ ] Board-Level Answer.
- [ ] Official Salesforce references.
