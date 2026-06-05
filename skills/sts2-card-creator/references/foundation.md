# Shared Foundations

This file is an index and checklist. Re-open current source with `rg -n` before citing line numbers or editing behavior.

## Core STS2 Entry Points

Start from these source files, then find the closest existing card under `${STS_SOURCE_PATH}/MegaCrit/sts2/Core/Models/Cards/`:

- `CardModel.cs`: title/description/selection prompt, cost models, keywords, dynamic vars, hover tips, play/upgrade hooks, target validation, asset paths, and pool lookup.
- `CardCmd.cs`: upgrade, transform, discard/exhaust, enchant/afflict, autoplay, and other card mutations.
- `CardPileCmd.cs`: draw, add generated cards, move cards between piles.
- `CardSelectCmd.cs` and `CardSelectorPrefs.cs`: hand/grid/choose-card selection and selection prompt parameters.
- `CardPoolModel.cs` and `MegaCrit/Sts2/Core/Models/CardPools/`: base game pool membership.

Key enums live under `${STS_SOURCE_PATH}/MegaCrit/sts2/Core/Entities/Cards/`: `CardType`, `CardRarity`, `TargetType`, and `CardKeyword`.

## Choosing a Sample

Choose examples by behavior, not by card name:

- Same `CardType`
- Same `TargetType`
- Same cost family: fixed energy, energy X, fixed stars, or star X
- Same action family: damage, block, draw/discard, apply power, generate card, select card, transform, exhaust, quest hook, component hook
- Same multiplayer risk: local choice, random choice, generated card, or combat-state mutation

Only use type references after finding at least one current source sample:

- [attack.md](attack.md)
- [skill.md](skill.md)
- [power.md](power.md)
- [status.md](status.md)
- [curse.md](curse.md)
- [quest.md](quest.md)

## ShadowverseByd Repo Overlay

For cards in this repo, inspect these after the STS2 base entry points:

- `Scripts/Cards/CardInterface/ShadowverseCard.cs`
- `Scripts/Cards/CardKeywords/ShadowverseByd.cs`
- `Scripts/Cards/CardPool/`
- `Scripts/Cards/CardCraft/`
- `Scripts/Components/`
- `Scripts/Characters/`
- `Tools/localization/zhs/`

Current custom pools are `RunecraftCardPool`, `PortalcraftCardPool`, and `AbysscraftCardPool`. Repo cards normally declare their pool with BaseLib's `[Pool(typeof(...))]` attribute. Built-in special pools such as `TokenCardPool`, `ColorlessCardPool`, `CurseCardPool`, and `StatusCardPool` are also used for generated, neutral, curse, and status cards.

Do not assume a custom card pool requires editing `GenerateAllCards()`. For normal BaseLib cards, the `[Pool]` attribute is the registration surface; the custom pool classes provide title, frame, color, and energy metadata.

## Localization and Assets

Edit YAML source:

- `Tools/localization/zhs/cards.yaml`
- `Tools/localization/zhs/card_keywords.yaml`
- `Tools/localization/zhs/static_hover_tips.yaml`
- `Tools/localization/zhs/components.yaml`
- other `Tools/localization/zhs/*.yaml` files as needed

`Tools/localization/convert.py` generates ignored JSON under `shadowversebydmod/localization/zhs/*.json`. The project publish target runs this converter. Prefer editing YAML and let the build regenerate JSON.

`CardModel` logical localization keys are still `cards.<Id.Entry>.title`, `cards.<Id.Entry>.description`, and `cards.<Id.Entry>.selectionScreenPrompt`. In YAML source this appears as:

```yaml
CardClassName:
  title: ...
  description: ...
  selectionScreenPrompt: ...
```

The converter prefixes and flattens the generated JSON key to `SHADOWVERSEBYDMOD-...`.

Portrait resources should match the pool title and model id entry used by `ShadowverseCard`: `images/Cards/<Pool.Title>/<Id.Entry>.png`, with `_UPGRADED`, `_SUPER`, and alternate-art variants only when the card exposes those states.

## Dynamic Vars, Keywords, and Hover Tips

Use these only when card text or logic needs them:

- `CanonicalVars`: for values consumed by code or displayed in localization.
- `CanonicalKeywords`: for STS2 or custom keyword display and tooltip integration.
- `BaseHoverTips` on `ShadowverseCard`: for extra tips while preserving race tips.
- `ExtraHoverTips` on plain `CardModel` / non-Shadowverse bases.

Do not duplicate values in prose if a `DynamicVar` already drives the description. Keep card text, dynamic variables, and upgrade previews tied to the same source of truth.

## Costs and Targets

- Fixed energy: constructor cost argument.
- Energy X: override `HasEnergyCostX`, resolve with `ResolveEnergyXValue()`.
- Fixed stars: override `CanonicalStarCost`.
- Star X: override `HasStarCostX`, resolve with `ResolveStarXValue()`.
- Single target cards usually guard `cardPlay.Target` in `OnPlay`; match the closest sample's null handling.
- `AllEnemies` and `RandomEnemy` cards should use group/random targeting helpers instead of `cardPlay.Target`.

## Pools and Ownership

Base game cards belong to explicit `CardPoolModel.GenerateAllCards()` lists. Repo custom cards usually use `[Pool(typeof(...))]`.

Starter decks live in `Scripts/Characters/*Character.cs` for this repo and in `${STS_SOURCE_PATH}/MegaCrit/sts2/Core/Models/Characters/` for base game characters.

Generated tokens and option cards should usually be hidden from normal generation or placed in `TokenCardPool`, following nearby samples.

## Hooks and State

Add lifecycle hooks only when the effect needs them. Common examples:

- `AfterCreated()` for one-time quest or generated-card state.
- `HasTurnEndInHandEffect` / `OnTurnEndInHand()` for Burn/Decay-style hand penalties.
- `AfterCardDrawn()` for draw-triggered status or curse effects.
- `AfterCardPlayed(...)`, `AfterCardExhausted(...)`, and component hooks for repo mechanics.
- `[SavedProperty]` for persistent state; call `AssertMutable()` in setters where current samples do.

For component cards, read [minionlib-component.md](minionlib-component.md). `ShadowverseCard` already inherits the component-aware custom card base.

## General Checklist

- Class name produces the intended model id.
- Pool attribute or pool list is correct.
- Cost, type, rarity, target, and upgrade count match the design.
- Dynamic vars cover every variable in localization.
- Selection prompts exist only when an API reads `SelectionScreenPrompt`.
- Generated-card, random, and selection behavior follows a deterministic current sample.
- YAML localization source and portrait assets match the card state surface.
