# Cards: Architecture

## Слои

```mermaid
flowchart LR
    UI[UCardSelectionWidget<br/>UCardWidget*]
    Sub[UCardSubsystem<br/>GameInstance Subsystem]
    Pool[UCardPoolConfig]
    Rarity[UCardRarityPoolConfig*]
    Card[UCardDataAsset*]
    Effect[UCardEffect*]
    Cond[UCardCondition*]
    Resolver[FCardPoolResolver]
    Host[UCardEffectHostComponent<br/>на ABuilding]
    Vis[UCardVisualSubsystem<br/>World Subsystem]

    UI --> Sub
    Sub --> Pool --> Rarity --> Card
    Card --> Effect
    Card --> Cond
    Sub --> Resolver
    Sub --> Host
    Sub -. PlayOneShot .-> Vis
    Host -. PlayOneShot .-> Vis
```

## Ключевые классы

| Класс | Файл | Роль |
|---|---|---|
| `UCardDataAsset` | `Public/Cards/CardDataAsset.h` | Описание одной карты: текст, иконки, события, веса, синергии. |
| `UCardPoolConfig` | `Public/Cards/CardPoolConfig.h` | Конфиг пула карт уровня: список `RarityPools`, `CardsToOffer`, `CardsToSelect`, реролл. |
| `UCardRarityPoolConfig` | `Public/Cards/CardRarityPoolConfig.h` | Один тир редкости + его карты + `RarityWeight`. |
| `UCardSubsystem` | `Public/Cards/CardSubsystem.h` | `UGameInstanceSubsystem`. Точка входа: `RequestCardSelection`, `ApplySelectedCards`, история, экономика. |
| `FCardPoolResolver` | `Public/Cards/CardPoolResolver.h` | Чистая функция выбора: тиры → карты, с учётом синергий и исключений. |
| `UCardEffect` | `Public/Cards/CardEffect.h` | Базовый класс эффекта. Виртуалы `Apply` / `Revert` / `Execute` + флаги. |
| `UCardCondition` | `Public/Cards/CardCondition.h` | Базовый класс условия. Виртуал `IsMet`. |
| `UCardEffectHostComponent` | `Public/Cards/CardEffectHostComponent.h` | Компонент на постройке, хранит зарегистрированные триггерные эффекты и счётчики. |
| `UCardVisualSubsystem` | `Public/Cards/Visuals/CardVisualSubsystem.h` | Спавнит попапы и липкие иконки (`ACardFeedbackPopup`, `ACardIconStrip`). |
| `UCardWidget` | `Public/UI/Cards/CardWidget.h` | Виджет одной карты в выборе. |
| `UCardSelectionWidget` | `Public/UI/Cards/CardSelectionWidget.h` | Полноэкранный оверлей, выбор + реролл + подтверждение. |
| `UCardSelectionHUDComponent` | `Public/UI/Cards/CardSelectionHUDComponent.h` | Компонент `PlayerController`, ловит `OnCardSelectionRequired` и поднимает виджет. |

## Кто кого вызывает

```mermaid
sequenceDiagram
    participant GL as UGameLoopManager
    participant Sub as UCardSubsystem
    participant HUD as UCardSelectionHUDComponent
    participant Sel as UCardSelectionWidget
    participant Host as UCardEffectHostComponent
    participant Eff as UCardEffect

    GL->>Sub: phase = Reward
    Sub->>Sub: BuildCardChoice (FCardPoolResolver)
    Sub-->>HUD: OnCardSelectionRequired(choice)
    HUD->>Sel: ShowWithChoices(choice)
    Sel-->>Sub: ApplySelectedCards(cards)
    loop per card / per event / per building
        Sub->>Eff: Apply(ctx) — global или one-shot
        Sub->>Host: RegisterEffect(card, eventIndex, effect)
    end
    Note over Host,Eff: Дальше во время боя<br/>триггеры → DispatchInternal → Effect.Execute
```

## Жизненный цикл данных

- **`UCardSubsystem`** живёт всю сессию (`UGameInstanceSubsystem`).
- **`PoolConfig_`** ставится через `SetPoolConfig()` обычно из `MainGameMode`/уровня. При смене конфига вся история сбрасывается через `ResetCardHistory()` (см. [[Doc-Cards-Application]] → revert).
- **`AppliedCardHistory_`** (`TArray<FAppliedCardRecord>`) — какие карты и в каком стэке применены. Источник правды для синергий и баффов на новые постройки.
- **`UCardEffectHostComponent`** создаётся лениво на постройке (`EnsureEffectHost`) первый раз, когда туда регистрируется триггерный эффект.
- При `OnBuildingPlaced` сабсистема проходит по истории и проигрывает `Apply` / `RegisterEffect` снова на новую постройку (`CardSubsystem.cpp:944`).

См. подробности в [[Doc-Cards-Selection]] и [[Doc-Cards-Application]].
