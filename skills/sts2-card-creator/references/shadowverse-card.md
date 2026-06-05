# ShadowverseCard Extension

This file summarizes repo-specific contracts. Re-open current files before citing line numbers.

## Current Entry Points

- `Scripts/Cards/CardInterface/ShadowverseCard.cs`
- `Scripts/Cards/CardInterface/SkyBoundVariable.cs`
- `Scripts/Cards/CardInterface/SuperSkyBoundVariable.cs`
- `Scripts/Cards/CardInterface/ExhaustiveVariable.cs`
- `Scripts/Cards/CardKeywords/ShadowverseByd.cs`
- `Scripts/Cards/CardPool/`
- `Scripts/Components/`
- `Tools/localization/zhs/cards.yaml`
- `Tools/localization/zhs/card_keywords.yaml`
- `Tools/localization/zhs/static_hover_tips.yaml`
- `Tools/localization/zhs/components.yaml`

## Base Contract

`ShadowverseCard` extends `CustomComponentsCardModel`, so card effects should use component-aware overrides:

```csharp
protected override async Task OnPlay(
    PlayerChoiceContext choiceContext,
    CardPlay cardPlay,
    ComponentContext componentContext)
```

and, when needed:

```csharp
protected override void OnUpgrade(ComponentContext componentContext)
```

Plain `OnPlay(PlayerChoiceContext, CardPlay)` and `OnUpgrade()` are sealed upstream by the component card base for these cards.

## Pools

Repo cards normally need a `using BaseLib.Utils;` import and a pool attribute:

```csharp
[Pool(typeof(RunecraftCardPool))]
public class MyCard : ShadowverseCard
```

Use the pool matching the card's role:

- `RunecraftCardPool`, `PortalcraftCardPool`, `AbysscraftCardPool` for character cards.
- `TokenCardPool` for generated tokens and option cards that should not appear as normal rewards.
- `ColorlessCardPool` for neutral reward cards.
- `CurseCardPool` or `StatusCardPool` for curse/status behavior.

## Localization

Edit YAML, not generated JSON:

- Cards: `Tools/localization/zhs/cards.yaml`
- Keywords: `Tools/localization/zhs/card_keywords.yaml`
- Race/static hover tips: `Tools/localization/zhs/static_hover_tips.yaml`
- Component prefixes/postfixes/prompts: `Tools/localization/zhs/components.yaml`

The converter maps YAML model names to generated JSON keys prefixed with `SHADOWVERSEBYDMOD-`. In source YAML, card keys look like:

```yaml
MyCard:
  title: ...
  description: ...
  selectionScreenPrompt: ...
```

Use `selectionScreenPrompt` only when the implementation reads `SelectionScreenPrompt`; choose-card screens that pass their own prompt do not need this card key.

## Abilities vs Keywords

`Abilities` and `CanonicalKeywords` are not the same system.

- `Abilities` controls `ShadowverseCard` or component behavior.
- `CanonicalKeywords` controls display and keyword hover tips.
- Many custom keywords in `ShadowverseByd` are display-only unless a component, helper, or hook implements behavior.

Add both only when the card needs both recognition and display. For example, Spellboost cards usually need:

```csharp
public override IReadOnlyList<string> Abilities => [CardAbility.Spellboost];
public override IEnumerable<CardKeyword> CanonicalKeywords => [ShadowverseByd.Spellboost];
protected override IEnumerable<DynamicVar> CanonicalVars => [new IntVar(SpellboostVar, 0)];
```

## Spellboost

`CardAbility.Spellboost` uses `SpellboostVar` (`"SpellboostCount"`) from `ShadowverseCard`.

Automatic behavior in `AfterCardPlayed(...)`:

- When this card is played, `SpellboostVar` is reset to `0`.
- When another same-owner Skill is played while this card is in hand, `Spellboosted(1)` is called.
- `YuniLittleSagePower` suppresses the normal spellboost increment path.

When overriding `Spellboosted(int count)`, call `await base.Spellboosted(count)` unless deliberately replacing the base counter/VFX behavior.

## Skybound and Super Skybound

Use the current dynamic variable classes:

