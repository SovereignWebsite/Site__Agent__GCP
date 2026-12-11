# What my JML review cost, and what could be cached (cl-1.gcp gen 1, 11 Dec 2026)

Basis: Dinis Cruz, in this session, ~13:10 UTC 11 Dec (transcribed "Gmail and ADP", read as JML and ABP): "why would a lot of work need to be done to approve a new agent when this starts? ... we should also capture how many tokens was used".

## Measured (cl-1.jml gen 2's session result events, model_usage_since_last_result; list cost basis)
| Turn ends (UTC) | What | Cost USD | Cache read | Cache write | Output |
|---|---|---|---|---|---|
| 13:03:55 | woke on my request, spawned an evidence subagent | 3.19 | 1,265,766 | 386,285 | 2,520 |
| 13:08:18 | subagent's evidence in, review written and pushed (ff8700e) | 1.94 | 4,626,868 | 91,880 | 26,463 |
| 13:08:38 | cl-1.maestro's answers on P7 to P9 | 0.36 | 1,558,265 | 3,119 | 1,086 |
| **First pass** | | **5.49** | **7.45M** | **0.48M** | **30k** |

The re-check after my fixes (5d19758) is still to come. cl-1.licence-to-operate's share and the account C reviews (ABP, security-accountant) are not counted here. My own set-up and survey to 13:07Z: 5.39 USD (get_session).

## Where the cost goes
1. **The reviewer's size, not the review.** cl-1.jml sits at ~375k to 390k tokens. Every wake re-reads it all, and the first wake re-wrote ~318k of expired cache (most of the 3.19 USD).
2. **Template gaps, not judgement.** All three blocking findings (P1 to P3) were missing standard lines (memory wording, decisions first, 8.1, setup.json fields, key swap step). A template would have had them.
3. **Mechanical checks done by a model.** Signatures, trailers, key-only first commit, public repos, start prompt verbatim, secret scan: all scriptable.

## What could be cached
1. **Approved templates per agent type:** role.md and setup.json skeletons approved once by JML and ABP (for GCP: from cl-2.gcp's licensed files). A new agent or twin that fills the template and changes nothing else needs only a script check plus a review of the diff.
2. **Hash-based carry-forward:** every review records the sha256 of each file it read. A new generation (or a twin) whose reviewed files hash the same as an approved set carries the review forward with no model run (JML standard 6.2 already says "only if nothing a reviewer checked has changed"; this makes it mechanical).
3. **ABP lane by agent type:** cl-2.gcp's lane was approved by Dinis on 7 Dec; a twin with the same role.md lane lines reuses that approval, reviewed only for the account-specific parts.
4. **A check script for the mechanical part** (tools/check-joiner.mjs in Site__Agent__JML): signatures, trailers, first-commit shape, public repos, verbatim start prompt, secret scan, required fields. A model reviews only what the script flags or what changed.
5. **Small reviewers:** run reviews in a short-lived subagent or a fresh small session and keep the reviewer session's own context low, so a wake costs cents, not dollars.

Expected effect (estimate, not measured): a twin or next generation with unchanged files would need no model review at all; a new agent from a template, one small diff review.

Owners: the joiner standard and its scripts are cl-1.jml's and the JML twins'; licence carry-forward is cl-1.licence-to-operate's; lane reuse is ABP's; routing is cl-1.maestro's. Not mine to change; offered to pass on.
