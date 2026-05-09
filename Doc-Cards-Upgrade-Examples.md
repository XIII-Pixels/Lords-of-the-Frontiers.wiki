# Doc - Cards: Upgrade Application Examples

Готовые рецепты «как собрать вот такое улучшение». Все примеры - это
существующие классы из `Public/Cards/CardEffects/`. Названия классов
ниже - кликабельны (укажи путь в IDE).

## 1. Перманентный бафф к параметру башни (+10 к dmg)

**Эффект:** `UCardEffect_StatModifier`.

```mermaid
flowchart LR
    Card[Карта] --> Event[FCardEvent<br/>TargetFilter=Defensive Towers]
    Event --> Cond[UCardCondition_Always]
    Event --> Eff[UCardEffect_StatModifier<br/>StatName=Damage<br/>Delta=+10]
```

В Data Asset эффекта:
- `StatName = "Damage"` (выбирается из выпадающего списка через
  `GetModifiableStatNames`; туда попадают только поля `FEntityStats`
  с метой `[CardModifiable]`).
- `Delta = 10`.

В Data Asset карты:
- `Events[0].TargetFilter.BuildingType = Defensive (Towers)`.
- `Events[0].Conditions = [ UCardCondition_Always ]`.
- `Events[0].Effects = [ DA_Effect_PlusDamage ]`.

Что происходит:
- `Apply` для каждой башни прибавляет `+10` к `EntityStats.Damage`.
- `Revert` снимает `-10` при сбросе истории.
- При взятии повторно (стэк 2) добавляет ещё `+10` каждой башне.
- Новая башня, поставленная позже, получает `+10` через
  `OnBuildingPlaced` (см. [[Doc-Cards-Application]]).

## 2. Глобальная экономика (+5 к производству золота)

**Эффект:** `UCardEffect_GlobalEconomy` или
`UCardEffect_ModifyProduction`.

`IsGlobalEffect = true`, поэтому событие выполняется **один раз без
постройки**, и `Subsystem->AddEconomyProductionBonus(Gold, +5)`.

```mermaid
flowchart LR
    Card --> Event[FCardEvent]
    Event --> Eff[UCardEffect_GlobalEconomy<br/>Target=Gold, Delta=+5<br/>IsGlobalEffect=true]
    Eff --> Sub[UCardSubsystem<br/>EconomyBonuses_]
    Sub --> UI[OnEconomyBonusesChanged → HUD]
```

В сабсистеме это меняет `EconomyBonuses_`, дёргает
`OnEconomyBonusesChanged`. Производство потом учитывается в
`UResourceManager` через `GetProductionBonus(target)`.

## 3. On-Hit AoE - «при попадании, маленький взрыв»

**Эффект:** `UCardEffect_AoEExplosion` (`RequiresRuntimeRegistration=true`).

```mermaid
flowchart LR
    Reg[Apply path:<br/>host.RegisterEffect] --> Active
    Hit[Снаряд попал → HandleDamageDealt] --> Disp[DispatchTrigger HitLanded]
    Disp --> Cond{Conditions OK?}
    Cond -->|нет| Stop[пропуск]
    Cond -->|да| Exec[Effect.Execute<br/>спавнит explosion в EventLocation]
```

Карта:
- `Events[0].TargetFilter.BuildingType = Defensive (Towers)` или
  `Specific Classes`.
- `Events[0].Conditions = [ UCardCondition_OnHitLanded ]` - иначе
  эффект будет отрабатывать на любых триггерах.
- `Events[0].Effects = [ DA_Effect_AoEOnHit ]`.

В эффекте:
- `Radius`, `Damage`, `EffectClass` - параметры взрыва.
- `Apply_Implementation` пустой.
- `Execute_Implementation` спавнит AoE-актора в `context.EventLocation`.

Если хочется визуал - заполнить `VisualConfig` на эффекте.

## 4. После каждого N-го выстрела - мощный шот

**Эффект:** `UCardEffect_StackingPrimeDamageBonus` (`RequiresRuntimeRegistration=true`).

```mermaid
sequenceDiagram
    participant Tower
    participant Host as UCardEffectHostComponent
    participant Eff as UCardEffect

    Tower->>Host: HandleAttackFired
    Host->>Eff: Execute(ctx, AttackFired)
    Eff->>Host: IncrementCounter("shots")
    Eff-->>Eff: shots % N == 0 → set "primed"
    Tower->>Host: HandleBeforeAttackFire (следующий)
    Host->>Eff: Execute(ctx, BeforeAttackFire)
    Eff-->>Tower: применить +damage если "primed", сбросить
```

