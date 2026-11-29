# Section 2.7 — My Domain Branding: Make the Login Page Your Own

## 1. Topic Overview

After My Domain is deployed, Step 4 allows an administrator to customize the Salesforce login page. The goal is to align the login experience with the company brand and choose which authentication options users can see.

## 2. Original Source — Preserved

### My Domain Branding — Make the Login Page Your Own
Logo, colour, right-side image, auth services

After the domain is deployed, you can customize the login page in Step 4:

| Setting | Detail |
|---|---|
| Logo / Icon | The icon displayed at the top of the login page |
| Background Colour | The background of the entire login page |
| Right-side Image (URL) | The large image on the right side of the login page. Here, URL means the URL of a hosted image—not a website. Entering a website link will not work. |
| Salesforce mobile app setting | Whether the user is sent to a browser during authentication |
| Authentication Service checkboxes | As you configure SSO / authentication providers, they appear here as checkboxes |

### Smart use of branding
You can place company announcements / messages in the right-side image area. Users see the login page every day, so it becomes a free internal-communications channel.

### Role of the Authentication Service checkbox

SSO / Auth Provider setup  
SAML, Google, etc.  
Checkbox appears in My Domain  
Automatically  
Select the checkbox  
Enable it  
A button appears on the login page  
“Log in with …”

### Flow labels from the source
- Normal step
- Success path
- Failure / error path
- Watch-out
- What comes next

When setting up Single Sign-On, you will return here to decide which sign-on options should appear on the login screen.

## 3. Simple Explanation

My Domain branding means giving the Salesforce login page the company’s visual identity:
- The company logo can appear above the login form.
- The background colour can match the company colour palette.
- The right-side frame can display hosted content, an image, or an announcement page.
- Configured identity providers can be exposed as buttons on the login page.

**Important distinction:** Branding changes the appearance of the login page. Configuring an SSO provider and choosing to display that provider on the login page are separate steps. The checkbox does not create the SSO integration.

## 4. Setup Flow

### 4.1 Normal / Working Path

1. Provision and deploy My Domain first.
2. Go to Setup → Quick Find → **My Domain**.
3. Under **Authentication Configuration**, select **Edit**.
4. Upload the logo.
5. Choose the background colour.
6. Enter a secure HTTPS URL for hosted content in Right Frame URL.
7. Configure the SAML SSO identity provider or external authentication provider first.
8. In Authentication Configuration, select the checkbox for the authentication service you want to expose.
9. Save.
10. Open the My Domain login page in a fresh/private browser session and verify the result.

### 4.2 Success Path

- The company logo and selected background colour render on the login page.
- The hosted right-side content appears in an iframe.
- A button for the selected SSO/authentication service, such as **Log in with …**, appears on the login page.
- The user selects the button, authenticates with the identity provider, and returns to Salesforce after successful authentication.

### 4.3 Failure / Error Path

| Symptom | Possible reason / action |
|---|---|
| Right-side image/content does not appear | The URL may not point to hosted content, may be inaccessible, may use HTTP instead of HTTPS, or the target site may prohibit iframe embedding. Verify the HTTPS URL and browser network/console response. |
| SSO button does not appear | The provider may not be configured/eligible, the checkbox may not be selected, or the changes may not have been saved. |
| Button appears but login fails | The branding checkbox does not complete SSO configuration. Separately verify SAML metadata, certificate, issuer, ACS/endpoint, user assignment, and IdP configuration. |
| Logo upload is rejected | The file format, size, or dimensions may exceed Salesforce limits. |
| Mobile login behavior is unexpected | The mobile-app authentication setting is separate from branding. Test the supported mobile authentication flow and org/app configuration. |

### 4.4 Watch-outs

- Treat Right Frame URL as the HTTPS URL of actual hosted content. A company homepage link works only if that page can be embedded in an iframe.
- The right frame renders through an iframe on the Salesforce login page. The host website’s `X-Frame-Options` or Content-Security-Policy `frame-ancestors` rules can block embedding.
- The Authentication Service checkbox does not configure the provider; it selects an already configured provider for display on the login page.
- Test every SSO provider end to end before exposing it in production.
- The right frame can be useful for announcements, but do not put critical security instructions only in an image; provide accessible text or an official communication channel too.

## 5. Practical Example

Company “Acme” wants its Salesforce login page to show:
- The Acme logo.
- A background using its brand colour.
- A quarterly town-hall announcement on the right.
- A “Log in with Corporate SSO” button for employees.

Implementation:
1. Upload the Acme logo.
2. Set the brand hex colour.
3. Host a responsive announcement page over HTTPS and enter its URL as Right Frame URL.
4. Configure the corporate SAML Identity Provider.
5. Select the Corporate SSO provider in Authentication Configuration.
6. Save, then test both the username/password (if retained) and Corporate SSO paths.

## 6. Current Salesforce Comparison (2026)

| Topic | Source notes | Current Salesforce behavior / clarification |
|---|---|---|
| Where to configure branding | Step 4 after deployment | Current Help path: Setup → My Domain → Authentication Configuration → Edit. Settings apply to the deployed/provisioned My Domain. |
| Logo | Icon at the top of the login page | Salesforce supports uploaded `.jpg`, `.gif`, or `.png` files; current Help specifies up to 100 KB and a maximum of 250 × 125 px. |
| Background | Background colour for the whole page | A hex colour / colour picker is supported. Current Salesforce branding guidance also documents login-button colour customization. |
| Right-side image URL | Hosted image URL, not a website link | More precisely, **Right Frame URL** displays URL content in an iframe; it can be an image or an HTML page containing announcements. Use HTTPS. The host must permit framing. |
| Authentication Service checkbox | Checkbox appears after SSO/Auth Provider setup | Salesforce lists configured SAML SSO identity providers and external authentication providers (Janrain excluded). The administrator selects which ones appear on the login page. |
| Button label | “Log in with …” | Salesforce documents this button pattern for additional authentication services. |
| Mobile app setting | Whether authentication sends the user to a browser | This is a mobile authentication behavior setting, not a logo/background branding control. Its exact effect depends on the mobile authentication configuration and supported app flow; test on iOS/Android rather than assuming it changes every login. |
| Branding scope | Login page | Salesforce says branding can also apply to identity-verification pages, password-reset pages, and login flows. |

