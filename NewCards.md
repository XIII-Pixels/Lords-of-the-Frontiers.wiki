# 1. Снайперская (Legendary, новая)

> 💀Убийство врага создаёт взрыв в области 1 клетки и наносит +45% Урона
> с Поджогом (4 Урона / сек). Сброс через 5 сек.

«Сброс через 5 сек» = `Duration` Burn-статуса. Кулдауна эффекта не нужно.

**Эффекты:** один `UCardEffect_AoEExplosion` со встроенным статусом.

### Шаг 1. Статус

`DA_Status_Burn_Sniper` — `UStatusEffect_Burn`:

| Поле | Значение |
| --- | --- |
| `Duration` | `5.0` |
| `DamagePerTick` | `4` |
| `TickInterval` | `1.0` |

### Шаг 2. Эффект

`DA_Effect_AoE_KillExplosion_Sniper` — `UCardEffect_AoEExplosion`:

| Поле | Значение |
| --- | --- |
| `Radius` | `<1 клетка>` |
| `Damage` | `0` |
| `DamageMultiplierOfOwner` | `1.45` (взрыв = 145% от AttackDamage башни) |
| `StatusToApply` | `DA_Status_Burn_Sniper` |
| `CenterOrigin` | `EventInstigator` |

В `VisualConfig.Niagaras` положи Niagara-спек со взрывом и
`Anchor = На цели` — он отыграется один раз в центре AoE
(жертва-триггер = `EventInstigator`). При необходимости второй спек с
`Anchor = На носителе эффекта` даст вспышку на стволе башни.

### Шаг 3. Карта

`DA_Card_Sniper_KillExplosion`:

- `Display.Rarity = Legendary`, `Category = Offensive`.
- `Events[0]`:
  - `TargetFilter.BuildingType = Defensive`,
    `DefensiveTowerTypes = { Sniper }`.
  - `Conditions = [ UCardCondition_OnKillLanded ]`.
  - `Effects = [ DA_Effect_AoE_KillExplosion_Sniper ]`.

### Замечание

Burn рефрешится при повторных применениях через `OnReapply`
(стандартное поведение `UStatusEffect_Burn`). Если на одну цель прилетят
два убийства подряд — таймер 5 с обновится, накопления тиков сверху нет.

---

#  2. Маг (Rare, новая)

> Убийство врага создаёт взрыв, накладывая Поджог на 8 сек (1 урон / сек).

**Эффекты:** `UCardEffect_AoEExplosion` + `UStatusEffect_Burn`.

### Шаг 1. Статус

`DA_Status_Burn_Mage` — `UStatusEffect_Burn`:

| Поле | Значение |
| --- | --- |
| `Duration` | `8.0` |
| `DamagePerTick` | `1` |
| `TickInterval` | `1.0` |

### Шаг 2. Эффект

`DA_Effect_AoE_KillExplosion_Mage` — `UCardEffect_AoEExplosion`:

| Поле | Значение |
| --- | --- |
| `Radius` | `<1 клетка>` |
| `Damage` | `0` (или маленький, по балансу) |
| `DamageMultiplierOfOwner` | `0` |
| `StatusToApply` | `DA_Status_Burn_Mage` |
| `CenterOrigin` | `EventInstigator` |

В `VisualConfig.Niagaras` положи спек со «свечением Поджога» и
`Anchor = На цели` — он отыграется один раз в центре взрыва.

### Шаг 3. Карта

`DA_Card_Mage_KillIgnite`:

- `Display.Rarity = Rare`, `Category = Offensive`.
- `Events[0]`:
  - `TargetFilter.BuildingType = Defensive`,
    `DefensiveTowerTypes = { Magic }`.
  - `Conditions = [ UCardCondition_OnKillLanded ]`.
  - `Effects = [ DA_Effect_AoE_KillExplosion_Mage ]`.

### Замечание

«Создаёт взрыв» без указанного урона взрыва обычно означает визуальный
AoE-маркер. `UCardEffect_AoEExplosion` умеет накладывать статус через
`StatusToApply` без обязательного урона — этого достаточно.

---

# 3. Стены (Rare, новая)

> • Каждый удар Врага по стене Поджигает атакующего (1 урон / сек), сброс через 4 сек.
> • Каждый удар Врага по стене Замедляет атакующего на 50 % (5 сек).

«Сброс через 4 сек» = `Duration` Burn-статуса, не кулдаун.

**Эффекты:** два `UCardEffect_ApplyStatusToAttacker` (один с Burn,
второй со Slow).

### Шаг 1. Статусы

`DA_Status_Burn_Wall` — `UStatusEffect_Burn`:

| Поле | Значение |
| --- | --- |
| `Duration` | `4.0` |
| `DamagePerTick` | `1` |
| `TickInterval` | `1.0` |

`DA_Status_Slow_Wall` — `UStatusEffect_Slow`:

| Поле | Значение |
| --- | --- |
| `Duration` | `5.0` |
| `SpeedReductionPercent` | `50` |
| `bStackable` | `false` (если две стены подряд не должны давать 100 %) |

### Шаг 2. Эффекты

`DA_Effect_AttackerBurn_Wall` — `UCardEffect_ApplyStatusToAttacker`:

| Поле | Значение |
| --- | --- |
| `StatusToApply` | `DA_Status_Burn_Wall` |

`DA_Effect_AttackerSlow_Wall` — `UCardEffect_ApplyStatusToAttacker`:

| Поле | Значение |
| --- | --- |
| `StatusToApply` | `DA_Status_Slow_Wall` |

### Шаг 3. Карта

`DA_Card_Wall_BurnSlowAttacker`:

- `Display.Rarity = Rare`, `Category = Defensive`.
- `Events[0]`:
  - `TargetFilter.BuildingType = Additive` (стены/утилиты).
  - `Conditions = [ UCardCondition_OnDamaged ]` (или аналогичное условие
    на `ECardTriggerReason::Damaged`; см.
    `Public/Cards/CardConditions/CardConditionStubs.h`).
  - `Effects = [ DA_Effect_AttackerBurn_Wall, DA_Effect_AttackerSlow_Wall ]`.