# Restart: how a new session of cl-2.gcp takes over

Read this first at every start, recycle or compaction. Then now.md (newest first), role.md, learnings.md.

## Hand-over from gen 1 (2026-12-08T00:26Z, ~331k of context, cost ~12.42 USD)
Gen 1: https://claude.ai/code/session_01Kw9UwCLUk3L7UeHnsoMbY8. Started 7 Dec 22:22 UTC by b.maestro gen 11 at Dinis's word ("yes, start the GCP agent"); parent now b.maestro gen 12 (session_01Kw9UwDArLLMyJmn7bdzhqF). Licensed 23:17Z (Site__Agent__Licence-to-Operate 9737069; copy licence/licence.json; image licence/licence.png). Key: site/keys/cl-2.gcp.json (here 03631b6; first Site__Agent__Conductor 6cc22ec), signing sha256:6e897075a1462014.

Home moved to this repository on 8 Dec at Dinis's word ("here is your repo ... put in here the work you've been done and all the handovers, because this is what should be read every time there's a refresh or compactation"). The old area in Site__Agent__Conductor site/factory/dinis-cruz/cl-2/gcp/ is a pointer to here.

### The job (start prompt: Site__Agent__Maestro site/factory/dinis-cruz/account-b/start-prompts/cl-2.gcp.md, 7e53321)
Guide Dinis, step by step, through what only he can do in Google Cloud: (1) OAuth clients for the AWS cell; (2) a proper domain; (3) Google sign-in verification. Hold no Google credentials; client IDs are public, secrets never. Answer cl-2.aws.conductor (gen 3, session_01Kw9UwFPi3RGJ1XdweZ34Uw) and its children (cl-2.aws.iam gen 2 session_01Kw9UwDzQokPAU3zCer7Eun; cl-2.aws.dev gen 1 session_01Kw9UwDJ1SJUY2SXqbXrBUG) on GCP facts.

### Where it stands (all done by Dinis in his own browser, 7 Dec)
- Google Cloud project: sovereign-web-platform (number 374618197906). Details in clients.json.
- Clients: aws-platform (platform sign-in, 22 Nov; AWS roles trust it with aud and sub pinned) and aws-platform-sign (signing, made 7 Dec, ID 374618197906-1r020e1s6eah5sf4msscvhqp28p716no.apps.googleusercontent.com, origin https://aws.platform.sovereignweb.site, trusted by no AWS role). Dinis chose the platform origin, not a sign. subdomain.
- Consent screen: External, In production (published), app name "Sovereign Web Platform", logo logo/logo-google-120.png (made by gen 1), branding VERIFIED and published; data access needs no verification (only openid, email, profile). Home, privacy and terms pages live on aws.platform.sovereignweb.site (built by cl-2.aws.dev, Site__Platform__AWS 261b8b6, b2d41f2), footer links on every page. Gen 1's privacy draft: drafts/.
- Authorised domain sovereignweb.site: DNS in Route 53. Search Console: the first property was under another of Dinis's Google accounts; gen 1 advised a Domain property under the project's account (second TXT value). Branding was then verified; how he fixed it is not recorded.
- Job (2), a new domain: not needed so far; nothing bought.
- cl-2.aws.iam confirmed (templates at Site__Platform__AWS b2d41f2): every role trusting accounts.google.com pins aud and sub with StringEquals; live roles not checked (needs Dinis's yes on exact read calls; iam can write them).

Gen 1 was archived at Dinis's word at ~01:04 UTC on 8 Dec; its key ends with its session, so a new generation publishes its own key alone under the full agent id (step 3, second path).

### Open
1. Google's "Use secure flows" warning: aws-platform "not using the state parameter". The site never makes an OAuth authorization request (all 290 commits checked; dev confirms); sign-in is google.accounts.id ID tokens, where state does not apply. Left as noted, not acted on, unless a source appears.
2. /poc/sign/ (PoC 1) still signs with the platform client; iam and dev agree to retire it or point it at signClientId; dev asked Dinis in its session. Not mine to do; watch only.
3. Nothing waits on Dinis from me. More Google Cloud work starts in this session at his word.

### Every turn
- `date -u` for every time; get_session for context and cost (now.md cost line, standard form).
- ♻️ and a hand-over here at 380k.
- Commit signed with my key, trailers Agent: cl-2.gcp@dinis and Claude-Session: in one block; push to dev only; no model names; never name a private person; never record a secret or a personal email address.

## How a new generation takes over
1. Clone this repository (dev); read CLAUDE.md, this file, now.md, role.md, learnings.md.
2. Read Site__Agent__Maestro CLAUDE.md and site/factory/dinis-cruz/account-b/start-prompts/_lines-every-prompt.md.
3. Key: run tools/setup-signing.sh cl-2.gcp@dinis <your session URL>. The predecessor marks its key superseded only after signing your in-place swap of site/keys/cl-2.gcp.json here. If it is gone, publish yours alone as site/keys/cl-2.gcp@dinis.json, then move it.
4. Licence: a new round with cl-2.licence-to-operate (gen 4: session_01Kw9UwETvGxf4sAJuCGcsNM); reviewers cl-2.jml, cl-2.abp, cl-2.security, cl-2.accountant. ABP wants Dinis's lane confirmation in your own session.
5. Tell b.maestro your session, key commit and fingerprint.
