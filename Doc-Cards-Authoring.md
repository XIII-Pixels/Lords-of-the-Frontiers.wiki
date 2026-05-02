# Cards: Authoring

Создание новой карты - это всегда **только данные** (Data Assets), без C++.
Если нужного эффекта или условия нет - сначала добавь их
([[Doc-Cards-Creating-Effects]], [[Doc-Cards-Creating-Conditions]]) и
только потом описывай карту.

## 1. Создать `UCardDataAsset`

`Content Browser → Add → Miscellaneous → Data Asset → CardDataAsset`.
Назови `DA_Card_<Name>`.

### Identity

- `CardID` (`FName`) - уникальный ID. Используется в дебаг-командах и в
  `IsDataValid`. Обязательно.

### Display

- `CardName` (`FText`) - отображается на виджете.
- `Description` (`FText`, MultiLine) - описание. Если пусто, виджет
  соберёт текст из эффектов через `BuildDescription()`
  (`CardDataAsset.cpp:34`).
- `BuildingIcon` (`UTexture2D`) - иконка «Постройка» на виджете.
- `FeatureIcon` (`UTexture2D`) - иконка «Особенность» на виджете.
- `Rarity` (`ECardRarity`) - Common / Uncommon / Rare / Epic / Legendary.
- `Category` (`ECardCategory`) - Offensive / Defensive / Economy /
  Utility / Special. Влияет на синергии.
- `Tags` (`TArray<FName>`) - свободные теги для тэговых синергий
  (см. [[Doc-Cards-Weights]]).

### Selection

- `BaseWeight` - стартовый вес. По умолчанию 100.
- `bCanStack` - можно ли брать карту повторно.
- `bUnlockedByDefault` / `UnlockedBy` - гейтинг (карта недоступна, пока
  не взята одна из карт в `UnlockedBy`).

### Selection|Influence (синергии)

- `WeightMultipliers_Up` / `_Down`, `CategoryWeightMultipliers_Up` / `_Down`,
  `TagWeightMultipliers_Up` / `_Down`, `ExcludedCards`. Подробно - в
  [[Doc-Cards-Weights]] и `Guide/CardWeights.md`.

### Events

`Events` - массив `FCardEvent`. Здесь и живёт «что делает карта».

Каждый `FCardEvent` содержит:

| Поле | Что задаёт |
|---|---|
| `TargetFilter` (`FBuildingTargetFilter`) | Какие постройки затрагивает событие: `Any`, `Defensive (Towers)`, `Resource Generators`, `Additive (Walls/...)` , `Main Base`, `Specific Classes`. Для `Specific` указываешь `SpecificBuildingClasses`; для `Defensive` - фильтр по `EDefensiveTowerType`. |
| `StateFilter` (`ETargetStateFilter`) | `Alive`, `Dead`, `Any` - учитывать только живые/руины/любые. |
| `Conditions` (`TArray<UCardCondition*>`) | **И-условия**: все должны быть выполнены, иначе эффекты события не сработают. |
| `Effects` (`TArray<UCardEffect*>`) | Сами эффекты. Внутри одного события могут быть и one-shot, и runtime-эффекты - сабсистема разберёт сама. |

> **Важно:** глобальный эффект (`IsGlobalEffect=true`) и per-building
> эффект внутри одного события обрабатываются независимо. Глобальный
> исполнится один раз с `Building=nullptr`. Per-building - для каждой
> подходящей постройки. Условия проверяются для соответствующего
> контекста.

## 2. Положить карту в пул

Открой нужный `UCardRarityPoolConfig` (`DA_RarityPool_Common` и т. д.) -
добавь карту в `Cards`. Если такого пула ещё нет, создай через
`Add → Data Asset → CardRarityPoolConfig`, выстави `Rarity` и
`RarityWeight`, и пропиши его в `UCardPoolConfig::RarityPools` карты.

## 3. (Опционально) добавить карту в стартовые

Если карта должна выдаваться без выбора при старте уровня - положи её
в `UCardPoolConfig::StartingCards`. `SetPoolConfig` дёрнет
`ApplySingleCard(card, 0)` для каждой стартовой
(`CardSubsystem.cpp:83`).

## 4. Проверка

- Сохрани все ассеты.
- Запусти `Window → Data Validation → Validate ...` - `UCardDataAsset`,
  `UCardPoolConfig`, `UCardRarityPoolConfig` имеют свой
  `IsDataValid()`, который ругается на пустой `CardID`,
  ноль-`BaseWeight`, дублирующиеся `CardID` и т. п.
- В рантайме: `DebugApplyCardByID(<id>)` (`CardSubsystem.cpp:1030`)
  применит карту вне выбора.
- `bDebugShowAllCards` (`UCardPoolConfig`) форсирует показ всех карт
  без взвешивания, удобно для тестов виджета.

## Чек-лист

1. Создан `DA_Card_<Name>` с заполненной `Identity` / `Display` /
   `Selection` секциями.
2. Прописаны `Events` с нужными `TargetFilter` / `Conditions` / `Effects`.
3. Карта добавлена в `Cards` соответствующего `UCardRarityPoolConfig`.
4. `UCardPoolConfig` уровня включает этот `RarityPool`.
5. `Validate Asset` не ругается.
6. Если нужна синергия с другими картами - добавлены пары в
   `WeightMultipliers_Up/Down` или категорийные/тэговые мапы.
