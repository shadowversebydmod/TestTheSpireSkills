---
name: sts2-card-creator
description: Create, port, or modify Slay the Spire 2 card models under ${STS_SOURCE_PATH}/MegaCrit/sts2/Core/Models/Cards and ShadowverseByd mod cards in this repo that derive from `ShadowverseCard` or related custom card bases. Use when Codex needs to implement a new STS2 or ShadowverseByd card, clone an existing card pattern, change cost/type/rarity/targeting/keywords/upgrades/DynamicVars/components/card pools/starting decks/localization/portraits, or handle mod concepts such as Spellboost, Skybound Art, Super Skybound Art, Super Evolve, races, alternate art, Earth Sigil/Rite, Mode, Act, Countdown, Accelerate, Enhance, Fusion, Reanimate, Necromancy, Crimson, Encroach, Destruction, Immortal, Last Words, Aura, or repo localization rules. Also use for STS2 卡牌制作、卡牌效果移植、卡牌模型修改相关请求。
---

# STS2 Card Creator

Use the current code as the contract. References are navigation aids, not authority. If `${STS_SOURCE_PATH}`, this repo, and a reference file disagree, trust this order:

1. `${STS_SOURCE_PATH}` current source
2. Current repo source
3. This skill's references

For GPT-5.5, work outcome-first: preserve the requested card behavior, cite current evidence, keep edits narrow, and stop after implementation plus validation. Do not create temporary planning files or split work into named analysis/writing agents unless the user explicitly asks for that workflow.

## Source Workflow

1. Classify the request as answer-only, design, implementation, or review. If the user asks to add or change a card, implement the change instead of only proposing it.
2. Locate the closest current examples with `rg` before reading references. Start with:
   - `${STS_SOURCE_PATH}/MegaCrit/sts2/Core/Models/CardModel.cs`
   - `${STS_SOURCE_PATH}/MegaCrit/sts2/Core/Commands/CardCmd.cs`
   - `${STS_SOURCE_PATH}/MegaCrit/sts2/Core/Commands/CardPileCmd.cs`
   - `${STS_SOURCE_PATH}/MegaCrit/sts2/Core/Commands/CardSelectCmd.cs`
   - `${STS_SOURCE_PATH}/MegaCrit/sts2/Core/Models/Cards/`
3. For ShadowverseByd cards, also inspect:
   - `Scripts/Cards/CardInterface/ShadowverseCard.cs`
   - `Scripts/Cards/CardKeywords/ShadowverseByd.cs`
   - `Scripts/Cards/CardPool/`
   - `Scripts/Components/` for Mode, Accelerate, Enhance, Fusion, Invocation, or other component-driven mechanics
   - nearest samples under `Scripts/Cards/CardCraft/{Runecraft,Portalcraft,Abysscraft,Neutral,Token,Curse,Status}/`
4. Read references only when source examples do not settle the pattern:
   - Shared STS2 card rules: [references/foundation.md](references/foundation.md)
   - ShadowverseByd card contract: [references/shadowverse-card.md](references/shadowverse-card.md)
   - Component cards: [references/minionlib-component.md](references/minionlib-component.md)
   - Type-specific STS2 cards: [references/attack.md](references/attack.md), [references/skill.md](references/skill.md), [references/power.md](references/power.md), [references/status.md](references/status.md), [references/curse.md](references/curse.md), [references/quest.md](references/quest.md)
5. When citing code in the final answer, produce fresh file:line references from the current checkout. Do not rely on old line numbers inside references.

## Implementation Rules