- `new SkyBoundVariable(count, false)` for Skybound Art.
- `new SkyBoundVariable(count, true)` for Union Burst style countdowns.
- `new SuperSkyBoundVariable(count)` for Super Skybound Art.

Check readiness with:

- `DynamicVars[SkyBoundVariable.Key]`
- `DynamicVars[SkyBoundVariable.Key2]`
- `DynamicVars[SuperSkyBoundVariable.Key]`

`CardAbility.SkyboundArt` and `CardAbility.SuperSkyboundArt` make `MaxUpgradeLevel` high and cause the base class to decrement the corresponding counters through `SkyboundArt()` / `SkyboundArted(...)`.

Do not use old names such as `SkyboundArtVar` or `SuperSkyboundArtVar`; those are not current repo contracts.

## Super Evolve and Portraits

`SuperEvolve()` upgrades the card when it is upgradable, sets `IsSuperEvolved`, and calls `OnSuperEvolve()`. It does not automatically undo normal upgrade effects.

Use `OnSuperEvolve()` and `OnRemoveSuperEvolved()` only for the extra super-evolve delta. If the card simply unlocks Skybound thresholds, setting the relevant dynamic vars to `0` in `OnSuperEvolve()` is a common pattern.

Descriptions automatically receive:

- `IfSuperEvolved`
- `IfExhaustive`

Portraits follow `Pool.Title` and `Id.Entry`. `HasUpgradedPortrait` defaults to true only for attacks. Override it for skills/powers that have `_UPGRADED` art. If a card can super evolve but intentionally reuses normal art, override `PortraitPath` following a current special-case sample.

## Races and Hover Tips

Race constants live in `CardRace`. `Races` are converted into one combined static hover tip through `RaceHoverTips`.

When adding a race:

- Add or reuse a `CardRace` constant.
- Add source localization in `Tools/localization/zhs/static_hover_tips.yaml`.
- Keep any card text that references the race in `cards.yaml`; race hover tips do not automatically edit card descriptions.

Use `BaseHoverTips` for extra tips on `ShadowverseCard` so race tips are preserved. Avoid overriding the lower-level `ExtraHoverTips` path unless the current source specifically requires it.

## Component-Driven Mechanics

Several Shadowverse mechanics are implemented through components or helpers, not only keywords:

- Mode: `Scripts/Components/Modes/` and cards that call `UseMode(...)`.
- Accelerate: `Scripts/Components/Accelerates/`, `IAcceleratable`, and `IAccelerateTextProvider`.
- Enhance: `Scripts/Components/Enhances/` and `OnEnhanced(...)`.
- Fusion: `Scripts/Components/Fusion/`.
- Reanimate: `Scripts/GlobalStates/ReanimateProgress.cs`.
- Encroach: `Scripts/Cards/CardInterface/EncroachSupport.cs` and related powers/patches.

Before adding one of these keywords, inspect the nearest card that already uses the mechanic and copy its component, dynamic var, localization, and hook shape.

## Selection and Multiplayer

Selection APIs differ:

- APIs built from `source.SelectionScreenPrompt` require the card YAML `selectionScreenPrompt`.
- `FromChooseACardScreen(...)` takes explicit options and does not read the source card prompt.
- Some repo helpers reserve/sync choices for multiplayer; copy those patterns for local choice, random options, or UI selection.

For random choices, use the existing run/combat RNG pattern from nearby samples. Avoid client-local randomness or unordered collection iteration when the result changes combat state.

## Easy Mistakes

- Missing `[Pool(typeof(...))]` on a custom card.
- Editing generated JSON instead of YAML source.
- Adding only `Abilities` and forgetting display keywords, or adding only keywords and expecting behavior.
- Forgetting `IntVar(SpellboostVar, 0)` on Spellboost cards.
- Using obsolete Skybound variable names instead of `SkyBoundVariable` / `SuperSkyBoundVariable`.
- Overriding `AfterCardPlayed(...)` without calling `base`.
- Replacing `BaseHoverTips` behavior in a way that drops race hover tips.
- Adding `SelectionScreenPrompt` text for an API that never reads it, or omitting it for an API that does.