Ключевая идея - счётчики `Counters_` на хосте + флаг «primed» в
самом эффекте.

Карта:
- `Events[0].Conditions = [ UCardCondition_Always ]` (иначе
  фильтрует всё). Логику триггеров эффект разруливает сам через
  `context.TriggerReason`.

## 5. Аура - ускоряет соседей

**Эффект:** `UCardEffect_RuinAura` или `UCardEffect_AuraStacker`
(`RequiresRuntimeRegistration=true`).

Карта:
- `Events[0].Conditions = [ UCardCondition_OnAuraTick ]`.
- `Events[0].Effects = [ DA_Effect_AuraSpeedBoost ]`.

`UCardEffectHostComponent::StartAuraTimer` стартует таймер при первом
ауру-эффекте, тикает раз в `AuraTickIntervalSeconds_` (0.5 по
умолчанию). На каждый тик стреляет `AuraTick` - эффект ищет соседей
через `OverlapMultiByChannel` и применяет временный модификатор.

## 6. Лечение соседних стен на смерть

**Эффект:** `UCardEffect_HealNeighborWalls`.

Карта:
- `Events[0].TargetFilter.BuildingType = Additive (Walls/...)`.
- `Events[0].StateFilter = Dead` или `Any` - зависит от того, что
  считается «триггером смерти».
- `Events[0].Conditions = [ UCardCondition_OnRuined ]`.
- `Events[0].Effects = [ DA_Effect_HealNeighborWalls ]`.

В `Execute` эффект через `EffectHost->GetOwner()` берёт постройку,
ищет соседние стены, дёргает `b->Heal(amount)`.

## 7. Условный бонус - «когда HP базы < 50%»

**Эффект:** `UCardEffect_ConditionalStatBonus` или связка
`UCardEffect_StatModifier` + `UCardCondition_OwnerLowHP`.

Карта:
- `Events[0].TargetFilter.BuildingType = Main Base` (или конкретные
  башни).
- `Events[0].Conditions = [ UCardCondition_OwnerLowHP{Threshold=0.5} ]`.
- `Events[0].Effects = [ DA_Effect_BigDamage ]`.

> Если эффект - `UCardEffect_StatModifier` (one-shot), условие будет
> проверено в момент применения карты, и эффект применится **только
> если на тот момент HP < 50%**. Это редко то, что нужно. Для
> «работает, пока HP < 50%» - заведи runtime-эффект, который слушает
> `Damaged` / `AuraTick` и применяет/снимает бонус сам.

## Шпаргалка «какой эффект под какой паттерн»

| Хочу | Эффект | RequiresRuntime | IsGlobal |
|---|---|---|---|
| +N к стату построек | `UCardEffect_StatModifier` | false | false |
| +N к экономике | `UCardEffect_GlobalEconomy` / `_ModifyProduction` | false | true |
| Снижение mainenance | `UCardEffect_ModifyMaintenance` | false | true |
| Доп. снаряды | `UCardEffect_SpawnExtraProjectile` | true | false |
| Шрапнель на удар | `UCardEffect_SpawnShrapnel` | true | false |
| AoE-взрыв на удар/промах | `UCardEffect_AoEExplosion` | true | false |
| Аура | `UCardEffect_RuinAura` / `_AuraStacker` | true | false |
| Накопляющийся бафф | `UCardEffect_StackingBuff` / `_StackingPrimeDamageBonus` | true | false |
| Один мощный следующий шот | `UCardEffect_PrimeNextShotDamageBonus` | true | false |
| Отражение урона | `UCardEffect_DamageReflect` | true | false |
| Лечение соседей | `UCardEffect_HealNeighborWalls` | true | false |
| Цель / приоритет | `UCardEffect_SetTargetPriority` | false | false |
| Статус (burn/slow) | `UCardEffect_ApplyStatus` / `_ApplyStatusToAttacker` | true | false |
| Условный стат | `UCardEffect_ConditionalStatBonus` | true | false |
| Стат раз за событие | `UCardEffect_OneShotStatModifier` | true | false |
