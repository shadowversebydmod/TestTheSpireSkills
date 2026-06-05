---
name: card-task-orchestrator
description: Coordinate multi-card implementation campaigns for Slay the Spire 2 mods that use TestTheSpireTemplate. Use when Codex should split a card spec list into per-card branches or worktrees, maintain a tracker, assign focused card implementation/review work, merge approved branches, and keep TestTheSpire validation honest. Pairs with sts2-card-creator for individual card implementation and review.
---

# Card Task Orchestrator

This skill coordinates a campaign. It does not author card effects directly. Delegate card implementation and read-only review to focused workers that use `sts2-card-creator`; keep tracker state, branch state, and validation results truthful.

For GPT-5.5-style runs, keep the loop outcome-first: inspect current repo state, assign the next narrow unit, validate, record what changed, and continue. Avoid long planning files unless the tracker itself is the deliverable.

## Required Inputs

Identify these before assigning work:

- `repo_root`: STS2 mod repository, normally a TestTheSpireTemplate-derived repo.
- `design_source`: CSV, YAML, markdown table, issue body, or another card spec list.
- `integration_branch`: branch that receives reviewed work.
- `tracker_path`: campaign tracker, usually `impl_task_list.md` under `repo_root`.
- `worktree_root`: directory for per-card worktrees.
- `sts_runtime_path`: Slay the Spire 2 install used for TestTheSpire runs.
- `scope`: card IDs/rows to process, or `all non-blocked todo`.
- `batch_size`: maximum concurrent workers/reviews. Respect active tool limits.

Default validation command shape:

```bash
dotnet msbuild CharMod.Tests/CharMod.Tests.csproj \
  -restore \
  -t:RunSts2Tests \
  -p:Sts2Path=<sts_runtime_path> \
  -p:Sts2TestArgs=--sts2-test-filter=<filter>
```

If the project renamed `CharMod.Tests`, discover the actual test project with `rg --files -g '*.Tests.csproj'`.

## Preflight

Run these before creating worktrees:

1. Confirm `repo_root` is a git repo and has no merge/rebase/cherry-pick in progress.
2. Inspect `git status --short --branch`; record dirty/untracked files and avoid unrelated changes.
3. Confirm `integration_branch` exists locally or create it from the intended base.
4. Confirm `design_source` exists and can be parsed.
5. Confirm `.agents/skills/sts2-card-creator/SKILL.md` resolves; if this repo uses bundled skills, run `git submodule update --init --recursive`.
6. Confirm local reference sources exist or know how to generate them:
   - `local/sts2-decompiled/sts2.csproj`
   - `local/BaseLib-StS2/`
   - `local/MinionLib/`
7. Confirm `sts_runtime_path` exists and contains an STS2 data directory.
8. Confirm the test mods directory is not polluted by another active TestTheSpire test mod. If it is, record the limitation or isolate before validation.
9. Inspect representative cards, components, localization JSON, and current tests so worker prompts name real local patterns.

Ask the user only when a missing input could send work to the wrong repo, branch, card set, or runtime.

## Tracker Contract

Only the orchestrator edits `tracker_path`. Workers and reviewers report back; they do not mutate tracker state.

Track at least:

- row/card id
- card name
- status: `todo`, `in_progress`, `ready`, `done`, or `blocked`
- branch and worktree
- assigned worker/reviewer
- focused test command and result
- review status: `pending`, `pass`, `fail`, or `n/a`
- blocked reason

Status rules:

- `todo`: not accepted yet.
- `in_progress`: worker assigned.
- `ready`: worker committed and focused validation passed, pending review/merge.
- `blocked`: missing spec, ambiguous behavior, missing asset, missing shared mechanic, or validation environment unavailable.
- `done`: review passed, branch merged into `integration_branch`, integration validation passed, tracker updated.

## Triage

Group work before assigning:

- Already implemented: verify against source and tests before marking done.
- Missing ID/spec/assets: block with a concrete reason.
- Token/generated cards: treat as independent units when they have their own model or localization.
- Shared mechanics: create a mechanism branch first; do not let a single-card worker add broad infrastructure.
- Low-risk first: damage, block, draw, discard, exhaust, simple powers, straightforward components.
- High-risk later: selection UI, random generation, pile mutation, cross-turn hooks, multiplayer-sensitive actions, and reusable components.

## Worker Assignment

For each card branch:

1. Update tracker row to `in_progress`.
2. Create a branch/worktree from latest `integration_branch`, with a stable name such as `<integration>-card-<row>-<slug>`.
3. Give a bounded worker prompt:
   - use `sts2-card-creator`
   - read the design row and nearest local samples
   - inspect `local/sts2-decompiled/`, `local/BaseLib-StS2/`, and `local/MinionLib/` before coding
   - implement only the assigned card or mechanism
   - update localization JSON under the mod payload
   - add focused TestTheSpire tests when behavior changes
   - prefer mechanism/state-transition assertions; use exact values only when they are the card text contract or regression guard
   - run the focused test or report why it cannot run
   - do not edit the tracker
4. Tell workers not to revert unrelated changes.
5. If a worker stalls, inspect read-only, preserve its files, then reassign a narrower task.

Normal single-card write scope:

- card model under the project card folder
- card-specific component/power/helper only when directly required
- localization JSON for that card/component/keyword
- focused tests under the test project
- direct token dependency files when justified by generator behavior

Do not include generated build output, unrelated formatting, broad pool rewrites, unrelated balance changes, or shared mechanics in a single-card branch.

## Review Gate

Every card or shared mechanism branch gets read-only review before merge.

Reviewer prompt:

- use `sts2-card-creator`
- compare branch diff against `integration_branch...HEAD`
- check STS2 API usage, target null handling, command determinism, synchronization-sensitive choices, upgrades, components, localization, and tests
- verify scope is limited to the assigned card/mechanism
- report `PASS` or `FAIL`, with blocking findings first
- do not edit files unless reassigned as a fixer

If review fails, send the branch back for a focused fix and rereview.

## Merge Gate

Merge one branch at a time only when:

- worker committed implementation or reported a blocker
- focused validation passed or the branch is explicitly blocked/metadata-only
- read-only review passed
- tracker was not edited by the worker
- no unrelated files will be staged

Merge steps:

1. Switch to `integration_branch` and confirm status.
2. Merge the branch.
3. Resolve only relevant conflicts.
4. Run the focused test on `integration_branch`.
5. Mark tracker `done/pass` only after integration validation passes; mark blocked items `blocked/n/a`.
6. Commit merge and tracker update.
7. After a batch, run the broadest practical TestTheSpire validation.

## Completion Criteria

The campaign is complete when:

- tracker has `todo 0`
- implementable cards are `done/pass`
- non-implementable cards are `blocked/n/a` with concrete reasons
- agreed final validation passed or the limitation is recorded
- no worker/review thread remains needed
- final answer lists integrated work, blocked items, validation summary, and unrelated dirty files
