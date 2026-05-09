# Cards: Widget Setup

Подробный гайд по настройке `WBP_CardWidget` лежит в
[`Guide/CardWidgetSetup.md`](../CardWidgetSetup.md). Здесь - выжимка
для навигации.

## Что показывает виджет

| Элемент | Тип | Источник |
|---|---|---|
| `BuildingIconImage` | `UImage` (BindWidgetOptional) | `UCardDataAsset::BuildingIcon` |
| `FeatureIconImage`  | `UImage` (BindWidgetOptional) | `UCardDataAsset::FeatureIcon` |
| `CardNameText`      | `URichTextBlock` (BindWidget) | `UCardDataAsset::CardName` |
| `DescriptionText`   | `URichTextBlock` (BindWidget) | `UCardDataAsset::Description` или `BuildDescription()` |
| `CardButton`        | `UButton` (BindWidget) | клик/ховер |

## Поток данных

```mermaid
flowchart LR
    Sel[UCardSelectionWidget::CreateCardWidgets] --> Set[UCardWidget::SetCardData]
    Set --> N[CardNameText ← card.CardName]
    Set --> D[DescriptionText ← card.BuildDescription]
    Set --> B[BuildingIconImage ← card.BuildingIcon]
    Set --> F[FeatureIconImage ← card.FeatureIcon]
```

## Селекшен / ховер

Визуал выделения и ховера полностью на Blueprint. Базовый класс
дёргает:

- `OnSelectionChanged(bool)`
- `OnCardHovered()`
- `OnCardUnhovered()`

C++ применяет только `SelectedScale` через `RenderTransform`. Повторный
клик по выделенной карте снимает выбор
(`UCardSelectionWidget::HandleCardClicked`).

## Полная документация

→ [`Guide/CardWidgetSetup.md`](../CardWidgetSetup.md).
