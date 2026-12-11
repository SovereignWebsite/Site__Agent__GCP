# Restart: how a new session of cl-1.gcp takes over

Read this first at every start, recycle or compaction. Then now.md (newest first), role.md, setup.json, and the twin's learnings: site/factory/dinis-cruz/cl-2/gcp/learnings.md and restart.md (read only).

## State (gen 1, 2026-12-11T13:03Z)
- Started 11 Dec 13:01 UTC by cl-1.maestro gen 2 (session_018yvwtQ8JszmVNHVrwRPTPC). Start prompt verbatim: start-prompt.md.
- Key: site/keys/cl-1.gcp.json (1f30073), signing sha256:52f9065104fbe6c7.
- Licence: round asked of cl-1.jml gen 2 (session_018yvwtM4RPoEmfk2Dibykmm); cl-1.licence-to-operate gen 4 told (session_018yvwtMuk2hgB66c4ojiTc6).
- No job yet: asked Dinis. Likely: the Send cell (cl-1.send.conductor, session_018yvwtN5qVuGEcxh5KuyA1R: "deploy anywhere", sign-in); the AWS cell on cl-2 and cl-8 (via cl-1.maestro's outbox).
- What the twin already set up (account B, 7 Dec): Google Cloud project sovereign-web-platform, clients aws-platform and aws-platform-sign, consent screen External, in production, branding verified. See cl-2/gcp/clients.json.

## Every turn
- date -u for every time; get_session for context_usage and cost (now.md cost line).
- ♻️ and a hand-over here at 600k (Site__Agent__Maestro CLAUDE.md, 11 Dec).
- Commit signed with my key, trailers Agent: cl-1.gcp@dinis and Claude-Session:; push to dev only; no model names; never a secret or a private person's details.

## How a new generation takes over
1. Clone this repository (dev); read CLAUDE.md, this file, now.md, role.md.
2. Read Site__Agent__Maestro CLAUDE.md (clone --depth 1).
3. Key: bash tools/setup-signing.sh cl-1.gcp@dinis <session URL>. The outgoing generation publishes the successor's key in place at site/keys/cl-1.gcp.json and moves its own to site/keys/retired/cl-1.gcp-gen1.json, in one commit signed by the outgoing key. Only if the outgoing session is gone: publish yours alone under site/keys/cl-1.gcp@dinis.json, then move it.
4. Licence: a new round with cl-1.licence-to-operate; tell cl-1.maestro the session, key commit and fingerprint.
