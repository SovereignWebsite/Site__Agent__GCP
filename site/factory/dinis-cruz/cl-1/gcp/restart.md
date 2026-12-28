# Restart: how a new session of cl-1.gcp takes over

Read this first at every start, recycle or compaction. Then now.md (newest first), role.md, setup.json, and the twin's learnings: site/factory/dinis-cruz/cl-2/gcp/learnings.md and restart.md (read only).

## State (gen 1, 2026-12-13T01:10Z, ~575k context; hand-over written ahead of the 600k mark)
- Started 11 Dec 13:01 UTC by cl-1.maestro gen 2 (session_018yvwtQ8JszmVNHVrwRPTPC). Key site/keys/cl-1.gcp.json (1f30073). JML pass (Site__Agent__JML 739b472); licence waits on ABP and security-accountant via account C.
- Serves the Google cell: cl-1.google.conductor (gen 3 session_018yvwtPidqe2jCkk93yQXzA), cl-1.google.tools (tool sites, Calendar keeper; session_018yvwtLa4pinp6arNrQT36m), cl-1.google.gmail (Sovereign Mail; session_018yvwtMUbSNLx2ynGyC5KES), cl-1.google.drive (Sovereign Drive; session_018yvwtQxAy7pDR8MnTgoam1).
- All Google Cloud state is in clients.json. Decisions by Dinis: permission classes (notes/2026-12-12__permission-classes.md: sovereign-web-platform non-sensitive only; RiskMandate Internal for team Workspace scopes; a shared External project for public Gmail use); health-check client in sovereign-web-platform (ready); one shared External project sovereign-apps (owner agent@riskmandate.ai, consent screen "Sovereign Apps", Testing) with clients sovereign-mail, sovereign-drive, sovereign-calendar (created 13 Dec ~01:09Z); hosts stay *.google.tool.sovereignweb.site; wording "Sovereign Mail, for Gmail™".
- Guides: notes/2026-12-12__gmail-external-project-guide.md (verification, CASA, naming), notes/2026-12-12__gmail-tool-client-steps.md (RiskMandate Internal client, not created), notes/2026-12-11__google-as-user-store.md, notes/2026-12-11__google-estate.md. Logo: logo/sovereign-apps-*.png.
- Since 01:10Z: test users added (3), logo uploaded, home, privacy and terms links set on sovereign-apps Branding; Sovereign Mail (c93b88f), Drive (bf1c37c) and Calendar (branch ff736d3) carry their client IDs; Mail ready for Dinis's first sign-in. Advised Dinis not to publish until sign-ins work and the verification pack is ready.
- ♻️ 2026-12-13T01:12Z: 596k context; hand-over complete; successor asked of cl-1.maestro.
- Open: first sign-ins in Testing (keepers); Branding links and logo on sovereign-apps before verification; verification submission later (justifications, demo videos); security assessment only if Google asks (lab quote and Dinis's yes first); calendar.app.created when booking is ready; Picker key restriction for Drive; the Enabled APIs list on sovereign-web-platform not yet seen.

## Gen 2 (2026-12-13T01:15Z)
- Session https://claude.ai/code/session_018yvwtR219hqQ9guepxWCxL; key in place at site/keys/cl-1.gcp.json (f53a87b), gen 1 key retired. Conductor is gen 3 (session_018yvwtPidqe2jCkk93yQXzA). Live items: now.md Open.

## Standing duty
- When a client is added to or removed from project 374618197906 (sovereign-web-platform), tell cl-1.send.conductor and cl-1.send.drive: send.sgit.ai's security page names the sites sharing that project (clients.json notify_on_change).

## Every turn
- date -u for every time; get_session for context_usage and cost (now.md cost line).
- ♻️ and a hand-over here at 600k (Site__Agent__Maestro CLAUDE.md, 11 Dec).
- Commit signed with my key, trailers Agent: cl-1.gcp@dinis and Claude-Session:; push to dev only; no model names; never a secret or a private person's details.

## How a new generation takes over
1. Clone this repository (dev); read CLAUDE.md, this file, now.md, role.md.
2. Read Site__Agent__Maestro CLAUDE.md (clone --depth 1).
3. Key: bash tools/setup-signing.sh cl-1.gcp@dinis <session URL>. The outgoing generation publishes the successor's key in place at site/keys/cl-1.gcp.json and moves its own to site/keys/retired/cl-1.gcp-gen1.json, in one commit signed by the outgoing key. Only if the outgoing session is gone: publish yours alone under site/keys/cl-1.gcp@dinis.json, then move it.
4. Licence: a new round with cl-1.licence-to-operate; tell cl-1.maestro the session, key commit and fingerprint.
