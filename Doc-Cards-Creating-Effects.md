# Doc - Cards: Creating New Effects

Пошаговый рецепт нового `UCardEffect`.

## Когда писать новый эффект

- В существующих `Public/Cards/CardEffects/CardEffect_*.h` нет
  подходящего поведения.
- Нужно стрелять в нестандартный сабсистем (звук / квест / диалог / и т. п.).
- Нужно дёргать собственный API на постройке.

Если хочется просто «+10 к dmg» - используй `UCardEffect_StatModifier`
с подходящим `StatName` (через `[CardModifiable]` мета на поле
`FEntityStats`). См. примеры в [[Doc-Cards-Upgrade-Examples]].

## Шаблон класса

`Public/Cards/CardEffects/CardEffect_MyThing.h`:

```cpp
#pragma once

#include "Cards/CardEffect.h"

#include "CoreMinimal.h"

#include "CardEffect_MyThing.generated.h"

UCLASS( BlueprintType, meta = ( DisplayName = "Effect: My Thing" ) )
class LORDS_FRONTIERS_API UCardEffect_MyThing : public UCardEffect
{
    GENERATED_BODY()

public:
    UPROPERTY( EditAnywhere, BlueprintReadOnly, Category = "Effect" )
    float Magnitude = 0.f;

    virtual void Apply_Implementation( const FCardEffectContext& context ) override;
    virtual void Revert_Implementation( const FCardEffectContext& context ) override;
    virtual void Execute_Implementation( const FCardEffectContext& context ) override;
    virtual FText GetDisplayText_Implementation() const override;

    virtual bool RequiresRuntimeRegistration_Implementation() const override
    {
        return false; // или true, если ловим триггер
    }

    virtual bool IsGlobalEffect_Implementation() const override
    {
        return false; // true, если эффект глобальный (без Building)
    }
};
```

`Private/Cards/CardEffects/CardEffect_MyThing.cpp`:

```cpp
#include "Cards/CardEffects/CardEffect_MyThing.h"

#include "Building/Building.h"

void UCardEffect_MyThing::Apply_Implementation( const FCardEffectContext& context )
{
    if ( ABuilding* building = context.Building.Get() )
    {
        // одноразовое перманентное изменение
    }
}

void UCardEffect_MyThing::Revert_Implementation( const FCardEffectContext& context )
{
    if ( ABuilding* building = context.Building.Get() )
    {
        // отмена ровно того, что сделал Apply
    }
}

void UCardEffect_MyThing::Execute_Implementation( const FCardEffectContext& context )
{
    // вызывается только при RequiresRuntimeRegistration=true,
    // когда хост дёргает DispatchInternal по нужному триггеру
}

FText UCardEffect_MyThing::GetDisplayText_Implementation() const
{
    return FText::FromString( FString::Printf( TEXT( "My thing: %g" ), Magnitude ) );
}
```

## Какой из методов реализовывать

```mermaid
flowchart TD
    Q1{Эффект глобальный?<br/>экономика, общая модификация без Building}
    Q1 -->|да| G[IsGlobalEffect=true<br/>реализуй Apply/Revert<br/>не надо Execute]
    Q1 -->|нет| Q2{Ловишь триггер?<br/>OnHit, OnAttackFired, AuraTick, ...}
    Q2 -->|нет| OS[Apply / Revert на постройку<br/>один раз перманентно]
    Q2 -->|да| RT[RequiresRuntimeRegistration=true<br/>Apply пустой<br/>Execute = вся логика]
```

| Хук | Когда вызывается |
|---|---|
| `Apply` | Один раз при применении карты. `IsGlobalEffect=true` - на сабсистеме; иначе - для каждой подходящей постройки. **Не зовётся**, если `RequiresRuntimeRegistration=true` и эффект не глобальный. |
| `Revert` | На `ResetCardHistory`. Должен отменять то, что сделал `Apply`. **Если эффект перманентно меняет сторонний стейт, Revert обязателен.** |
| `Execute` | Только при `RequiresRuntimeRegistration=true`, когда сработал триггер на постройке. |
| `GetDisplayText` | Виджет вызывает в `BuildDescription`, если у карты пустой `Description`. |
| `RequiresRuntimeRegistration` | Возвращай `true`, если логика эффекта должна срабатывать **во время боя** (не в момент применения). |
| `IsGlobalEffect` | `true`, если эффект не привязан к конкретной постройке (обычно - экономика). |
| `WantsTargetChangedReset` | `true`, если эффекту полезно дёргаться на `TargetChanged` даже когда условия события не совпали (для сброса счётчиков). |

## Контекст

Всё, что эффект знает о ситуации - `FCardEffectContext` (`CardTypes.h:174`).
Поля доступны через слабые указатели, **всегда чекай `.IsValid()` /
`.Get()`** перед использованием.

| Поле | Когда полезно |
|---|---|
| `Building` | per-building эффекты. |
| `Subsystem` | для глобальных модификаций (экономика). |
| `EffectHost` | если нужны `Counters_` или ручной dispatch. |
| `EventInstigator`, `EventLocation`, `bHasEventLocation` | в `Execute`, чтобы знать, кто вызвал триггер и где. |
| `StackCount` | масштабирование от стека. |
| `TriggerReason` | в `Execute`, чтобы реагировать на разные триггеры в одном эффекте. |
| `ActionMagnitude` | например, нанесённый урон в `HitLanded`. |

## Регистрация в Build.cs

Файлы автоматически попадают в модуль `Lords_Frontiers` (UnrealBuildTool
сканирует `Source/Lords_Frontiers`). **Build.cs править не надо.**
Просто `Generate Project Files` после добавления.

## Тестирование

1. Скомпилируй игру.
2. Создай Data Asset `DA_Effect_MyThing` (`Add → Data Asset → CardEffect_MyThing`).
3. Заполни параметры эффекта.
4. Положи его в `FCardEvent.Effects` какой-нибудь карты.
5. В рантайме: `DebugApplyCardByID(<cardID>)` (см.
   `UCardSubsystem::DebugApplyCardByID`) - применяет карту вне выбора.
6. Если эффект runtime - стартани матч и спровоцируй триггер
   (выстрел / урон / `AuraTick`).
7. Если эффект перманентный - проверь, что `Revert` корректно
   отменяет, вызвав `ResetCardHistory`.

## Чек-лист

- [ ] Заголовок и cpp в правильных папках (`Public/Cards/CardEffects`,
      `Private/Cards/CardEffects`).
- [ ] `UCLASS( BlueprintType, meta = ( DisplayName = ... ) )`.
- [ ] Реализованы только нужные хуки.
- [ ] Если есть `Apply` со стороной - есть и `Revert`.
- [ ] `GetDisplayText_Implementation` возвращает читаемое описание.
- [ ] `RequiresRuntimeRegistration` / `IsGlobalEffect` выставлены
      осознанно.
- [ ] `Validate Asset` на тестовой карте проходит.
