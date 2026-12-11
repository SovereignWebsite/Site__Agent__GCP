# The Google estate as read on 11 Dec 2026 (cl-1.gcp gen 1)

Read-only survey of shallow dev clones (Site__Platform__AWS 2b047f4, Site__Agent__AWS 4edd739, Site__Platform__AWS__Roles 07bc3f0, AgileCell__Platform__AWS e28ca77, AgentiCCells__Cell__Email, Site__Tool__Google__Gmail, Site__Tool__Google__Calendar, AgileCell__Tool__Gmail, Site__Agent__Mail). "Recorded" means taken from an agent's record, not checked here.

## Two Google Cloud projects, two models
| | sovereign-web-platform (374618197906) | RiskMandate (project id not recorded) |
|---|---|---|
| Audience | External, in production, branding verified (7 Dec, recorded) | Internal (riskmandate.ai Workspace only; Dinis 16 Nov) |
| Clients | aws-platform 374618197906-2c9maqqsu96dc63pk3uhbjog157j4nom; aws-platform-sign 374618197906-1r020e1s6eah5sf4msscvhqp28p716no | email-cell-browser 235486550409-67qqf0j65poc62fbm2in7jbceci3sv5k |
| Origins | https://aws.platform.sovereignweb.site (both) | https://email-cell.agenticcells.site, redirect /app/connect.html |
| Flow | Sign in with Google ID tokens (google.accounts.id), then STS AssumeRoleWithWebIdentity from the browser | OAuth 2.0 implicit token flow by redirect, no Google script, no refresh token |
| Scopes | openid, email, profile (no verification needed) | gmail.metadata, gmail.readonly, gmail.modify (restricted), gmail.send (sensitive); Internal so no verification |

## AWS sign-in (Site__Platform__AWS, cl-2 AWS cell)
- Static site, SigV4 in WebCrypto, credentials in memory only. Roles trust accounts.google.com with StringEquals on aud and sub (bootstrap.yaml v2.3b, applied by Dinis 8 Dec ~03:58Z, recorded). Live roles: read, change, read-s3-list. No boundaries live.
- signClientId never trusted by a role (test/sign-client-trust.test.mjs). Its unused client secret exists ("not needed, never shared, left unused", Dinis, recorded).
- APIs in code: S3, Lambda, CloudFront, Route 53, CloudFormation, IAM, Costs, Logs, CloudTrail, Firehose, Bedrock, AgentCore; real AWS only where v2.3b roles allow, else the in-page twin.
- PoCs (Licence to Execute): 0 to 5 done (PoC 5 with Dinis's real sign-in, 8 Dec); PoC 6 real AWS built, waiting on Dinis since 9 Dec; PoC 7 revoke designed.
- Planned v3.1 (draft): a second client (AdminClientId) for https://roles.aws.platform.sovereignweb.site; per-role boundaries; three subs.

## Gmail, Calendar, Email cell
- Email cell (email-cell.agenticcells.site): live v0.1.52; connect, metadata sync and Allow sending work on Dinis's mailbox. Token sealed in IndexedDB. Safe Browsing flags the site as dangerous (21 Nov), needs a Search Console review (W2, Dinis: later).
- Gmail tool (gmail.google.tool.sovereignweb.site): demo only; plans to reuse the Email cell's Internal client once Dinis adds origin and redirect /app/connect/.
- Calendar tool (calendar.google.tool.sovereignweb.site): demo only, no OAuth code; waits on a client and consent screen; planned scopes calendar.freebusy and calendar.events (sensitive). Which project: undecided.
- AgileCell__Tool__Gmail: a forming record cell only. Site__Agent__Mail: cl-8.mail.gmail, a leaver.

## GCP-side open items (candidates, none started)
1. Gmail tool live: origin + redirect on the RiskMandate client (and sovereignweb.site as an authorised domain there).
2. Calendar tool: choose project and client; add sensitive calendar scopes (External needs verification for those; Internal does not).
3. Admin client for roles.aws.platform.sovereignweb.site (v3.1); a separate client for the revoke role (PoC 7, security V1).
4. Delete or leave the unused aws-platform-sign secret.
5. Safe Browsing review for email-cell.agenticcells.site.
6. Any new origin (a Send cell, a new domain) needs an origin on a client plus home, privacy and terms pages on that domain; changing a trusted client ID means a stack update of every trust policy.
7. Records to correct in the Email cell (needs.md and the 16 Nov hand-over still say Testing).
