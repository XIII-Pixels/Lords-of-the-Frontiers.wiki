# Cards: Selection

Путь «GameLoop → выбор карт игроком → подтверждение».

```mermaid
sequenceDiagram
    participant GL as UGameLoopManager
    participant Sub as UCardSubsystem
    participant Res as FCardPoolResolver
    participant HUD as UCardSelectionHUDComponent
    participant Sel as UCardSelectionWidget
    participant P as Player

    GL->>Sub: phase = Reward
    Sub->>Sub: ClearCurrentSelectionExclusions()
    Sub->>Res: Resolve(buckets, history, ...)
    Res-->>Sub: AvailableCards
    Sub-->>HUD: OnCardSelectionRequired(choice)
    HUD->>Sel: ShowWithChoices(choice)
    P->>Sel: клик по карте
    P->>Sel: Reroll (опционально)
    Sel->>Sub: TryRerollCardChoice → новая выборка
    P->>Sel: Confirm
    Sel->>Sub: ApplySelectedCards(cards)
    Sub-->>GL: NotifyGameLoopToProceed
```

## 1. Запрос выбора

`UCardSubsystem::RequestCardSelection(waveNumber)` (`CardSubsystem.cpp:94`):

1. Если `PoolConfig_` не задан - логируем и сразу вызываем
   `NotifyGameLoopToProceed()` (без выбора).
2. `ClearCurrentSelectionExclusions()` - очищаем «уже показанные карты»
   от прошлой сессии выбора.
3. `BuildCardChoice(waveNumber, outChoice)` - строим предложение.
4. Бродкастим `OnCardSelectionRequired` с `FCardChoice`.

`RequestCardSelection` дёргается из `BindToGameLoop()` /
`HandlePhaseChanged` (`CardSubsystem.cpp:1071+`), когда
`UGameLoopManager` входит в фазу карт-селекта.

## 2. Сбор предложения - `BuildCardChoice`

`CardSubsystem.cpp:122`:

1. Если `bDebugShowAllCards` - просто берём первые `CardsToOffer` карт
   из всех пулов без весов. Удобно для тестов виджета.
2. Иначе строим `TArray<FCardRarityBucket>`: на каждый
   `UCardRarityPoolConfig`, у которого `RarityWeight > 0` и есть хотя бы
   одна **разблокированная** карта (`IsCardUnlocked`), кладём бакет с
   `Rarity`, `RarityWeight`, `Cards`.
3. Готовим `seenForWeightReduction` из `CurrentSelectionExcluded_` -
   карты, уже показанные в текущей сессии (включая прошлые рероллы).
4. Зовём `FCardPoolResolver::Resolve(...)`. Алгоритм:
   - Для каждого слота: выбираем тир с весом `RarityWeight`
     (с лимитом `MaxCardsPerRarityInOffering` карт от тира).
   - Внутри тира выбираем карту с весом
     `BaseWeight × Π(WeightMultipliers) × Π(CategoryMultipliers) ×
     Π(TagMultipliers, по count капнутый MaxStacksForWeightInfluence)`.
   - Карты в `seenForWeightReduction` дополнительно умножаются на
     `RerollSeenWeightMultiplier` (по умолчанию `0.05`).
   - Карты из `ExcludedCards` чьих-то применённых карт - выбрасываются
     совсем.
   Подробности формулы - в [[Doc-Cards-Weights]].
5. Каждая выбранная карта добавляется в
   `CurrentSelectionExcluded_` (чтобы реролл не показал её снова с
   нормальным весом).

Возвращается `FCardChoice { AvailableCards, CardsToSelect, WaveNumber }`.

## 3. Реакция UI

`UCardSelectionHUDComponent` подписан на `OnCardSelectionRequired`,
создаёт/показывает `WBP_CardSelectionWidget`, тот вызывает
`ShowWithChoices(choice)` (`CardSelectionWidget.cpp:53`).

`UCardSelectionWidget`:

- Создаёт `UCardWidget`-ов через `CardWidgetClass` или
  `RarityCardWidgetClasses` (per-rarity override, см.
  `CardSelectionWidget.cpp:161`).
- `SetCardData(cardData)` - виджет читает иконки/текст с самой карты
  (см. [[Doc-Cards-Widget]]).
- Хендлит клик: повторное нажатие на выделенную карту снимает выбор
  (`CardSelectionWidget.cpp::HandleCardClicked`).

## 4. Реролл

`CardSelectionWidget::HandleRerollClicked` →
`UCardSubsystem::TryRerollCardChoice(wave, rerollIndex, outChoice)`
(`CardSubsystem.cpp:267`):

1. Проверяем `IsRerollEnabled()` (флаг в `UCardPoolConfig::bAllowReroll`).
2. Проверяем лимит `MaxRerollsPerSelection`.
3. Считаем стоимость: `RerollBaseCost + rerollIndex * RerollCostIncrement`.
4. Через `UResourceManager` проверяем баланс ресурса
   (`UCardPoolConfig::RerollResource`) и списываем его.
5. Заново строим `BuildCardChoice` - но теперь
   `CurrentSelectionExcluded_` уже не пуст, поэтому ранее показанные
   карты идут с уменьшенным весом.

Если успешно - UI `ClearCardWidgets` + `CreateCardWidgets` с новым
списком, обновляются Confirm/Reroll.

## 5. Подтверждение выбора

`CardSelectionWidget::HandleConfirmClicked`
(`CardSelectionWidget.cpp:295`):

1. Проверка `CanConfirm()` (количество выбранных >= `CardsToSelect`).
2. `GetSelectedCards()` собирает массив `UCardDataAsset*`.
3. Если `bAutoApplyCards` - `UCardSubsystem::ApplySelectedCards(cards)`.
4. Бродкаст `OnSelectionComplete`.
5. `Hide()` - снимает виджет, восстанавливает Game+UI input mode.

После `ApplySelectedCards` `CurrentSelectionExcluded_` чистится
(`CardSubsystem.cpp:358`), и сабсистема дёргает
`NotifyGameLoopToProceed()` - `GameLoopManager` идёт в следующую фазу.

Подробности применения - [[Doc-Cards-Application]].
