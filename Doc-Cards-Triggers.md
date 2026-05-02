# Cards: Triggers and Runtime Effects

«Runtime-эффект» - это `UCardEffect`, у которого
`RequiresRuntimeRegistration() == true`. Он не выполняется сразу при
применении карты, а **регистрируется** на постройке через
`UCardEffectHostComponent` и срабатывает каждый раз, когда на этой
постройке происходит соответствующее событие.

## `UCardEffectHostComponent`

`Public/Cards/CardEffectHostComponent.h`. `UActorComponent` на `ABuilding`.

Хранит:

- `Active_` - `TArray<FRegisteredCardEffect>`. Каждая запись:
  `SourceCard`, `EventIndex`, `Effect`, `StickyHandle`.
- `Counters_` - `TMap<FName, int32>`. Локальные счётчики (например,
  «количество выстрелов до триггера»). API:
  `GetCounter / SetCounter / IncrementCounter`. Ключ обычно строится
  через `MakeCounterKey(card, eventIndex, "shots")`.

## Триггеры - `ECardTriggerReason`

`CardTypes.h:75-89`:

| Trigger | Когда стреляет | Где диспатчится |
|---|---|---|
| `Apply` | На применение карты (Apply path). Используется самим эффектом, если ему нужен общий код Apply/Execute. | `CardSubsystem.cpp:463, 523` |
| `Revert` | На сброс истории. | `CardSubsystem.cpp:839, 857` |
| `BeforeAttackFire` | До спавна снаряда башней. | `CardEffectHostComponent.cpp:209-211` |
| `AttackFired` | После спавна снаряда. | `CardEffectHostComponent.cpp:204-207` |
| `TargetChanged` | Башня сменила цель. | `CardEffectHostComponent.cpp:214-217` |
| `HitLanded` | Снаряд нанёс урон. | `CardEffectHostComponent.cpp:361-388` |
| `KillLanded` | Снаряд добил цель. | `CardEffectHostComponent.cpp:384-387` |
| `Missed` | Снаряд промахнулся. | `CardEffectHostComponent.cpp:291-303` |
| `Landed` | Снаряд упал на землю (без цели). | `CardEffectHostComponent.cpp:305-317` |
| `Damaged` | Постройка получила урон. | `CardEffectHostComponent.cpp:252-255` |
| `Ruined` | Постройка уничтожена. | `CardEffectHostComponent.cpp:257-260` |
| `AuraTick` | По таймеру (по умолчанию каждые 0.5 сек). | `CardEffectHostComponent.cpp:352-359` |

## Подписки делегатов

```mermaid
flowchart LR
    Building[ABuilding] -->|OnBuildingDamaged<br/>OnBuildingDied| Host
    Attack[UAttackRangedComponent] -->|OnAttackFired<br/>OnBeforeAttackFire<br/>OnTargetChanged| Host
    DamageBus[FDamageEvents] -->|DamageDealt<br/>ProjectileMissed<br/>ProjectileLanded| Host
    Timer[FTimerManager] -->|AuraTick| Host
    Host[UCardEffectHostComponent] -->|DispatchInternal| Effects[Active_ effects]
```

`BindAttackDelegates / BindBuildingDelegates / BindDamageEvents /
StartAuraTimer` - точки подписки. Все они вызываются из
`BeginPlay`/`RegisterEffect` и снимаются в `EndPlay`/`UnregisterBySourceCard`.

## Жизненный цикл регистрации

1. `UCardSubsystem::ApplyCardEvent` решает, что для постройки нужен
   runtime-эффект, и зовёт `host->RegisterEffect(card, eventIndex, effect)`.
2. Хост добавляет запись в `Active_`. Если это первый зарегистрированный
   эффект, который слушает атаки/удары/ауру - лениво подписывается на
   соответствующие делегаты.
3. На каждое событие `HandleAttackFired`/`HandleDamageDealt`/...
   собирается `FCardEffectContext` с `TriggerReason`, `EventInstigator`,
   `EventLocation` и зовётся `DispatchInternal`.
4. `DispatchInternal` идёт по `Active_`:
   - Берёт `card->Events[record.EventIndex]`, чтобы получить
     `Conditions` события.
   - Если все условия `IsMet(ctx)` - зовёт `record.Effect->Execute(ctx)`.
5. Если эффект помечен `WantsTargetChangedReset() == true`, он будет
   получать `Execute` на `TargetChanged` **даже если условия не
   совпали** (полезно для сброса локальных счётчиков). Реализуется в
   `Execute` ветка `if (context.TriggerReason == TargetChanged)`.

## Как эффекту узнать, какой триггер сработал

`context.TriggerReason` плюс соответствующее условие. Типично эффект
кладут в `FCardEvent.Effects`, а в `FCardEvent.Conditions` -
`UCardCondition_OnAttackFired` (или другое подходящее) из
`CardConditionStubs.h`. Тогда хост **не позовёт** `Execute` на чужих
триггерах.

Если нужно ловить несколько триггеров одним эффектом - используй
`UCardCondition_Always` и проверяй `context.TriggerReason` сам внутри
`Execute_Implementation`.

## Сброс счётчиков

`Counters_` не чистится автоматически. Если эффект хранит «выстрелов
до взрыва», он сам должен:

- инкрементить через `IncrementCounter(MakeCounterKey(card, evt, "n"))`;
- сбрасывать на `TargetChanged` (если хочется): получая `Execute` с
  `TriggerReason==TargetChanged`, делать `SetCounter(key, 0)`.

См. пример в [[Doc-Cards-Upgrade-Examples]] → "После каждого N-го выстрела".

## Дедупликация регистраций

`RegisterEffect` **не** проверяет дубликаты. Если карта взята со
стэком 3, постройка получит 3 одинаковые записи в `Active_`, и эффект
будет срабатывать 3 раза за событие. Это часто и есть желаемое
поведение (стак = умножение). Если нет - либо ограничь стэк
(`bCanStack=false`), либо дедуплицируй в `Execute_Implementation` по
`StackCount`/`SourceCard`.
