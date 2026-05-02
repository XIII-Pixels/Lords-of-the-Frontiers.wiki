# Cards: Application

Что происходит после того, как игрок нажал **Confirm** на карт-селекте.

## Высокоуровневая схема

```mermaid
flowchart TD
    H[CardSelectionWidget::HandleConfirmClicked] --> A[UCardSubsystem::ApplySelectedCards]
    A --> Loop{Для каждой выбранной карты}
    Loop --> SC[ApplySingleCardOnce]
    SC --> Stack[обновить stack count<br/>в AppliedCardHistory_]
    SC --> Events{Для каждого FCardEvent карты}
    Events --> Split{В событии есть<br/>глобальный эффект?}
    Split -->|да| G[ApplyCardEvent: global path<br/>ctx.Building = nullptr<br/>EvaluateConditions → effect.Apply]
    Split -->|есть per-building| B[ApplyCardEvent: per-building loop]
    B --> Filter{event.MatchesBuilding?}
    Filter -->|нет| Skip[пропустить постройку]
    Filter -->|да| Per{effect.RequiresRuntimeRegistration?}
    Per -->|true| Reg[host.RegisterEffect]
    Per -->|false| One[effect.Apply<br/>+ visuals.PlayOneShot]
    A --> Notify[NotifyGameLoopToProceed]
```

Файлы: `CardSubsystem.cpp:329-538`.

## Шаг 1. `ApplySelectedCards`

`CardSubsystem.cpp:329`:

1. Клампит число применяемых карт до `PoolConfig_->CardsToSelect`.
2. Один раз собирает `cachedBuildings = GetAllBuildings()` через
   `TActorIterator<ABuilding>`. Дальше эти же постройки переиспользуются
   для всех применений (производительность).
3. Для каждой карты - `ApplySingleCardOnce(card, wave, buildings)`.
4. `ClearCurrentSelectionExclusions()`.
5. Бродкаст `OnCardsApplied(appliedList)`.
6. `NotifyGameLoopToProceed()` - `UGameLoopManager` идёт в `Building`.

## Шаг 2. `ApplySingleCardOnce`

`CardSubsystem.cpp:382`:

1. Проверка `bCanStack`: если карта **уже** есть в `AppliedCardHistory_`
   и `bCanStack=false` - выходим.
2. Обновляем стек:
   - если карта уже есть в истории, `record.StackCount++`;
   - иначе добавляем `FAppliedCardRecord(card, wave)` со `StackCount=1`.
3. Добавляем в `AcquisitionLog_` (поле для ивент-лога / SessionLogger).
4. **Для каждого `FCardEvent` карты** дёргаем `ApplyCardEvent(...)`.

> Обнови, что **stack count в контексте** для текущего применения -
> это новый счётчик после инкремента (`newStackCount`), а не старый.
> Эффекты получают `context.StackCount` равный текущему значению.

## Шаг 3. `ApplyCardEvent`

`CardSubsystem.cpp:431`:

Делит эффекты события на две группы:

- **Global**: `effect->IsGlobalEffect() == true`.
- **Per-building**: остальное.

### Global path (`CardSubsystem.cpp:454-468`)

1. Создаём `FCardEffectContext` с `Building = nullptr`.
2. `EvaluateConditions(event, ctx)` - все условия события должны
   вернуть `true`. Если нет - пропускаем глобальный блок целиком.
3. Для каждого глобального `effect` зовём `effect->Apply(ctx)`.
4. Бродкаст `OnEconomyBonusesChanged(EconomyBonuses_)` - UI обновляет
   полоски ресурсов.

> **Ключевое:** глобальные эффекты выполняются **один раз на стек**, не
> на постройку. Типичный пример - `UCardEffect_GlobalEconomy`
> (`CardEffect_GlobalEconomy.cpp`), который дёргает
> `Subsystem->AddEconomyProductionBonus(...)`.

### Per-building path (`CardSubsystem.cpp:470-537`)

1. Заранее считаем, есть ли в событии хотя бы один **one-shot**
   (per-building, не runtime). Это нужно, чтобы вызвать
   `EvaluateConditions` ровно один раз на постройку, а не на каждый
   эффект.
