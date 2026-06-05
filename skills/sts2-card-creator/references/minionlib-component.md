# MinionLib Component 扩展

这个文件只总结当前仓库 `local/MinionLib/Component` 的稳定用法。先看 `${STS_SOURCE_PATH}` 下的原版 `CardModel` 入口；如果原版源码、当前仓库代码和本文冲突，优先顺序始终是：`${STS_SOURCE_PATH}` 原版源码 > 当前仓库代码 > 本文。引用行号前先用 `rg -n` 重新定位。

## 先看这些源码

- `${STS_SOURCE_PATH}/MegaCrit/sts2/Core/Models/CardModel.cs:122`、`${STS_SOURCE_PATH}/MegaCrit/sts2/Core/Models/CardModel.cs:1028`、`${STS_SOURCE_PATH}/MegaCrit/sts2/Core/Models/CardModel.cs:1111`、`${STS_SOURCE_PATH}/MegaCrit/sts2/Core/Models/CardModel.cs:1185`、`${STS_SOURCE_PATH}/MegaCrit/sts2/Core/Models/CardModel.cs:1192`、`${STS_SOURCE_PATH}/MegaCrit/sts2/Core/Models/CardModel.cs:1196`
- `local/MinionLib/Component/ComponentsCardModel.cs`
- `local/MinionLib/Component/CardComponent.cs`
- `local/MinionLib/Component/Partials/ComponentsCardModel_Hooks.cs`
- `local/MinionLib/Component/Utils/TimingCardComponent.cs`
- `local/MinionLib/Component/Utils/Timing.g.cs`
- `Scripts/Components/Invocations/PredicateInvocation.cs:9`

## 最小用法

- 卡牌端继承 `ComponentsCardModel` / `CustomComponentsCardModel`；本仓库 `ShadowverseCard` 已经继承 `CustomComponentsCardModel`。
- 初始组件放 `CanonicalComponents`，样板看 `local/MinionLib/Example/Cards/HealSelfComponentCard.cs`。
- 运行时挂组件用 `AddComponent()`，给别的卡挂组件的样板看 `local/MinionLib/Example/Cards/GrantHealComponentCard.cs`。
- 组件类通常写成 `public sealed partial class XxxComponent : CardComponent`，数值型优先看 `local/MinionLib/Example/Components/HealOwnerComponent.cs` 和 `local/MinionLib/Example/Components/DamageBlockComponent.cs`。

## 稳定规则

- 组件列表会延迟初始化；`CanonicalComponents` 会先深拷贝再挂到卡上，见 `local/MinionLib/Component/ComponentsCardModel.cs`。
- `AddComponent<T>` 默认按同类型合并，并调用 `MergeWith()`；想保留两份同类型组件时返回 `KeepsTwo.Instance`，见 `local/MinionLib/Component/ComponentsCardModel.cs` 和 `local/MinionLib/Component/Interfaces/ICardComponent.cs`。
- 组件卡不要再覆写原版 `OnPlay(...)` / `OnUpgrade()`，改覆写带 `ComponentContext` 的版本；老签名在 `ComponentsCardModel` 上已经 sealed，见 `local/MinionLib/Component/Partials/ComponentsCardModel_Hooks.cs`。
- `[ComponentState]` 表示要存档；`[ComponentState<TDynamicVar>]` 表示还要生成组件 DynamicVar。要让运行时改值能同步到已创建的 `DynamicVars`，这类属性最好写成 `public partial ...`。这是从 `ComponentStatePropertyGenerator` 和 `DynamicVarSourceGenerator` 推出来的稳定规则，见 `local/MinionLib/MinionLib.Generators/ComponentStatePropertyGenerator.cs` 和 `local/MinionLib/MinionLib.Generators/DynamicVarSourceGenerator.cs`。
- 组件前后缀文案默认读 `cards.<ComponentId>.prefix/postfix`。本仓库源文件写在 `Tools/localization/zhs/components.yaml`，发布时会生成到 `shadowversebydmod/localization/zhs/cards.json` 的 `shadowversebydmod.*` 键。改组件类名或命名空间，会同时影响存档反序列化和本地化键，见 `local/MinionLib/MinionLib.Generators/CardComponentRegisterSourceGenerator.cs`。
- 卡牌描述会自动注入 `{CompPre}` / `{CompPost}`，不用手动在每张卡都补 token，见 `local/MinionLib/Component/Patches/ComponentDescriptionRawCachePatch.cs`。

## 常用模式

- 单数值可叠层组件：先看 `local/MinionLib/Component/Utils/AmountCardComponent.cs`。
- 同一逻辑挂多个时点：先看 `local/MinionLib/Component/Utils/TimingCardComponent.cs` 和 `local/MinionLib/Component/Utils/Timing.g.cs`。
- 组件里要调用外部判定：先看 `[ComponentDelegate]` + `DelegateRegistry`，样板是 `Scripts/Components/Invocations/PredicateInvocation.cs` 和 `local/MinionLib/Example/Cards/TestComponentsCard.cs`。

## 易错点

- `ShadowverseCard` 子类本来就能挂组件，不需要再换基类。
- 同类型组件默认会合并；如果你以为 `AddComponent(new XxxComponent())` 会简单追加，通常会写错。
- 组件状态只负责“卡上挂了什么”和“组件属性值是什么”；真正战斗效果仍然应该走 `CreatureCmd` / `CardCmd` 这类命令。
- 组件类最好始终写成 `sealed partial`，避免自动注册和生成器问题。
