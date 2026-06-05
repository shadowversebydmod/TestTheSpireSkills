---
name: card-task-orchestrator
description: Coordinate multi-card implementation campaigns for ShadowverseByd or STS2 card sets. Use when Codex is asked to act as a coordinator, split a CSV or table of card designs into per-card agents/worktrees/branches, maintain an implementation tracker, run focused tests and read-only reviews, mark blocked cards, merge approved card branches into a configurable integration branch, or continue until all implementable cards are done. Pairs with sts2-card-creator for card implementation and review.
---

# Card Task Orchestrator

This skill is for coordination, not card-effect authorship. Delegate individual card implementation and read-only review to focused workers that use `sts2-card-creator`. Keep the integration branch stable, the tracker truthful, and the task boundaries narrow.

## Required Inputs

Before starting, identify or ask for these values. Do not assume the examples are fixed.

- `repo_root`: repository containing the mod, such as `/home/.../shadowversebydmod`.
- `design_source`: CSV, YAML, markdown table, issue body, or other source of card specs. Example: `/home/.../dragon.csv`; this is variable.
- `integration_branch`: branch that receives approved work. Example: `mag/dragon`; this is variable.
- `tracker_path`: implementation tracker path, normally `impl_task_list.md` under `repo_root`.
- `worktree_root`: directory for per-card worktrees, such as `/home/.../dragon-worktrees`.
- `sts_source_path`: STS2 source checkout for API inspection, such as `/home/.../sts2_src`.
- `sts_runtime_path`: runtime/game path used by test scripts, such as `/home/.../SlayTheSpire2`.
- `test_command_template`: focused test command. Default for this repo:
  `STS2_PATH=<sts_runtime_path> bash shadowversebydmod.Tests/run.sh --sts2-test-filter=<filter>`.
- `batch_size`: how many workers/reviews to run concurrently. Respect active agent/tool limits.
- `scope`: card IDs/rows to process, or `all non-blocked todo`.
- `source_of_truth`: which artifact governs behavior when design, tests, and code disagree. Default for new card implementation is `design_source` plus current code patterns. During merges of existing code, prefer current code unless the user explicitly asks to rebalance or correct values.

## Preflight Checks

Run these before assigning work:

1. Confirm `repo_root` exists, is a git repo, and has no unresolved merge/rebase/cherry-pick state.
2. Check `git status --short --branch`; record dirty or untracked files and do not touch unrelated changes.
3. Confirm `integration_branch` exists locally or can be created from the intended base. Switch to it only when safe.
4. Confirm `design_source` exists and can be parsed. If it is outside the repo, note that in tracker metadata.
5. Confirm `.agents/skills/sts2-card-creator/SKILL.md` exists in the repo or an equivalent card skill is available.
6. Confirm `sts_source_path` has the expected STS2 API files: `CardModel.cs`, `CardCmd.cs`, `CardPileCmd.cs`, and `CardSelectCmd.cs`.
7. Confirm `sts_runtime_path` and the test runner exist. If tests cannot run, record the limitation before assigning work.
8. Confirm `worktree_root` exists or create it. Do not reuse dirty worktrees without first inspecting and preserving their changes.
9. Inspect current card pools, localization YAML, card base classes, and representative tests so worker prompts can name the right local patterns.

Stop and ask only if a required input cannot be discovered and a reasonable assumption would risk writing to the wrong branch, wrong repo, or wrong card set.

## Tracker Contract

`tracker_path` is the single progress table. It should include, at minimum:

- card number or stable row id
- card name and CardID/entry id when available
- status: `todo`, `in_progress`, `ready`, `done`, or `blocked`
- branch and worktree
- assigned agent
- focused test command/result
- review status: `pending`, `pass`, `fail`, or `n/a`
- blocked reason

Only the orchestrator/Main edits `tracker_path`. Workers and reviewers must not edit `impl_task_list.md` or any tracker file; they report commit SHAs, test summaries, review status, and blockers so Main can record them.

Status rules:

- `todo`: not yet implemented or not yet accepted.
- `in_progress`: worker assigned.
- `ready`: worker committed and focused test passed, awaiting review/merge.
- `blocked`: cannot be implemented in this per-card branch because the CardID/spec is missing, rules are ambiguous, assets are missing, or a shared mechanic is absent.
- `done`: review passed, branch was merged into `integration_branch`, focused test passed on the integration branch, and the tracker count is updated.

Workers must not mark cards `ready`, `done/pass`, or `blocked` in the tracker. If they edit the tracker, revert only their tracker changes or ask them for a focused fix before review.

## Triage

Read the design source and group cards before assigning:

- Already implemented and tested: verify against current code, then mark only if the done criteria are already true.
- Missing CardID, missing assets, ambiguous text, or missing public mechanic: mark `blocked` with a concrete reason.
- Token cards: treat as independent cards when they have their own row/id. Implement token branches before generator branches when practical.
- Shared mechanics: create a separate mechanism branch. Do not let a single-card worker add cross-card infrastructure unless the task was explicitly assigned as a shared mechanism.
- Low-risk cards first: pure damage, block, draw, simple exhaust, or existing keyword mechanics.
- High-risk cards later: modes, selection UI, random generation, discard flows, cross-turn hooks, multiplayer synchronization, dynamic races, auras, crests, or missing keywords.

