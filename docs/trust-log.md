# Trust log

## 2026-12-10 · Drop the "do not push, do not open PRs" line from AGENTS.md

- Case: `AGENTS.md` told agents never to push or open PRs (added with the first production version, PR 1, AICAP-1). That blocked the audit's dev-image refresh from reaching a PR. Affects only how agents work in this repo; undone by restoring the line.
- Proposal: agent (thread "Service-Updates ohne Breaking Changes", audit item 24) asked whether to push and open a PR despite the line.
- Decision: Daniel, "ai-capella: ich weiß nicht wo die regel in agents.md herkommt, nimm sie raus."; T3 thread "Audit-Entscheidungen", 2026-12-10.
- Scope: removing the line, and pushing this branch as a PR. Merging the PR is not covered.
- Rule: none.
- Link: this PR.

## 2026-12-10 · Merge of the dev and CI image refresh (PR 11)
- Case: PostgreSQL 17.11 -> 17.12 (patch) and Mailpit 1.27 -> 1.34.1 (minor) in `compose.yaml` and the CI service containers. Affected: developers and CI; production image and deploy path unchanged. If wrong: dev or CI containers or a CI suite fail; an existing local dev database keeps its data in its volume (17.12 documents conditional GIN reindex guidance; a revert does not undo index corruption that predates the update). Undone by revert.
- Proposal: agent in the "Audit-Entscheidungen" thread; cross-family review (GPT) "merge-ready", consequence call made stricter as above.
- Decision: Daniel, in the "Audit-Entscheidungen" thread: "generell dürfen agents nicht nur patches sondern auch minor-versionen updaten ohne fragen, wenn es keine braking changes gibt". The AGENTS.md change in this PR is his order: "nimm sie raus".
- Scope: standing permission for patch and minor updates with no breaking changes; applied to this PR's merge.
- Rule: none (standing permission; proposed as part of R4 in chefs-kitchen PR 52).
- Link: https://github.com/dasomji/AI-Capella/pull/11
