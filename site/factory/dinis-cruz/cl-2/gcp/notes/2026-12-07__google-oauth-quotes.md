# Google OAuth: quotes from Google's own pages (cl-2.aws.iam's points 3a to 3d)

Fetched 7 Dec 2026 by cl-2.gcp gen 1. Quotes are verbatim; readings are marked as ours.

## (a) ID tokens only to authorised JavaScript origins: partly settled
- https://developers.google.com/identity/gsi/web/guides/get-google-api-clientid: "Add the URI of your website to Authorized JavaScript origins . The URI includes the scheme and fully qualified hostname only."
- https://developers.google.com/identity/protocols/oauth2/javascript-implicit-flow: "Applications that use JavaScript to make authorized Google API requests must specify authorized JavaScript origins . The origins identify the domains from which your application can send requests to the OAuth 2.0 server." Error `origin_mismatch`: "The scheme, domain, and/or port of the JavaScript originating the authorization request may not match an authorized JavaScript origin URI registered for the OAuth client ID."
- https://developers.google.com/identity/gsi/web/guides/fedcm-migration: "However, the ID tokens are issued to the iframe's origin."
- The GIS JS reference lists `unregistered_origin` as a reason One Tap is not shown, without explanation.
- Our reading: no single sentence says "only to authorised origins"; it follows from the quotes together.

## (b) sub the same across clients and projects: partly settled
- https://developers.google.com/identity/openid-connect/openid-connect: "sub always An identifier for the user, unique among all Google Accounts and never reused. A Google Account can have multiple email addresses at different points in time, but the sub value is never changed."
- Same page and https://accounts.google.com/.well-known/openid-configuration: `"subject_types_supported" : [ "public" ]`.
- https://developers.google.com/identity/gsi/web/guides/verify-google-id-token: "Only use Google ID token sub field as identifier for the user as it is unique among all Google Accounts and never reused."
- Our reading: in OpenID Connect, "public" subject type means the same sub for every client (pairwise is the alternative, not offered). Google does not say "across projects" in words.

## (c) Verification, publishing status, test-user cap: largely settled
- https://support.google.com/cloud/answer/13463073: "If your app utilizes only non-sensitive scopes, it is not mandatory for your app to complete the app verification process. However, if you want your app to display an app name and logo on the OAuth consent screen, you will need to complete a lighter-weight verification process known as "brand-verification"."
- https://support.google.com/cloud/answer/15549945: "Projects configured with a publishing status of Testing are limited to up to 100 test users listed in the OAuth consent screen." And: "The only exception to this behavior is if your app requests a subset of the following: name, email address, and user profile (through the userinfo.email, userinfo.profile, openid scopes or their OpenID Connect equivalents ). For such requests, your users do not need to be in the trusted user list, they will not see a warning message, and their authorizations will not expire after 7 days. If your app uses Sign in with Google to authenticate users then this exception also applies." And: "A project's publishing status is considered In production after selecting the Publish app button."
- https://support.google.com/cloud/answer/15549049: "Without verification, only your application domain will be visible to users."
- https://developers.google.com/identity/protocols/oauth2/production-readiness/brand-verification: verification required if all apply, including an External published app and "You want your app to display a logo or display name on the OAuth consent screen ."
- https://support.google.com/cloud/answer/13464321 (requirements): "The homepage must be hosted on a verified domain you own"; "You must add the link of your privacy policy to your homepage and this link should match the link you added on your OAuth consent screen configuration"; "The Privacy Policy should be hosted within the domain that hosts your homepage"; "You must verify that you own all domains listed in your Authorized domains section of the OAuth consent screen editor. An account listed as a project owner or editor on your GCP account must verify ownership of the authorized domain using Google Search Console ."

## (d) ID token as evidence of a signature: not settled, no explicit wording
- https://developers.google.com/terms/api-services-user-data-policy: "Google API Services, including Google Sign-In, are part of an authentication and authorization framework…"; "Your use of Google user data must be limited to the practices explicitly disclosed in your published privacy policy". Limited Use applies to sensitive and restricted scopes only.
- https://developers.google.com/terms: "You will not misrepresent or mask either your identity or your API Client's identity…". Nothing on ID tokens.
- Our reading: no prohibition found; disclose the signing use in the privacy policy.

## What this means for Dinis (our reading)
- Sign-in with only openid, email and profile works for any Google account without verification, even in Testing; verification (brand verification) is only needed to show the app name and logo on the consent screen.
- Brand verification needs: a domain he owns, verified in Search Console; a home page on it; a privacy policy on the same domain, linked from the home page and entered on the consent screen. The privacy policy should name the signing use (point d).
