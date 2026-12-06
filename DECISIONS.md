# Decisions

Record material product or architecture choices with the date, decision, rationale and issue or PR link. Routine PRs need no entry.

## 2026-12-06 — Simplify the template workflow

Retire `changes/` packets, the local digest-bound approval machinery in `repo.py` and `contracts.py`, per-file byte caps, template-only evaluations and hooks. Agree on plans in conversation, edit canonical root documents directly and summarize implementation evidence in PRs. This reduces duplicate records while preserving focused checks for prose, repository hygiene and new Python comments. [Issue #64](https://github.com/naelonambul/sdlc-project-template-agent/issues/64)
