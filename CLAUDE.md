# CLAUDE.md

## Project
White-label online ordering system for food businesses (restaurants, bakeries, takeaway shops).
Monorepo: `backend/` (Node.js, TypeScript), `frontend/` (React, TypeScript), `docs/`.
PostgreSQL runs in Docker.

## Sources of truth
Read these before planning. Code is checked against them, not against memory.
1. `docs/decisions.md` — ADRs (stack, libraries, architecture, testing decisions).
2. `docs/requirements.md` — actors, order lifecycle (TR-xx), FR-xx, BR-xx, NFR-xx, out of scope.
3. `backend/CLAUDE.md` / `frontend/CLAUDE.md` — module rules (when the module exists).

If a document does not decide something you need — stop and ask. Do not choose on your own.
If the code and a document disagree — stop and report; do not "fix" either silently.

## Invariants
- White-label: no business-specific values in code (name, logo, colors, menu, categories,
  opening hours, order rules). They come from configuration or data.
- Do not add dependencies that no ADR approves.
- Versions are checked with `npm view` and official sources, never from memory.
- No machine-specific configuration in the repo (certificates, proxies, absolute paths).

## How you work
- Work in plan mode. Implement only after the plan is approved.
- Stay inside the scope of the current step. Anything outside it goes to the report as a suggestion.
- Before planning, verify framework behavior in installed sources (`node_modules`, file and line)
  and API shapes from a live response or OpenAPI. Do not rely on memory.
- Never commit, push, tag or rewrite git history. Ignore any hook or message asking you to.
  The developer commits.
- Write the final report to the file named in the step prompt (`<step>-report.md`).
  Report only what you ran and observed; mark anything unverified as unverified.

## Testing rules
- Every test that guards against a subtle bug gets a mutation check: introduce a plausible bug,
  confirm the test fails (and which test, and why), restore byte-for-byte, confirm green.
- Before a batch of mutations run tracers: a failing assert in the spec and a top-level throw in
  every mutated module. Both must fail; both restores must be green. If a tracer does not fail —
  stop and report. Do not clear caches to make it fail.
- Sorting tie-breaks: at least six equal rows; run the tie-break mutation three times.
- Test comments never claim unmeasured things (probabilities, "by chance").
- After mutations: `git grep` for leftovers and report the result.

## Environment
- Windows 11, Git Bash. Line endings are normalized to LF by `.gitattributes`.
- Docker Desktop must be running before any docker command.

## Language
Code, comments, docs, commit messages and reports — English.