### 2026 Corrections

1. **Right Frame URL is not limited to a raw image file.** Salesforce describes it as a URL whose content is embedded in an iframe; an HTML page containing announcements or responsive content is also valid.
2. **HTTPS is required** for the right-frame URL. A page can still fail to render if its security headers prohibit iframe embedding.
3. **The provider checkbox controls display/availability, not provider setup.** Configure SAML SSO or an external authentication provider first, then select it under Authentication Configuration.
4. Salesforce’s current Help documents logo constraints: `.jpg`, `.gif`, `.png`, maximum 100 KB, maximum 250 × 125 pixels.
5. Do not confuse the Salesforce mobile-app authentication option with desktop login-page branding controls.

## 7. Additional / Missing Knowledge

| Additional point | Why it matters |
|---|---|
| Iframe security headers | `X-Frame-Options` and CSP `frame-ancestors` can prevent a valid HTTPS page from appearing in the right frame. |
| Responsive content | The right frame occupies roughly half the login page; design announcement content to adapt to the available area. |
| SSO trust configuration | SAML requires correct IdP/SP configuration, certificates, endpoints, and user mapping; a visible button alone does not prove SSO works. |
| Provider-selection governance | Show only supported, approved login methods to reduce user confusion and accidental use of an unintended identity provider. |
| Sandbox refresh | Salesforce Help notes that My Domain logo/background authentication configuration can carry over when refreshing a sandbox; verify/reset branding if the sandbox should look different. |

## 8. Recommended Architect Approach

- Use a company-owned HTTPS host for right-frame content.
- Prefer a lightweight, responsive announcement page over a large static image when announcements change frequently.
- Keep login-page content minimal and avoid sensitive/internal data in publicly reachable frame content.
- Configure and test SSO independently before exposing the provider button.
- Validate the login experience on desktop browsers and Salesforce mobile apps.
- Maintain a fallback login path and documented support steps for IdP outages, subject to the organization’s security policy.

## 9. Interview Q&A

**Q1. What is My Domain login-page branding?**  
It is the customization of the Salesforce login experience using the company logo, background colour, right-frame content, and selected authentication services.

**Q2. Is Right Frame URL only for an image?**  
No. It embeds URL content in an iframe. It can be an image resource or an HTML page that displays announcements or other content.

**Q3. Why should the Right Frame URL use HTTPS?**  
Salesforce requires a secure HTTPS URL. The target page must also allow iframe embedding; otherwise browser security headers can block it.

**Q4. Does selecting an Authentication Service checkbox configure SAML SSO?**  
No. SAML SSO or an external authentication provider must be configured first. The checkbox selects which configured provider is shown on the My Domain login page.

**Q5. What does a “Log in with …” button do?**  
It sends the user to the selected identity provider to authenticate, then returns the user to Salesforce after successful authentication.

**Q6. What is the architect’s key watch-out?**  
Separate visual branding, provider configuration, and provider visibility. They are related, but they are not the same configuration step.

## 10. Board-Level Answer

“My Domain branding gives the organization a recognizable and controlled Salesforce login experience. We configure the company logo, background, and secure right-frame content, then separately configure trusted identity providers and choose which ones appear on the login page. We validate iframe security, end-to-end SSO behavior, mobile authentication, and fallback access before production rollout.”

## 11. Official Salesforce References

1. [Customize Your My Domain Login Page with Your Brand](https://help.salesforce.com/s/articleView?id=000003861&language=en_US&type=1)
2. [Add Identity Providers to the My Domain Login Page](https://help.salesforce.com/s/articleView?id=sf.domain_name_login_id_prov.htm&language=en_US&type=5)
3. [Configure My Domain Settings](https://help.salesforce.com/s/articleView?id=domain_name_settings.htm&language=en_US&type=5)
4. [Salesforce Trailhead — Customize Your Login Process with My Domain](https://trailhead.salesforce.com/content/learn/modules/identity_login/identity_login_my_domain)

## 12. No-Skip Checklist

- [ ] Branding customization in Step 4 after domain deployment.
- [ ] Logo / Icon.
- [ ] Background Colour.
- [ ] Meaning of Right-side Image / Right Frame URL as hosted content.
- [ ] Distinction between a website URL and embeddable hosted content.
- [ ] Salesforce mobile-app authentication setting.
- [ ] Authentication Service checkboxes.
- [ ] SSO / Auth Provider setup: SAML, Google, etc.
- [ ] Provider checkbox → enable → login-page button flow.
- [ ] Internal-announcement use case for branding.
- [ ] Normal / working path.
- [ ] Success path.
- [ ] Failure / error path.
- [ ] Watch-outs.
- [ ] What comes next: select the sign-on options shown on the login screen during SSO setup.
- [ ] Current Salesforce 2026 comparison and corrections.
- [ ] Additional / Missing Knowledge.
- [ ] Recommended architect approach and interview Q&A.
