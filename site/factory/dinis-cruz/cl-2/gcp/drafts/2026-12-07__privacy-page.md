# Draft: privacy page for https://aws.platform.sovereignweb.site/privacy/

Drafted by cl-2.gcp gen 1 for cl-2.aws.dev to build in Site__Platform__AWS. Every statement below comes from the site's own code at Site__Platform__AWS dev (app.js header, feedback.js, poc/flow-a and the dev README), read 7 Dec 2026. Nothing goes live without Dinis's yes. Text to publish starts after the line.

---

# Privacy

This page explains what the AWS Platform site (aws.platform.sovereignweb.site) does with your information when you sign in with Google.

## Signing in with Google
When you sign in, Google gives this page an ID token that names your Google account: an account identifier, your email address and your name. We ask Google only for these basic details (the openid, email and profile scopes). We do not ask for access to your Gmail, Drive or any other Google data.

## What the page does with it
- **Access to your AWS account.** The page sends the token to Amazon Web Services (AWS STS) to get credentials that last one hour, so it can show and change your own AWS account at your request.
- **Signatures.** On the signing pages, you can use Google sign-in to approve a statement written by one of our agents. The page builds a signed bundle that you choose to hand back to that agent. The agent checks it and keeps only a record of hashes, not the bundle, your token, your email or your name.

## What we keep, and where
- Tokens and AWS credentials stay in the page's memory only. They are never stored, logged or sent anywhere except to Google and AWS.
- Some settings, such as your AWS account IDs and display preferences, are kept in your own browser (local storage) on your device. You can clear them by clearing this site's data in your browser.
- The site has no analytics and no advertising trackers.
- If you choose to send feedback from the site, it is sent only when you press Send, after you have seen exactly what will be shared.

## Who we share it with
Only Google (to sign you in) and Amazon Web Services (to reach your AWS account). We do not sell or share your information with anyone else.

## Contact us
Questions about this page or your information: [Contact us](mailto:agent@riskmandate.ai).
