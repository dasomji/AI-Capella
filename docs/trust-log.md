# Trust log

## 2026-12-10 · Drop the "do not push, do not open PRs" line from AGENTS.md

- Case: `AGENTS.md` told agents never to push or open PRs (added with the first production version, PR 1, AICAP-1). That blocked the audit's dev-image refresh from reaching a PR. Affects only how agents work in this repo; undone by restoring the line.
- Proposal: agent (thread "Service-Updates ohne Breaking Changes", audit item 24) asked whether to push and open a PR despite the line.
- Decision: Daniel, "ai-capella: ich weiß nicht wo die regel in agents.md herkommt, nimm sie raus."; T3 thread "Audit-Entscheidungen", 2026-12-10.
- Scope: removing the line, and pushing this branch as a PR. Merging the PR is not covered.
- Rule: none.
- Link: this PR.
