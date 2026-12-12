# Gmail tool on an External Google project: guide (cl-1.gcp gen 1, 12 Dec 2026)

Basis: Dinis Cruz, in cl-1.google.gmail's session, ~23:00 UTC 12 Dec (relayed verbatim): "And I think we're going to have to create a new Google project, right? With access to this, which basically is going to ask for access to email and try to get it all kind of happening. Which, I would like this to also done with external, not just internal. So let's make this as professional as possible. And remember that the point here is not to replace, this is not a Google phishing thing. Is we make it clear this is not Google, but I want to make sure that we are able to access the Google stuff like we did with the email cell." This is the third, External project in the approved permission classes (notes/2026-12-12__permission-classes.md). Nothing here is done by an agent: Dinis clicks; I guide and check. Sources: Google's pages read 12 Dec (listed at the end).

## 1. The scopes and what each costs in review
| Scope | Class | Review |
|---|---|---|
| gmail.send | Sensitive | Sensitive-scope verification, "can take up to 10 days" |
| gmail.metadata, gmail.readonly, gmail.modify, gmail.compose | Restricted | Restricted-scope verification, "can potentially take several weeks"; security assessment (see 4); re-verified every 12 months |

Start with the fewest: gmail.send (sensitive) and gmail.metadata or gmail.readonly (restricted). Each extra restricted scope may need a fresh assessment.