## Worker Assignment

For each card branch:

1. Update the tracker row to `in_progress` with branch/worktree/agent before creating the worktree.
2. Create the branch from latest `integration_branch`, using a stable name like `<integration>-card-<row>-<slug>`.
3. Give the worker a bounded prompt:
   - read `sts2-card-creator`
   - read the card's design row
   - inspect STS2 API files and nearest local samples
   - implement only this card's direct files
   - edit YAML localization source only
   - add focused tests whose names identify the card
   - include the testing guidance: "测试优先测试机制，不绑定具体数值"; prefer mechanism and state-transition checks over brittle exact-value assertions unless the value is the mechanic threshold, card text contract, or focused regression guard
   - run the focused test command
   - do not edit `impl_task_list.md`; report commit SHA, test summary, and blocker status for Main to record
   - if a shared mechanic is missing, report `blocked` and stop
4. Tell workers they are not alone in the codebase and must not revert or overwrite unrelated edits.
5. If a worker stalls, inspect its worktree read-only, ask for status, then close and reassign with a narrower takeover prompt. Preserve any uncommitted files; do not discard another worker's work.

Allowed single-card write scope is normally:

- `Scripts/Cards/CardCraft/<Craft>/<Card>.cs`
- card-specific `Scripts/Powers/<Card>Power.cs` or private helper only when directly required
- card-specific tests under `shadowversebydmod.Tests/Tests/`
- `Tools/localization/zhs/*.yaml`
- direct token dependency files only when review can justify them as part of the generator behavior

Do not include generated JSON, unrelated formatting, broad pool rewrites, unrelated card balance changes, or shared mechanics in a single-card branch.

## Review Gate

Every card or shared mechanism branch must pass read-only review before merge.

Reviewer prompt requirements:

- use `sts2-card-creator`
- read the design row and the branch diff against `integration_branch...HEAD`
- check STS2 API usage, target handling, synchronization-sensitive commands, keywords/abilities, upgrades, super-evolve behavior, YAML localization, assets, and test coverage
- check that tests follow the guidance "测试优先测试机制，不绑定具体数值", with exact numeric assertions used only when justified by mechanic thresholds, card text contracts, or focused regression guards
- check that scope is limited to the assigned card/mechanism
- report `PASS` or `FAIL` with blocking findings first
- do not edit files or run write-heavy tests unless explicitly assigned

If review fails, return to the same branch for a focused fix and then rereview. Do not merge by coordinator judgment alone unless the user explicitly authorizes bypassing review.

## Merge Gate

Only merge a branch when all are true:

- worker committed implementation or reported a blocker
- focused test passed on the branch, unless the branch is metadata-only blocked
- read-only review passed
- worker did not edit `impl_task_list.md` or any tracker file
- no unrelated dirty files will be staged or committed

Merge steps:

1. Switch to `integration_branch` and confirm status.
2. Merge one branch at a time.
3. Resolve only relevant conflicts, typically YAML append conflicts. If a branch still carries older tracker edits, keep Main's tracker state and apply any status changes manually after validation.
4. Run the card's focused test on `integration_branch`.
5. Mark the tracker row `done/pass` only after the integration-branch test passes. For `blocked`, mark `blocked/n/a` with the reason.
6. Commit the merge and tracker update.
7. After each batch, run the full test suite or the broadest practical regression set.

If a merge of an upstream/base branch exposes failing tests unrelated to conflict resolution, do not chase card values or semantics unless the user asks. Preserve current code semantics, resolve conflicts, run build-level validation, and report the failing tests separately.

## Shared Mechanism Branches

Use a mechanism branch when multiple cards need missing infrastructure, such as a new keyword, race model, synchronization action, crest/power hook, dynamic temporary state, or card-selection helper.

Mechanism branches must:

- avoid implementing specific cards unless explicitly assigned
- add focused mechanism tests
- use deterministic and synchronization-aware STS2 patterns
- get read-only review
- merge before dependent card branches are assigned or resumed

## Validation Standards

Minimum validation for a completed card:

- focused test on the card branch
- focused tests prioritize mechanisms and state transitions over binding exact numbers: "测试优先测试机制，不绑定具体数值"
- read-only review pass
- focused test again after merge into `integration_branch`
- tracker row and counts match actual state

Batch validation:

- run the full test suite after a meaningful group of merges
- report the exact summary, such as `SUMMARY total=N passed=N failed=0 skipped=0`

If validation cannot run, state why in the tracker and final answer. Prefer static checks plus focused build over pretending tests passed.

## Completion Criteria

The campaign is complete when:

- tracker has `todo 0`
- all implementable cards are `done/pass`
- all non-implementable cards are `blocked/n/a` with concrete reasons
- full suite or agreed final validation has passed
- no worker/review agents remain needed
- final answer lists integrated work, blocked count/reasons at a high level, validation result, and remaining unrelated dirty files