2. Идём по `cachedBuildings`. Для каждой постройки:
   - `event.MatchesBuilding(building)` - фильтр по `EBuildingType`,
     `SpecificBuildingClasses`, `DefensiveTowerTypes`,
     `ETargetStateFilter`. Реализация - `CardTypes.cpp`,
     `FBuildingTargetFilter::MatchesBuilding`.
   - Создаём `FCardEffectContext` с `Building = building`,
     `EffectHost = building->FindComponentByClass<UCardEffectHostComponent>()`.
   - Если есть one-shot эффекты, считаем `bOneShotPassesConditions =
     EvaluateConditions(event, ctx)`.
   - Идём по эффектам:
     - `effect->RequiresRuntimeRegistration() == true` →
       `EnsureEffectHost(building)->RegisterEffect(card, eventIndex, effect)`.
       Хост сам подвяжется к нужным делегатам и будет триггериться в
       бою. См. [[Doc-Cards-Triggers]].
     - Иначе - это **one-shot** перманентный эффект. Если условия
       прошли, зовём `effect->Apply(ctx)` и просим
       `UCardVisualSubsystem::PlayOneShot(...)` отрисовать визуал.

```mermaid
flowchart TD
    Eff{Эффект}
    Eff -->|IsGlobalEffect=true| GA[Apply ctx с Building=nullptr]
    Eff -->|RequiresRuntimeRegistration=true| Reg[Host.RegisterEffect<br/>срабатывает на триггерах в бою]
    Eff -->|оба false| OS[Apply ctx с Building=...<br/>один раз - перманентное изменение]
```

## `FCardEffectContext` - что внутри

`CardTypes.h:174`:

| Поле | Что значит |
|---|---|
| `SourceCard` | Карта-источник. |
| `Building` | Целевая постройка или `nullptr` для глобальных. |
| `EventIndex` | Индекс `FCardEvent` внутри `card->Events`. |
| `WaveNumber` | На какой волне применяется. |
| `StackCount` | Сколько раз уже применялась эта карта (включая текущее). |
| `EffectHost` | `UCardEffectHostComponent` постройки (если есть). |
| `Subsystem` | Слабый указатель на `UCardSubsystem`. |
| `TriggerReason` | Только в runtime (`Execute`): какой триггер сработал. |
| `EventInstigator`, `EventLocation`, `bHasEventLocation` | Доп. данные триггера (атакующий / координата). |
| `ActionMagnitude` | Магнитуда события (например, нанесённый урон). |

## Поведение на стэк (повторное взятие)

Каждое следующее применение увеличивает `StackCount`. Что делать с
этим - решает сам эффект:

- `UCardEffect_StatModifier` - **просто прибавляет `Delta` ещё раз**,
  потому что `Apply` дёргается каждый раз заново.
- `UCardEffect_GlobalEconomy` - то же самое: `+N` ещё раз.
- `UCardEffect_StackingBuff` - внутри себя смотрит `StackCount` и
  пересчитывает бонус.
- Runtime-эффекты (`RequiresRuntimeRegistration=true`) регистрируются
  **повторно** на той же постройке. Это полезно, если эффект работает
  как «сколько раз зарегистрирован, столько раз срабатывает на тик».
  Если поведение не нужно - добавь дедуп внутри `RegisterEffect`-коллера
  или используй `bCanStack=false` на карте.

## Применение на постройку, размещённую **после** взятия карты

`UCardSubsystem::OnBuildingPlaced(building)` (`CardSubsystem.cpp:944`):

Когда `BuildManager` ставит новую постройку, он зовёт
`OnBuildingPlaced(building)`, и сабсистема прогоняет всю историю по
этой постройке как будто карта применялась только что - соблюдая
`StackCount`. Для каждого события:

- runtime-эффекты регистрируются на её хосте;
- one-shot эффекты, у которых условия прошли, зовут `Apply(ctx)`.

Это значит: **новая башня сразу получает все ранее взятые баффы**.

## Сброс - `ResetCardHistory`

`CardSubsystem.cpp:766`:

1. Идёт по `AppliedCardHistory_` в обратном порядке и зовёт
   `RevertAppliedRecord(record)`.
2. `RevertAppliedRecord` для каждого стэка и каждого события вызывает
   `effect->Revert(ctx)` (для глобальных и per-building эффектов).
   Это тот самый момент, где важно, чтобы у эффекта `Revert` отменял то,
   что сделал `Apply`. См. [[Doc-Cards-Creating-Effects]].
3. Зовёт `host->ClearAll()` на всех постройках - снимает регистрации
   runtime-эффектов и отвязывает делегаты.
4. `EconomyBonuses_.Reset()` + бродкаст `OnEconomyBonusesChanged`.

`SetPoolConfig` дёргает `ResetCardHistory` сам, если конфиг меняется
посреди матча (`CardSubsystem.cpp:62`).