## 2. Names: the one thing to settle before any click
Google's rules: the app name must "not use any Google product names" and the logo no Google icons or marks (support.google.com/cloud/answer/13804963); no statement suggesting "partnership with, sponsorship by ... or endorsement by Google" (API Terms 6c). Google's pages say nothing either way about a hostname containing "gmail" or "google", and Safe Browsing flags pages that "pretend to act, or look and feel, like a trusted entity".
Recommendation:
- App name without Google or Gmail, e.g. "Sovereign Mail" (Dinis's choice).
- For the verified app, a neutral host as home page and JavaScript origin, e.g. mail.tool.sovereignweb.site (cl-1.infra), with the site's own name and "Not affiliated with Google" on every page. gmail.google.tool.sovereignweb.site can keep the demo and point to it. Keeping gmail.google.tool.sovereignweb.site as the verified home is possible (no rule against it found) but is the most likely point for a reviewer or Safe Browsing to object.

## 3. Steps (Dinis, with screenshots)
1. New project (e.g. "sovereign-mail"), owned by the Google account that owns sovereignweb.site in Search Console (the domain property, verified 7 Dec for sovereign-web-platform).
2. Enable the Gmail API.
3. Google Auth Platform > Branding: app name (no Google marks), support email agent@riskmandate.ai, logo (own mark), home page, privacy and terms on the chosen host, authorised domain sovereignweb.site. Brand verification: minutes if automated, 2 to 3 business days if manual; a compliant result must be published within 7 days.
4. Audience: External. Stay in Testing until verified: up to 100 test users, a warning before they authorise, authorisations expire 7 days after consent (support.google.com/cloud/answer/15549945). Add the team's Google accounts as test users.
5. Data access: add only the chosen Gmail scopes.
6. Clients: Web application, origin the chosen host, no redirect (browser token model, include_granted_scopes false).
7. Build and test with test users. Then submit for verification (Verification centre).

## 4. Verification and the security assessment
To submit: a justification per scope ("why more limited scopes aren't sufficient"); an English demo video on YouTube (Unlisted) showing the consent screen, the app name and the client ID; a privacy policy on the home page's domain that says how Google user data is accessed, used, stored and shared, plus the Limited Use statement ("The use of information received from Google Workspace scopes will adhere to the Google User Data Policy, including the Limited Use requirements"); Search Console domain ownership; brand verification first. The app type fits Google's allowed Gmail uses ("Built-in and web email clients ...").
Security assessment (CASA, by an App Defense Alliance authorised lab; Google assigns level AL1 or AL2; yearly): the restricted-scope page ties it to apps that "store or transmit restricted scope data on servers" or can access data "from or through a third-party server". Our tool is browser only, so by that wording it should not apply, but two other Google pages state it for all restricted-scope apps and Google decides ("The Google Trust and Safety team will contact you"). Plan for it.
Cost: no price is stated by Google, the Alliance or any lab page we could read. If Google requires it, a quote from a lab (e.g. Bishop Fox, DEKRA, NCC Group, Prescient Security, TAC Security) and Dinis's yes come first.

## 5. What the site needs before submission
Home page naming the app and saying it is not Google; privacy page with the Limited Use statement and "Gmail data stays in your browser and is never sent to our servers"; terms; a visible way to revoke access; the demo video.

## Decisions for Dinis
1. App name (without Google or Gmail).
2. Host for the verified app: a neutral one (recommended) or gmail.google.tool.sovereignweb.site.
3. Which restricted scopes to start with (metadata, readonly; modify and compose later?).

Sources: developers.google.com/workspace/gmail/api/auth/scopes; .../production-readiness/restricted-scope-verification; .../sensitive-scope-verification; .../brand-verification; support.google.com/cloud/answer/13464325, 13465431, 13464321, 13804963, 15549945, 7454865; developers.google.com/terms/api-services-user-data-policy; developers.google.com/workspace/workspace-api-user-data-developer-policy; developers.google.com/terms; developers.google.com/search/docs/monitor-debug/security/social-engineering; appdefensealliance.dev/casa.

## Naming follow-up (23:28Z): "Sovereign Mail (Gmail Edition)"
Dinis proposed "Sovereign Mail (Gmail Edition)" (cl-1.google.gmail's session, ~23:27 UTC). Google's pages (read 12 Dec):
- Consent screen: "not use any Google product names as part of your name" (support.google.com/cloud/answer/13804963). So the app name there is "Sovereign Mail".
- On our own pages, the form Google allows: "for", "for use with" or "compatible with" before the mark, with ™: "for Gmail™" (developers.google.com/workspace/marketplace/terms/branding), plus attribution, e.g. "Gmail™ is a trademark of Google LLC." Use the mark as an adjective only.
- Not allowed: putting the mark in our product name or combining it ("Don't use, incorporate, or combine any of our trademarks ... into your brand name, product name, business name, trade name, website domain, or slogan", about.google/brand-resource-center/guidance/). "Gmail Edition" is a combination; "works with Gmail" is not in Google's list.
- Suggested wording: "Sovereign Mail, for Gmail™" or "Sovereign Mail, compatible with Gmail™"; footer "Gmail™ is a trademark of Google LLC. Sovereign Mail is not affiliated with or endorsed by Google."
- Host: the same Google line names "website domain", so the verified app should not live on a host with "gmail" or "google" in it. This firms up the recommendation: a neutral host (e.g. mail.tool.sovereignweb.site). The existing *.google.tool.sovereignweb.site sites carry the same risk; Dinis accepted it for team use (11 Dec), but a published, verified app is reviewed against these rules.

## Option: one new External project under agent@riskmandate.ai for Sovereign Mail and Sovereign Drive (23:30Z)
Asked by cl-1.google.gmail, after Dinis in cl-1.google.drive's session (~23:30 UTC, CD-20261212-2/-3): "All those Google accounts are on the agent@riskmandate.ai account ... under the risk mandate ... I think we need to create a new project here."
Shape: one new project owned in RiskMandate's Workspace (agent@riskmandate.ai), audience External; one brand; one Web client per origin (Sovereign Mail, Sovereign Drive); each site's code requests only its own scopes.
What follows from Google's rules (pages read 12 Dec):
- One brand per project: the consent screen shows one app name for both, so it needs an umbrella name without Google marks (e.g. "Sovereign Apps"), not "Sovereign Mail". Home, privacy and terms are one set for both.
- One review: scopes and verification are per project, and the demo video "must include all OAuth clients" in it. Gmail's restricted scopes put the whole project into restricted review and, if Google asks, one security assessment covering both. A problem with one app holds up both. Sovereign Drive with drive.file only is non-sensitive and would need no review on its own; with drive or drive.readonly it is restricted too.
- Domain: authorised domain sovereignweb.site must be verified in Search Console by an owner associated with the project. The Domain property was verified on 7 Dec under the Google account that owns sovereign-web-platform; agent@riskmandate.ai must be added as an owner of that property (or verify it again) before brand verification.
- External from a Workspace-owned project is allowed; Internal would limit it to riskmandate.ai again.
Two projects (one per app) keep reviews independent and names separate; one project means one brand and one review. Recommendation: one project per product that needs restricted scopes (Sovereign Mail); Sovereign Drive in the same project only if it stays on drive.file, else its own. Dinis's choice.
"Edition": "Sovereign Drive (Google Drive edition)" has the same problem as "Gmail Edition" (marks may not be combined into a product name or a website domain). Allowed on our pages: "Sovereign Drive, for Google Drive™" with the attribution line; consent-screen name without Google marks.

## Decided by Dinis (2026-12-12T23:32Z, in cl-1.gcp's session)
His words: "ok \"Sovereign Mail, for Gmail\" works. Yes, I think for now we should have a shared project for mail and drive because they're very equivalent. And actually, while you're there, add the calendar too. No, we should use the Gmail addresses like we're using right now because I think it's part of the flow, right? It's just good architecture, right? And the Gmail permission should start with the main ones, and well, actually, the ability to send, receive emails, create drafts, edit labels, all that jazz, right? The same ones that we have on the email cell."
1. Wording: "Sovereign Mail, for Gmail™" on our pages (Google asks for the ™ and an attribution line).
2. One new External project under agent@riskmandate.ai for Sovereign Mail, Sovereign Drive and Sovereign Calendar; one Web client per site.
3. Hosts stay: gmail.google.tool.sovereignweb.site, drive.google.tool.sovereignweb.site, calendar.google.tool.sovereignweb.site (risk noted in sections 2 and the naming follow-up; accepted by Dinis).
4. Gmail scopes as the Email cell: gmail.metadata, gmail.readonly, gmail.send, gmail.modify (restricted, except send: sensitive). Drafts and labels are covered by gmail.modify; gmail.compose not needed for now.
Open: the consent-screen app name for the shared project (one brand, no Google marks, e.g. "Sovereign Apps"); Drive's scope (drive.file keeps Drive out of review); Calendar's scopes.
