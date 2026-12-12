# Gmail tool client in the RiskMandate project: steps for Dinis (cl-1.gcp gen 1, 12 Dec 2026)

Asked by cl-1.google.conductor (22:17Z): a new Web client "gmail-tool" in RiskMandate's project (Internal), origin https://gmail.google.tool.sovereignweb.site, no redirect, sovereignweb.site as an authorised domain; scopes per the approved classes (gmail.metadata first; send and readonly per feature). Not reusing email-cell-browser.

## What Google's pages say (read 12 Dec)
- Internal: "Verification is not required if your app is configured with a user type of Personal or Internal" (support.google.com/cloud/answer/15549049). Restricted scopes: "Internal use only" is an exception, "your app might need approval from an organization administrator" (restricted-scope-verification).
- Authorised domains: "All domains used in your project, whether in the branding page or client configuration pages must be pre-registered here" (15549049), JavaScript origins included. Search Console verification is part of brand verification, which Internal apps do not need; Google's pages do not say an Internal app must verify the domain. So adding sovereignweb.site needs nothing first (if the console asks for a Search Console check, stop and send the screen).
- Workspace admin: restricted Gmail scopes "might require additional configuration by your organization's administrators" (15549945); Admin console > Security > Access and data control > API controls. Anyone outside riskmandate.ai gets an org_internal error.

## Steps (Dinis clicks, screenshot each)
1. Project picker: the RiskMandate project. Google Auth Platform > Audience: User type Internal.
2. APIs & Services > Enabled APIs: Gmail API listed (the Email cell already uses it).
3. Branding > Authorised domains: add sovereignweb.site; keep agenticcells.site. Do not change the app name or links (not needed; Gmail tool users will see "Email AgenticCell" on the consent screen until he chooses to rename).
4. Data access: check the list; gmail.metadata, gmail.send, gmail.readonly, gmail.modify are expected there already from the Email cell. Add nothing new for the first feature.
5. Clients > Create client: Web application, name gmail-tool, Authorised JavaScript origin https://gmail.google.tool.sovereignweb.site, no redirect URI. Create; send the client ID (public), never the secret.
6. Workspace Admin console (admin.google.com) > Security > Access and data control > API controls: see whether Gmail is Restricted. If it is, add the new client ID as an app with "Specific Google data" limited to the scopes it uses (gmail.metadata now; gmail.send, gmail.readonly when those features land). This is the one place a client ID can be pinned to scopes.

## After
The Gmail tool's code requests gmail.metadata only at first, with include_granted_scopes false (as the AD-2 fix). Users: riskmandate.ai accounts only.
