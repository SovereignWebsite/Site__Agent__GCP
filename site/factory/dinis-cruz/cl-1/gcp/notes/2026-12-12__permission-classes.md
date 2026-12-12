# Google permission classes: which project and audience (cl-1.gcp gen 1, 12 Dec 2026)

**Decided:** Dinis Cruz, 12 Dec ~21:24 UTC, in cl-1.google.conductor's session (relayed verbatim): "yes, approve the permission classes as drafted".

Basis: Dinis Cruz, 12 Dec ~21:20 UTC, in cl-1.google.conductor's session (relayed verbatim): "let's use the projects we have at the moment, since the health care is just one of the many use cases we have, The key here, the way I'm thinking about this, is more to do with permissions to access Gmail access. So, for example, we're going to do something very similar for the CRM, right?"

## Google's classes (scope pages read 12 Dec)
| Class | Scopes we use or plan | What Google requires (External audience) |
|---|---|---|
| Non-sensitive | openid, email, profile; drive.appdata; drive.file (Sheets on files the app made); gmail.labels | No app verification; brand verification only for name and logo (done on sovereign-web-platform, 7 Dec) |
| Sensitive | gmail.send; chat.messages.create; chat.spaces.readonly; Calendar and Contacts scopes (not classified on Google's pages read; the console shows the class when added) | App verification (scope justification, demo); until then an "unverified app" screen and a user cap |
| Restricted | gmail.metadata, gmail.readonly, gmail.modify, gmail.compose, gmail.insert, mail.google.com; chat.messages, chat.messages.readonly; drive, drive.readonly | Restricted-scope verification; a security assessment (CASA, by a Google-empanelled assessor, re-done every 12 months) "If you store or transmit restricted scope data on servers"; browser-only is not named as an exception. Exceptions named: personal use (you or a few known users), testing projects, internal use (Workspace org) |

Scopes and verification are per project: one project's Data access list and review cover every client in it.

## Proposal (with the two projects we have)
1. **sovereign-web-platform** (374618197906; External, in production, branding verified): **non-sensitive only.** Every use case's sign-in and its own-store data: aws-platform, aws-platform-sign, health-check, appdata tests, CRM sign-in. Never add sensitive or restricted scopes here, so it never re-enters review and keeps working for any Google account.
2. **RiskMandate project** (Internal, riskmandate.ai Workspace): **sensitive and restricted, team use.** Gmail (Email cell, Gmail tool, CRM sending), Calendar, Contacts, Chat. Internal means no verification and no assessment, but only riskmandate.ai accounts can sign in.
3. **Later, only when a use case must serve people outside riskmandate.ai with Gmail:** a third, dedicated External project for those scopes, so its review (and, for restricted, the yearly assessment, a cost to quote first) never touches the other two.

## What this means for each use case
- Health check: sovereign-web-platform, client "health-check", origin https://health-check.template.sovereignweb.site (decided).
- CRM: sign-in and its own data in sovereign-web-platform; sending mail (gmail.send, sensitive) through the RiskMandate Internal client, as the Gmail tool plans. Reading mail is restricted: same Internal client.
- Calendar, Contacts, Chat tools: RiskMandate Internal clients until a public need appears.

## For Dinis to confirm
1. Non-sensitive only in sovereign-web-platform; Gmail and the other Workspace scopes in RiskMandate (Internal) for now.
2. The accounts that will use Gmail features are riskmandate.ai Workspace accounts (Internal refuses any other account, including personal Gmail).
3. A third External project only when a Gmail feature must reach outside users.

## Per-client mapping (asked by Dinis, 12 Dec ~21:58 UTC)
- Not in Google Cloud: scopes are declared per project on Data access (support.google.com/cloud/answer/15549135); OAuth clients have no scope setting (answer/15549257). The list is declarative: "Using an unregistered scope ... will result in the user seeing the unverified app warning screen."
- So each client's permissions are what its site's code requests (public, reviewable); the project is the hard boundary.
- Per-client enforcement exists only in the Workspace admin console (App access control, by OAuth client ID: Trusted, Specific Google data, Limited, Blocked), for Workspace (riskmandate.ai) accounts.
