# Cards: Weights

Полный текст с формулой и примерами лежит в
[`Guide/CardWeights.md`](../CardWeights.md). Здесь - короткая выжимка
для wiki-навигации.

## Формула

Финальный вес карты внутри тира:

```
finalWeight = BaseWeight
            × Π WeightMultipliers_Up/Down[card] (по уже взятым картам)
            × Π CategoryWeightMultipliers_Up/Down[category]
            × Π TagWeightMultipliers_Up/Down[tag]^min(stacks, MaxStacksForWeightInfluence)
            × (RerollSeenWeightMultiplier если карта в CurrentSelectionExcluded_)
```

Карта целиком исключается, если попадает в `ExcludedCards` любой из
уже взятых карт.

## Где это считается

- `FCardPoolResolver::Resolve` - `Public/Cards/CardPoolResolver.h`,
  реализация в `Private/Cards/CardPoolResolver.cpp`.
- Кэп на стэк синергий - `UCardPoolConfig::MaxStacksForWeightInfluence`.
- Кэп на ширину тира в офере - `UCardPoolConfig::MaxCardsPerRarityInOffering`.
- Снижение веса показанных карт при рероле -
  `UCardPoolConfig::RerollSeenWeightMultiplier` (по умолчанию `0.05`).

## Тир редкости

Резолвер сначала выбирает тир по `UCardRarityPoolConfig::RarityWeight`,
потом - карту внутри тира с учётом множителей выше.

## Полная документация

→ [`Guide/CardWeights.md`](../CardWeights.md). Там есть пошаговый разбор
формулы, примеры, диаграммы.
