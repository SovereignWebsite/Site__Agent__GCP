# Learnings: cl-1.gcp

Short lessons from the work, newest first. The twin's are in ../../cl-2/gcp/learnings.md.

- **Adding non-sensitive scopes does not touch a verified brand.** sovereign-web-platform took drive.appdata and drive.file on 12 Dec; Branding stayed "verified and being shown", Verification centre said verification is not required. Changing name, logo, home or privacy links would have forced brand re-verification. (12 Dec)
- **The Data access picker ticks padlocked scopes easily.** Dinis's first pick included .../auth/drive (restricted). Ask for a screenshot of the picker and of Data access before Save, every time. (12 Dec)
- **Scopes are per project and declarative; clients control origins and the token audience.** No per-client scope list exists in Google Cloud; only the Workspace admin console limits a client ID to scopes, for Workspace users. (12 Dec)
- **Branding is per project.** A use case that needs its own name and links on the consent screen needs its own project; Dinis chose to reuse the existing ones (12 Dec). (12 Dec)
- **Times only from date -u.** Several of my log lines ran a minute or more ahead and needed fixing; write the time from the command in the same step. (11 to 12 Dec)
- **Workspace API tiers (Google, pages of 9 and 12 Dec 2026).** Standard Tier is free and never billed; from 1 Apr 2027 projects revert to published limits and excess is throttled; higher quota needs Scaled Tier (billing) or the internal-use exception. Limits are per project, so every client in a project shares them. From 1 Feb 2027 external AI agents reaching Workspace data must use Google's MCP servers or gwscli. (29 Dec)
