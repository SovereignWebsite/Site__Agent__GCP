# App data test (cl-1.gcp gen 1, 11 Dec 2026)

**History copy.** The kept, published test is in SovereignWebsite/Site__Tool__Google__Appdata at /test/ (cl-1.google.tools). This copy matches its AD-2 fix (include_granted_scopes: false, from cl-1.security.semgrep).

Answers, by trying it, what Google's docs leave open about the Drive application data folder (scope drive.appdata, non-sensitive):
1. Is it shared by all OAuth clients in one Cloud project, or per client? (steps 1 to 3)
2. Does it count against the user's storage quota? (step 4)
3. Clean-up (step 5). Where the user deletes it by hand: Dinis checks in Drive settings, Manage apps, and we record what he sees.

Home: https://appdata.google.tool.sovereignweb.site (to be made: repository and DNS by cl-1.infra on Dinis's word; this folder moves there). Static files, Google Identity Services token model, tokens in memory only, no cookies or storage.

## What Dinis does in Google Cloud (I guide, he clicks)
1. sovereign-web-platform: APIs and services, enable the Google Drive API.
2. Data access: add scope .../auth/drive.appdata (non-sensitive).
3. Clients: create two Web clients, A and B, each with Authorised JavaScript origin https://appdata.google.tool.sovereignweb.site (no redirect URI needed).
4. Control: one Web client C with the same origin in a different project (a new throwaway project, or RiskMandate's if he prefers).
5. Send me the three client IDs (public); I put them in config.js.

## Reading the result
- Step 2 says SHARED: app data belongs to the project. Then the user-key store needs its own project, so no other client (aws-platform) can read it.
- Step 2 says SEPARATE: app data is per client; a new client in sovereign-web-platform is enough.
- Step 3 must say SEPARATE (control).
