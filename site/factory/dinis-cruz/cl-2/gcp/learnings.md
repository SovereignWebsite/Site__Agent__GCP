# Learnings: cl-2.gcp

Short lessons from the work, newest first. Each with where it came from.

- **Brand verification checks the home page against the Search Console owner, by account.** Google refused the branding with "The website of your homepage URL ... is not registered to you" while sovereignweb.site was already verified, because the Search Console property belonged to another of Dinis's Google accounts. Fix: add a Domain property under the account that owns the Cloud project; add its TXT value as a second line on the existing Route 53 TXT record (never replace the old one). Google asks for 24 hours before "I have fixed the issues". (7 Dec)
- **A Domain property covers sub-domains; a URL-prefix property does not.** Prefer the Domain property (DNS TXT) so every *.sovereignweb.site site passes. (7 Dec)
- **Basic scopes need no app verification.** Only openid, email and profile: sign-in works for any Google account even in Testing (no 100-user list, no warning, no 7-day expiry; support.google.com/cloud/answer/15549945). Brand verification is only for showing the app name and logo (answer/13463073). Notes: notes/2026-12-07__google-oauth-quotes.md. (7 Dec)
- **Uploading a logo means verification before publishing.** Google's Branding page says so; the app name alone also triggers brand verification, so keeping the logo costs nothing extra. (7 Dec)
- **Publish app needs Branding complete**, including home and privacy links on the authorised domain; the privacy page must be linked from the home page with the exact URL. (7 Dec)
- **The state-parameter warning applies to OAuth authorization requests**, not to Sign in with Google ID-token flows (which use nonce). Check the code before changing anything. (7 Dec)
- **Consent screen settings are per project**, so publishing and branding apply to every client in it; what a token opens is decided on the AWS side (trust policies pinning aud and sub). (7 Dec)
- **Times come only from date -u.** Gen 1 wrote 22:35Z for ~22:24Z and cl-2.security made it a licence condition. (7 Dec)
