# Mandatory Engineering Evidence Requirements - Release

Adopted 2026-12-03 on dedicated governance branch `governance/engineering-evidence-2026-12-03`.

**Additive only.** This document is the sole file on the branch. No existing
file, branch, tag, working tree, or uncommitted change was modified: the branch
was created in a separate git worktree from `Release` (branch `main`,
HEAD `1cd979026896`, dirty files at adoption: 0).

## Authoritative source

Requirements are defined centrally in `deadadm1n/goblincontrol`:
- `docs/governance/ENGINEERING_EVIDENCE_REQUIREMENTS.md` (mandatory, every assignment)
- `docs/governance/AGENT_INSTRUCTIONS.md` (Engineering Evidence, Release Boundaries)

This file repeats the binding rules and adds the Release-specific section.

## Classification

Release metadata and distribution records (traceability hub).

## Required per assignment (binding here too)

- **Scope**: objective, owner/requester, repo/worktree, branch, base SHA.
- **Execution receipt**: session/run ID, actual provider/model/runtime,
  start/end timestamps, exit/result status.
- **Change evidence**: `git diff --stat`, commit SHA(s), files touched, no unrelated files.
- **Verification**: commands/tests run with exact results and pass/fail counts.
  "Ran" without counts is not evidence.
- **Risk/rollback**: what can break, rollback command/procedure, migration notes.
- **Security**: no credentials/tokens/secrets/private IDs (network addresses,
  Discord identifiers, raw session identifiers) in commits, logs, or evidence.
- **Blockers**: explicit, with evidence; no silent fallback or guessed completion.

## Status rules

- `running` / `connected` / `no error` != complete.
- `complete` requires artifact evidence; `verified` requires independent
  inspection or reproducible evidence.
- Uncertain or non-idempotent operations: no blind retry.

## Release boundaries (this repository)

- Dev -> Integration: tested branch merge, scoped diff, evidence attached.
- Integration -> Production: all mandatory evidence, owner approval, release
  tag, rollback verified.
- **No direct dev-to-production. No production deployment without owner authorization.**

## Release facts (as observed 2026-12-03)

- Branch `main`, HEAD `1cd979026896`, working tree clean at adoption.
- Engineering instructions: README only.
- CI: none.
- Build: none (metadata/description only).
- Release boundaries: tags `v0.1.0`, `v0.1.019-baseline`, `v0.1.022`, `v0.1.1`, `v0.1.2`.
- Evidence documents present: none (repository describes release distribution).

## Repo-specific evidence for Release

- A release record must contain: source commit SHA, artifact SHA256, the test
  evidence reference (repo + result counts), and a rollback plan - this is the
  central requirement restated for this repository.
- State explicitly what a release does **not** establish (e.g. publication,
  customer availability) to avoid overstated status.
- Evidence storage: `docs/governance/` (this directory).

## Evidence storage

- Record evidence under docs/governance/ (this directory), or attach it to the pull request.
- Evidence files must be sanitized: no secrets, tokens, private network
  identifiers, Discord identifiers, or raw session identifiers.

## Why a governance branch

Keeps review isolated: merge via pull request after the owner accepts it. The
default branch and all existing history remain untouched until that approval.