- Match the nearest current sample by card type, target type, resource model, and mechanic before inventing a new pattern.
- For custom ShadowverseByd cards, use the current component-aware signatures from `CustomComponentsCardModel`: `OnPlay(PlayerChoiceContext, CardPlay, ComponentContext)` and `OnUpgrade(ComponentContext)` when overriding play or upgrade logic.
- Add the correct `[Pool(typeof(...))]` attribute for repo cards. Use `RunecraftCardPool`, `PortalcraftCardPool`, `AbysscraftCardPool`, or the appropriate STS2 pool such as `TokenCardPool`, `ColorlessCardPool`, `CurseCardPool`, or `StatusCardPool`. Do not edit custom pool `GenerateAllCards()` lists for normal BaseLib custom cards.
- Update starting decks only when the card should be a starter. Current character files live in `Scripts/Characters/`.
- Edit localization source under `Tools/localization/zhs/*.yaml`. The build target runs `Tools/localization/convert.py` to generate `shadowversebydmod/localization/zhs/*.json`; avoid hand-editing generated JSON unless the user explicitly asks.
- Keep portrait resources aligned with `Pool.Title` and `Id.Entry`, normally under `images/Cards/<Pool.Title>/<Id.Entry>.png` plus optional `_UPGRADED`, `_SUPER`, and alternate-art variants.
- Use deterministic game commands and the existing selection/synchronization patterns. For multiplayer-sensitive choices, random selection, card selection, generated cards, or pile mutation, copy a current pattern that uses `CardCmd`, `CardPileCmd`, `CardSelectCmd`, `RunState.Rng`, or synchronizer-aware helpers.
- Ask the user only when a card's rules are ambiguous enough that a reasonable implementation would likely be wrong.

## ShadowverseByd Rules

- `Abilities` and `CanonicalKeywords` are separate. `Abilities` enables base-class or component behavior; `CanonicalKeywords` controls card display and keyword tooltips. Add both only when both are needed.
- `CardAbility.Spellboost` requires `new IntVar(SpellboostVar, 0)` in `CanonicalVars`; overrides of `Spellboosted(int count)` usually call `base.Spellboosted(count)` first.
- `CardAbility.SkyboundArt` uses `new SkyBoundVariable(count, isUnionBurst)`; `CardAbility.SuperSkyboundArt` uses `new SuperSkyBoundVariable(count)`. Check readiness with `SkyBoundVariable.Key`, `SkyBoundVariable.Key2`, or `SuperSkyBoundVariable.Key`.
- When overriding `AfterCardPlayed(...)`, call `base.AfterCardPlayed(...)` unless intentionally bypassing Spellboost reset, Reanimate capture, Enhanced handling, and super-evolve cleanup.
- Use `BaseHoverTips` for extra ShadowverseCard hover tips so race hover tips from `RaceHoverTips` remain attached.
- If a non-attack card has an upgraded portrait, override `HasUpgradedPortrait => true`.
- If a card can super evolve without an independent `_SUPER` portrait, either provide the resource or override `PortraitPath` using a current special-case sample.
- `SelectionScreenPrompt` is required only when the selected API reads it. If code reads it, add `selectionScreenPrompt` under the card's YAML localization entry.

## Response Style

- For "how do I do this" or "where is this implemented" questions, lead with 3-7 current source paths and function/member names, then give the short explanation.
- For implementation tasks, summarize the changed files, the card behavior implemented, and the validation performed.
- If validation cannot run because of environment or dependency limits, state that plainly and include the best static checks performed.

## Deliverable Checklist

- Cost, type, rarity, target, pool, and class name match the design.
- `CanonicalVars`, `CanonicalKeywords`, `Abilities`, `Races`, and hover tips are all necessary and consistent.
- `OnPlay`, hooks, components, and upgrade logic match the card text.
- Single-target cards handle missing `cardPlay.Target` consistently with nearby samples.
- Localization source in `Tools/localization/zhs/*.yaml` includes title, description, and any selection prompt or component text.
- Starter cards, generated tokens, portraits, alternate art, and super-evolve art are wired only when required.
- Mechanic-specific state such as Spellboost, Skybound, Enhance, Fusion, Reanimate, Necromancy, or Mode follows an existing repo sample.
- A build, targeted test, or at least syntax/reference sanity check has been run when files changed.
