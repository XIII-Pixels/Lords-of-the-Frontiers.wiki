# Doc - Cards: Creating New Conditions

`UCardCondition` - это чистая проверка над `FCardEffectContext`. Условие
**ничего не делает**, оно только говорит «можно ли сейчас стрельнуть
эффектом».

## Куда смотрит сабсистема

Условия живут в `FCardEvent.Conditions`. `UCardSubsystem::EvaluateConditions`
(`CardSubsystem.cpp:559`) идёт по списку: первое же `IsMet == false`
останавливает событие.

```cpp
for ( const TObjectPtr<UCardCondition>& condition : event.Conditions )
{
    if ( condition && !condition->IsMet( context ) )
        return false;
}
return true;
```

То есть условия в массиве объединены логическим **AND**. Если нужен
**OR** - заведи композитное условие (см. ниже).

## Уже готовые

`Public/Cards/CardConditions/`:

- `UCardCondition_Always` - заглушка «всегда true».
- `CardConditionStubs.h`:
  - **по триггеру:** `OnAttackFired`, `OnBeforeAttackFire`,
    `OnTargetChanged`, `OnHitLanded`, `OnKillLanded`, `OnDamaged`,
    `OnRuined`, `OnMiss`, `OnLanded`, `OnAuraTick` - каждое сравнивает
    `context.TriggerReason` с нужным значением.
  - **по статусу:** `TargetLowHP`, `OwnerLowHP`, `TargetHasStatus`,
    `EnemyInRadius`.
  - **по счётчикам:** `AfterNShots` (модуль от количества выстрелов),
    `AfterNHits`.
  - **по событию:** `ShotDealtDamage`.

Прежде чем писать новое условие - проверь, нет ли подходящего.

## Шаблон класса

`Public/Cards/CardConditions/CardCondition_MyCheck.h`:

```cpp
#pragma once

#include "Cards/CardCondition.h"

#include "CoreMinimal.h"

#include "CardCondition_MyCheck.generated.h"

UCLASS( BlueprintType, meta = ( DisplayName = "Condition: My Check" ) )
class LORDS_FRONTIERS_API UCardCondition_MyCheck : public UCardCondition
{
    GENERATED_BODY()

public:
    UPROPERTY( EditAnywhere, BlueprintReadOnly, Category = "Condition" )
    float Threshold = 0.5f;

    virtual bool IsMet_Implementation( const FCardEffectContext& context ) const override;
    virtual FText GetDisplayText_Implementation() const override;
};
```

`Private/Cards/CardConditions/CardCondition_MyCheck.cpp`:

```cpp
#include "Cards/CardConditions/CardCondition_MyCheck.h"

#include "Building/Building.h"

bool UCardCondition_MyCheck::IsMet_Implementation( const FCardEffectContext& context ) const
{
    const ABuilding* b = context.Building.Get();
    if ( !b ) return false;
    return b->GetHealthPercent() < Threshold;
}

FText UCardCondition_MyCheck::GetDisplayText_Implementation() const
{
    return FText::FromString( FString::Printf( TEXT( "HP < %g%%" ), Threshold * 100.f ) );
}
```

## Контекст в условиях

`IsMet` получает тот же `FCardEffectContext`, что и эффект.

- Внутри **Apply path** (момент применения карты) полезные поля:
  `Building`, `WaveNumber`, `StackCount`, `Subsystem`. `TriggerReason ==
  Apply`.
- Внутри **runtime dispatch** (`UCardEffectHostComponent::DispatchInternal`)
  доступны ещё `TriggerReason`, `EventInstigator`, `EventLocation`,
  `ActionMagnitude`.

## Композитные условия (OR / NOT)

Простой паттерн: одно условие, у которого внутри список `UCardCondition`
и режим `Any/All/None`.

```cpp
UCLASS( BlueprintType, meta = ( DisplayName = "Condition: Any Of" ) )
class LORDS_FRONTIERS_API UCardCondition_AnyOf : public UCardCondition
{
    GENERATED_BODY()
public:
    UPROPERTY( EditAnywhere, Category = "Condition" )
    TArray<TObjectPtr<UCardCondition>> Children;

    virtual bool IsMet_Implementation( const FCardEffectContext& ctx ) const override
    {
        for ( const auto& c : Children )
        {
            if ( c && c->IsMet( ctx ) ) return true;
        }
        return false;
    }
};
```

Аналогично делается `_NoneOf`. Уже встроенный в систему `_Always`
играет роль «no-op» условия.

## Правила хорошего тона

1. **Без сайд-эффектов.** `IsMet` должен быть чистой функцией. Никаких
   `IncrementCounter`, никаких изменений стейта построек. Считаются
   только эффекты в `Execute`/`Apply`.
2. **Дешёвый.** Условие проверяется на каждое срабатывание триггера
   на каждой постройке. Линейный поиск по миру - плохая идея.
3. **`GetDisplayText`** должен быть корректным - он попадает в описание
   карты через `BuildDescription`.

## Тестирование

1. Скомпилируй.
2. Создай `DA_Cond_MyCheck`.
3. Положи в `FCardEvent.Conditions` тестовой карты вместе с
   `UCardCondition_OnHitLanded` (если эффект runtime).
4. Применить карту, спровоцировать событие.
5. Проверить, что эффект НЕ стреляет, когда условие ложно.
