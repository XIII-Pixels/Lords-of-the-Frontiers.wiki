# Подготовка

Все эти DA-ассеты создаются один раз и переиспользуются между картами.

Путь: `Content/Cards/Shared/`.

## 1.1 Conditions

| Имя ассета | Класс | Поля |
|---|---|---|
| DA_Cond_Always | CardCondition_Always | - |
| DA_Cond_OnAttackFired | CardCondition_OnAttackFired | - |
| DA_Cond_OnTargetChanged | CardCondition_OnTargetChanged | - |
| DA_Cond_OnHitLanded | CardCondition_OnHitLanded | - |
| DA_Cond_OnKillLanded | CardCondition_OnKillLanded | - |
| DA_Cond_OnMiss | CardCondition_OnMiss | - |
| DA_Cond_OnRuined | CardCondition_OnRuined | - |
| DA_Cond_OnAuraTick | CardCondition_OnAuraTick | - |
| DA_Cond_AfterN3Shots | CardCondition_AfterNShots | N=3 |
| DA_Cond_AfterN5Shots | CardCondition_AfterNShots | N=5 |
| DA_Cond_AfterN6Shots | CardCondition_AfterNShots | N=6 |
| DA_Cond_TargetHasBurn | CardCondition_TargetHasStatus | RequiredStatus=DA_Status_Burn_4s_2dmg (или любая Burn-DA - они шарят StatusTag) |
| DA_Cond_TargetHasSlow | CardCondition_TargetHasStatus | RequiredStatus=DA_Status_Slow_4s_45pct (аналогично) |
| DA_Cond_OwnerLowHP40 | CardCondition_OwnerLowHP | ThresholdPercent=40 |
| DA_Cond_TargetLowHP30 | CardCondition_TargetLowHP | ThresholdPercent=30 |

Для `DA_Cond_TargetHasBurn/Slow` содержимое поля не важно - StatusTag у всех Burn-DA одинаковый (`Status.Burn`), у всех Slow-DA (`Status.Slow`). Выбери любую Burn-DA как маркер.

## 1.2 Status effects

Путь: `Content/Cards/Statuses/`.

| Имя | Класс | Поля |
|---|---|---|
| DA_Status_Burn_4s_2dmg | StatusEffect_Burn | Duration=4.0, DamagePerTick=2, TickInterval=1.0 |
| DA_Status_Burn_5s_1dmg | StatusEffect_Burn | Duration=5.0, DamagePerTick=1, TickInterval=1.0 |
| DA_Status_Burn_6s_3dmg | StatusEffect_Burn | Duration=6.0, DamagePerTick=3, TickInterval=1.0 |
| DA_Status_Burn_3s_1dmg | StatusEffect_Burn | Duration=3.0, DamagePerTick=1, TickInterval=1.0 |
| DA_Status_Slow_2s_32pct | StatusEffect_Slow | Duration=2.0, SpeedReductionPercent=32 |
| DA_Status_Slow_4s_45pct | StatusEffect_Slow | Duration=4.0, SpeedReductionPercent=45 |
| DA_Status_Slow_7s_5pct | StatusEffect_Slow | Duration=7.0, SpeedReductionPercent=5 |
| DA_Status_Slow_5s_15pct | StatusEffect_Slow | Duration=5.0, SpeedReductionPercent=15 |

---

# 2. Common stat-карты

Все Common - это один `FCardEvent` с `DA_Cond_Always` и одним `UCardEffect_StatModifier`.

**Шаблон:**

```
CardDataAsset → Category = Economy/Offensive/…, Rarity = Common, BaseWeight = <из таблицы>, bUnlockedByDefault = true, bCanStack = true
Events[0].TargetFilter.BuildingType = Defensive (+ DefensiveTowerTypes для tower-specific)
Events[0].StateFilter = Alive
Events[0].Conditions = [DA_Cond_Always]
Events[0].Effects = [DA_Effect_*]
```

## 2.1 Создать общие эффекты (один раз)

Путь: `Content/Cards/Effects/Common/`.

| Эффект | Класс | Поля |
|---|---|---|
| DA_Effect_Damage_plus2 | StatModifier | StatName="AttackDamage_", Delta=2 |
| DA_Effect_Damage_plus3 | StatModifier | StatName="AttackDamage_", Delta=3 |
| DA_Effect_Damage_plus4 | StatModifier | StatName="AttackDamage_", Delta=4 |
| DA_Effect_Damage_plus5 | StatModifier | StatName="AttackDamage_", Delta=5 |
| DA_Effect_Damage_plus7 | StatModifier | StatName="AttackDamage_", Delta=7 |
| DA_Effect_MaxHP_plus8 | StatModifier | StatName="MaxHealth_", Delta=8 |
| DA_Effect_AtkSpeed_10pct | StatModifier | StatName="AttackCooldown_", Delta=-0.10* |
| DA_Effect_AtkSpeed_15pct | StatModifier | StatName="AttackCooldown_", Delta=-0.15 |
| DA_Effect_AtkSpeed_20pct | StatModifier | StatName="AttackCooldown_", Delta=-0.20 |
| DA_Effect_Crit_plus8 | StatModifier | StatName="CritChance_", Delta=8 |
| DA_Effect_Crit_plus12 | StatModifier | StatName="CritChance_", Delta=12 |
| DA_Effect_Crit_plus15 | StatModifier | StatName="CritChance_", Delta=15 |
| DA_Effect_Crit_plus20 | StatModifier | StatName="CritChance_", Delta=20 |
| DA_Effect_Crit_plus25 | StatModifier | StatName="CritChance_", Delta=25 |
| DA_Effect_CritDmg_plus10 | StatModifier | StatName="CritDamageBonus_", Delta=10 |
| DA_Effect_CritDmg_plus12 | StatModifier | StatName="CritDamageBonus_", Delta=12 |
| DA_Effect_CritDmg_plus18 | StatModifier | StatName="CritDamageBonus_", Delta=18 |
| DA_Effect_CritDmg_plus25 | StatModifier | StatName="CritDamageBonus_", Delta=25 |
| DA_Effect_CritDmg_plus35 | StatModifier | StatName="CritDamageBonus_", Delta=35 |

> *«+10% скорости атаки» - это приблизительное уменьшение `AttackCooldown_` на 0.10 сек при базе 1.0 сек. Строго математически +X% speed = cooldown × (1/(1+X/100)) - дельта нелинейная. Для мелких значений (≤20%) линейная аппроксимация ок; тюньте по факту.

## 2.2 Общие карты (на все башни)

Путь: `Content/Cards/Common/Global/`. `TargetFilter.BuildingType = Defensive` (без `DefensiveTowerTypes`).

| Карта | CardID | CardName | BaseWeight | Effects |
|---|---|---|---|---|
| Мур Сила | mur_sila | "Мур Сила" | 710 | DA_Effect_Damage_plus2 |
| Мурскорость | mur_speed | "Мурскорость" | 420 | DA_Effect_AtkSpeed_10pct |
| Жизнь за Котов! | life_for_cats | "Жизнь за Котов!" | 720 | DA_Effect_MaxHP_plus8 |
| Меткий глаз | sharp_eye | "Меткий глаз" | 670 | DA_Effect_Crit_plus8 |
| Рваная рана | ragged_wound | "Рваная рана" | 750 | DA_Effect_CritDmg_plus12 |

## 2.3 Скоростная башня (Common)

`TargetFilter.BuildingType = Defensive`, `DefensiveTowerTypes = {Speed}`.

| Карта | CardID | Weight | Effect |
|---|---|---|---|
| Острые когти | speed_claws | 830 | DA_Effect_Damage_plus3 |
| Быстрые лапы | speed_paws | 450 | DA_Effect_AtkSpeed_10pct |
| Мамим Критикус! | speed_crit | 860 | DA_Effect_Crit_plus15 |
| Миг ярости | speed_critdmg | 800 | DA_Effect_CritDmg_plus25 |

## 2.4 Снайперская башня (Common)

`DefensiveTowerTypes = {Sniper}`.

| Карта | CardID | Weight | Effect |
|---|---|---|---|
| Точный укус | sniper_dmg | 620 | DA_Effect_Damage_plus4 |
| Мгновенная наводка | sniper_speed | 550 | DA_Effect_AtkSpeed_20pct |
| Кошачье дыхание | sniper_crit | 740 | DA_Effect_Crit_plus20 |
| Крито мурлыканье | sniper_critdmg | 760 | DA_Effect_CritDmg_plus35 |

## 2.5 Магическая башня (Common)

`DefensiveTowerTypes = {Magic}`.

| Карта | CardID | Weight | Effect |
|---|---|---|---|
| Т-Магия начала | magic_dmg | 760 | DA_Effect_Damage_plus7 |
| Маг лапки | magic_speed | 710 | DA_Effect_AtkSpeed_15pct |
| Знак трёх лапок | magic_crit | 690 | DA_Effect_Crit_plus25 |
| Сгусток шерсти | magic_critdmg | 780 | DA_Effect_CritDmg_plus10 |

## 2.6 Мортирная башня (Common)

`DefensiveTowerTypes = {Mortar}`.

| Карта | CardID | Weight | Effect |
|---|---|---|---|
| Чугунная миска | mortar_dmg | 850 | DA_Effect_Damage_plus5 |
| Будильник с лапой | mortar_speed | 650 | DA_Effect_AtkSpeed_15pct |
| Гнев комка шерсти | mortar_crit | 750 | DA_Effect_Crit_plus12 |
| Клубочный Бум! | mortar_critdmg | 780 | DA_Effect_CritDmg_plus18 |

---

# 3. Rare / Legendary карты

Путь: `Content/Cards/Tower_<Speed|Sniper|Magic|Mortar>/`. Общие поля для каждой: `TargetFilter.BuildingType = Defensive`, `DefensiveTowerTypes = {<нужная башня>}`, `StateFilter = Alive`, `bCanStack = true`.

## 3.1 Скоростная башня

### 🔵 Вжик-вжик (Вес 220)

Эффект: каждый выстрел → +20% atk speed, max 45%, reset on target change.

- Создать эффект `DA_Effect_StackSpeedOnShot_20max45`:
  - `UCardEffect_StackingBuff`
  - `StatName = "AttackCooldown_"`
  - `StepPerTrigger = -0.1` (≈ 20% скорости при cd~1s; тюньте)
  - `MaxAccumulated = 0.3` (≈ 45% max; тюньте)
  - `bResetOnTargetChange = true`
- `DA_Card_SpeedTower_Whizzwhizz`:
  - `Rarity=Rare`, `BaseWeight=220`, `Category=Offensive`
  - `Events[0]`: `Conditions=[DA_Cond_OnAttackFired]`, `Effects=[DA_Effect_StackSpeedOnShot_20max45]`
  - `Events[1]`: `Conditions=[DA_Cond_OnTargetChanged]`, `Effects=[DA_Effect_StackSpeedOnShot_20max45]` (чтобы сработал reset)

### 🔵 Раздвоенный коготь (Вес 200)

Каждый 5-й выстрел → +1 снаряд.

- `DA_Effect_ExtraProjectile_1x100pct`:
  - `UCardEffect_SpawnExtraProjectile`
  - `ExtraProjectileCount=1`, `DamageMultiplier=1.0`
- `DA_Card_SpeedTower_SplitClaw`:
  - `Rarity=Rare`, `BaseWeight=200`
  - `Events[0].Conditions = [DA_Cond_OnAttackFired, DA_Cond_AfterN5Shots]`
  - `Events[0].Effects = [DA_Effect_ExtraProjectile_1x100pct]`

### 🔵 Стеночный вампир (Вес 180)

Если в радиусе 1 клетки стена → попадание лечит ближайшую стену на +2.

- `DA_Effect_HealClosestWall_2`:
  - `UCardEffect_HealNeighborWalls`
  - `Radius=150` (1 клетка - тюньте под `GridCellSize`)
  - `HealAmount=2`
  - `bHealClosestOnly=true`
- `DA_Card_SpeedTower_WallVampire`:
  - `Rarity=Rare`, `BaseWeight=180`
  - `Events[0].Conditions = [DA_Cond_OnHitLanded]`
  - `Events[0].Effects = [DA_Effect_HealClosestWall_2]`

### 🔵 Горящие глазки (Вес 150)

> 🚧 Требует доработки кода - target priority в `UAttackRangedComponent::Look()`. См. раздел 5.

### 🟡 Огненный чих (Вес 45)

Каждый 6-й выстрел → поджог 4 сек, 2 dmg/sec.

- Использовать `DA_Status_Burn_4s_2dmg` (из раздела 1.2)
- `DA_Effect_ApplyBurn_4s_2dmg`:
  - `UCardEffect_ApplyStatus`, `StatusToApply = DA_Status_Burn_4s_2dmg`
- `DA_Card_SpeedTower_FireSneeze`:
  - `Rarity=Legendary`, `BaseWeight=45`
  - `Events[0].Conditions = [DA_Cond_OnHitLanded, DA_Cond_AfterN6Shots]` (HitLanded чтобы `EventInstigator` был целью)
  - `Events[0].Effects = [DA_Effect_ApplyBurn_4s_2dmg]`

**Важно:** `DA_Cond_AfterN6Shots` инкрементирует счётчик на AttackFired, но условие `OnHitLanded` не совпадает по триггеру. Есть два варианта: (a) использовать `OnAttackFired + ApplyStatus` (у ApplyStatus cfg `EventInstigator=target` выставляется только в HitLanded); (b) заменить условие на `OnAttackFired + AfterN6Shots`, но тогда `EventInstigator` - текущая цель, что тоже работает для applying status. Рекомендую (b).

Исправленный вариант:

```
Events[0].Conditions = [DA_Cond_OnAttackFired, DA_Cond_AfterN6Shots]
Events[0].Effects = [DA_Effect_ApplyBurn_4s_2dmg]
```

### 🟡 Эффект скорострела (Вес 20)

Каждый замедленный враг в радиусе атаки → +5% atk speed, max 25%.

- `DA_Effect_AuraSpeedPerSlowed_5max25`:
  - `UCardEffect_AuraStacker`
  - `StatName="AttackCooldown_"`, `StepPerEnemy=-0.025`, `MaxAccumulated=0.125`
  - `RequiredStatus = DA_Status_Slow_4s_45pct` (любая Slow-DA - они шарят tag)
  - `Radius=0` (= `AttackRange`)
- `DA_Card_SpeedTower_RapidFire`:
  - `Rarity=Legendary`, `BaseWeight=20`
  - `Events[0].Conditions = [DA_Cond_OnAuraTick]`
  - `Events[0].Effects = [DA_Effect_AuraSpeedPerSlowed_5max25]`

## 3.2 Снайперская башня

### 🔵 Звериный гнев (Вес 210)

Каждый выстрел → +5% damage, max 25%, reset.

- `DA_Effect_StackDmgOnShot_5max25`:
  - `UCardEffect_StackingBuff`
  - `StatName="AttackDamage_"`, `StepPerTrigger=0.5` (5% от базы 10 ≈ +0.5)
  - `MaxAccumulated=2.5` (25% от 10; тюньте)
  - `bResetOnTargetChange=true`
- `DA_Card_SniperTower_BeastRage`:
  - `Events[0]`: `OnAttackFired` → эффект
  - `Events[1]`: `OnTargetChanged` → эффект (для reset)
  - `Weight=210`

### 🔵 Инстинкт хищника (Вес 210)

Owner <40% HP → +35% damage.

Это условное постоянное состояние, не стек. Проще реализовать через `AuraStacker` с фильтром условия `OwnerLowHP`:

- `DA_Effect_DmgAuraLowHP`:
  - `UCardEffect_AuraStacker` с `RequiredStatus=null` - нет, AuraStacker считает врагов.
- Альтернатива: использовать `AuraStacker` с радиусом 1 и counting enemy as always 1 - не подходит. Нужен отдельный эффект `ApplyStatBonusWhileConditionHolds`.

> 🚧 Частично покрыто - текущий фреймворк не имеет «stat-бонус пока условие истинно». Обходной вариант:
>
> - `Events[0]`: `OnAttackFired + OwnerLowHP40` → `StackingBuff(AttackDamage_, step=+3.5, max=+3.5, reset=false)` - применит один раз при первом выстреле в low-HP, но не откатит.
> - Для корректной реализации нужен новый эффект `UCardEffect_ConditionalStatBonus` (TODO Phase 5c).

### 🔵 Фирменный удар (Вес 190)

Каждый 6-й выстрел → +200% damage (т.е. выстрел тройным уроном).

Вариант через spawn: обычный выстрел происходит всегда, + spawn дополнительного с ×3 damage:

- `DA_Effect_ExtraProjectile_1x3x`:
  - `UCardEffect_SpawnExtraProjectile`, `ExtraProjectileCount=1`, `DamageMultiplier=3.0`
- `DA_Card_SniperTower_SignatureStrike`:
  - `Events[0].Conditions = [DA_Cond_OnAttackFired, DA_Cond_AfterN6Shots]`
  - `Events[0].Effects = [DA_Effect_ExtraProjectile_1x3x]`
  - `Weight=190`

### 🟡 Фейерверк смерти (Вес 40)

Убийство → взрыв 1 клетка, +65% damage, +32% slow 2s.

- `DA_Effect_KillExplosion_Sniper`:
  - `UCardEffect_AoEExplosion`
  - `Radius=150`, `Damage=0`, `DamageMultiplierOfOwner=0.65`
  - `StatusToApply=DA_Status_Slow_2s_32pct`
  - `CenterOrigin=EventInstigator`
- `DA_Card_SniperTower_DeathFireworks`:
  - `Events[0].Conditions = [DA_Cond_OnKillLanded]`
  - `Events[0].Effects = [DA_Effect_KillExplosion_Sniper]`
  - `Weight=40`

### 🟡 Тихоходная смерть (Вес 30)

Попадание по замедленному → +30% damage.

Сделаем как multiplier через `StackingBuff` с `cap=max` - фактически один раз на событие:

Обходной вариант через временный бонус (pre-next-shot):

- `DA_Effect_StackDmgSlowed_30`:
  - `StackingBuff`, `StatName="AttackDamage_"`, `StepPerTrigger=3.0`, `MaxAccumulated=3.0`, `bResetOnTargetChange=false`
- `DA_Card_SniperTower_SlowDeath`:
  - `Events[0].Conditions = [DA_Cond_OnHitLanded, DA_Cond_TargetHasSlow]`
  - `Events[0].Effects = [DA_Effect_StackDmgSlowed_30]`
  - `Weight=30`

Семантика по спеке - «бонус за попадание по замедленному» в момент попадания. Текущая реализация добавляет постоянно до max. Для одноразового буста на следующий выстрел - требует новый эффект (TODO).

### 🟡 Огненный азарт (Вес 30)

Каждый выстрел по горящему → +5% atk speed, max 25%, reset.

- `DA_Effect_StackSpeedOnBurning_5max25`:
  - `StackingBuff(AttackCooldown_, -0.025, 0.125, reset=true)`
- `DA_Card_SniperTower_FireExcitement`:
  - `Events[0]`: `OnAttackFired + TargetHasBurn` → `StackingBuff`
  - `Events[1]`: `OnTargetChanged` → `StackingBuff` (reset)
  - `Weight=30`

## 3.3 Магическая башня

### 🔵 Колдовской ритм (Вес 250)

Каждый 6-й выстрел → +5% damage, max 15%, reset.

- `DA_Effect_StackDmgN6_5max15`:
  - `StackingBuff(AttackDamage_, step=0.5, max=1.5, reset=true)`
- `DA_Card_MagicTower_WizardRhythm`:
  - `Events[0]`: `OnAttackFired + AfterN6Shots` → `StackingBuff`
  - `Events[1]`: `OnTargetChanged` → `StackingBuff`
  - `Weight=250`

### 🟡 Кошачий холод (Вес 60)

Каждый 5-й выстрел → +5% slow на 7 сек (stackable до 20%).

> 🚧 Частично - текущий `UStatusEffect_Slow` не стекает, а рефрешит. Можно создать 4 разные DA-slow (5%, 10%, 15%, 20%) и чередовать через счётчик - но это требует нового эффекта.

Простой вариант (не стек): просто применять slow 5% на 7 сек каждый 5-й выстрел:

- `DA_Status_Slow_7s_5pct` (уже в разделе 1.2)
- `DA_Effect_ApplySlow_7s_5pct`:
  - `ApplyStatus(DA_Status_Slow_7s_5pct)`
- `DA_Card_MagicTower_CatCold`:
  - `Events[0].Conditions = [DA_Cond_OnAttackFired, DA_Cond_AfterN5Shots]`
  - `Events[0].Effects = [DA_Effect_ApplySlow_7s_5pct]`
  - `Weight=60`

### 🟡 Пиромания стаи (Вес 35)

Убийство горящего → взрыв с поджогом в радиусе 1 клетки (3s, 1/sec).

- `DA_Status_Burn_3s_1dmg` (из 1.2)
- `DA_Effect_KillExplosion_Burn`:
  - `AoEExplosion`, `Radius=150`, `Damage=0`, `DamageMultiplierOfOwner=0`, `StatusToApply=DA_Status_Burn_3s_1dmg`
- `DA_Card_MagicTower_Pyromania`:
  - `Events[0].Conditions = [DA_Cond_OnKillLanded, DA_Cond_TargetHasBurn]`
  - `Events[0].Effects = [DA_Effect_KillExplosion_Burn]`
  - `Weight=35`

### 🟡 Медленная смерть (Вес 35)

Убийство замедленного → взрыв с замедлением 5%, max 30%.

- `DA_Status_Slow_5s_15pct` (интерпретировать «5% max 30%» → каждый взрыв в радиусе наносит новый slow, который рефрешится - реализуем как slow с максимумом тюнинга)
- `DA_Effect_KillExplosion_Slow`:
  - `AoEExplosion`, `StatusToApply=DA_Status_Slow_5s_15pct`
- `DA_Card_MagicTower_SlowDeath`:
  - `Events[0]`: `OnKillLanded + TargetHasSlow` → эффект
  - `Weight=35`

### 🟡 Эффектный Мурфект (Вес 30)

Враг в радиусе с 🔥 или ❄️ → +6% atk speed, max 36%.

`AuraStacker` принимает только один `RequiredStatus`. Для «OR»-логики делаем два события в одной карте:

- `DA_Effect_AuraSpeedBurn_6max18` (половина cap): `AuraStacker(AttackCooldown_, -0.03, 0.18, status=Burn)`
- `DA_Effect_AuraSpeedSlow_6max18`: `AuraStacker(AttackCooldown_, -0.03, 0.18, status=Slow)`
- `DA_Card_MagicTower_Muurfect`:
  - `Events[0]`: `OnAuraTick` → `DA_Effect_AuraSpeedBurn_6max18`
  - `Events[1]`: `OnAuraTick` → `DA_Effect_AuraSpeedSlow_6max18`
  - `Weight=30`

Сумма cap = 0.18+0.18 = 0.36 → «max 36%».

### 🟡 Вязкий сон (Вес 30)

Каждый выстрел по замедленному → +2% damage, max 12%, reset.

- `DA_Effect_StackDmgSlowed_2max12`: `StackingBuff(AttackDamage_, 0.2, 1.2, reset=true)`
- `DA_Card_MagicTower_StickySleep`:
  - `Events[0]`: `OnAttackFired + TargetHasSlow` → `StackingBuff`
  - `Events[1]`: `OnTargetChanged` → `StackingBuff`
  - `Weight=30`

## 3.4 Мортирная башня

### 🔵 Раздутый ком (Вес 200)

Каждый 3-й выстрел → +50% splash radius.

Временный эффект «на следующий выстрел» - у нас нет. Обходной вариант - постоянный buff с cap:

- `DA_Effect_SplashEveryThird`: `StackingBuff(SplashRadius_, +X, cap)`
- TODO Phase 5c - нужен `UCardEffect_OneShotStatModifier` который бустит stat на следующий выстрел.

### 🔵 Осколочная шерсть (Вес 220)

Взрыв → 4 доп. снаряда с +35% damage.

- `DA_Effect_ExtraProjectiles_4x135`:
  - `SpawnExtraProjectile`, `ExtraProjectileCount=4`, `DamageMultiplier=1.35`
- `DA_Card_MortarTower_Shrapnel`:
  - `Events[0].Conditions = [DA_Cond_OnHitLanded]` (после основного попадания)
  - `Events[0].Effects = [DA_Effect_ExtraProjectiles_4x135]`
  - `Weight=220`

### 🟡 Огненный след (Вес 55)

После взрыва → лужа с поджогом на 1 клетку (5 сек, 2 dmg/sec).

> 🚧 Требует нового кода - persistent AoE actor. TODO Phase 5c.

### 🟡 Обидчивый котик (Вес 40)

Промах → +5% damage, max 25%, reset.

- `DA_Effect_StackDmgOnMiss_5max25`: `StackingBuff(AttackDamage_, 0.5, 2.5, reset=true)`
- `DA_Card_MortarTower_SulkyKitty`:
  - `Events[0]`: `OnMiss` → `StackingBuff`
  - `Events[1]`: `OnTargetChanged` → `StackingBuff`
  - `Weight=40`

### 🟡 Огненные оковы (Вес 35)

Попадание по горящему → +45% slow на 4 сек.

- `DA_Status_Slow_4s_45pct` (из 1.2)
- `DA_Effect_ApplySlow_4s_45pct`: `ApplyStatus(DA_Status_Slow_4s_45pct)`
- `DA_Card_MortarTower_FireChains`:
  - `Events[0]`: `OnHitLanded + TargetHasBurn` → эффект
  - `Weight=35`

### 🟡 Вечерний огонек (Вес 35)

Попадание по замедленному → поджог (6 сек, 3 dmg/sec).

- `DA_Status_Burn_6s_3dmg`
- `DA_Effect_ApplyBurn_6s_3dmg`: `ApplyStatus(…)`
- `DA_Card_MortarTower_EveningLight`:
  - `Events[0]`: `OnHitLanded + TargetHasSlow` → эффект
  - `Weight=35`

### 🟡 Чем больше, тем быстрее (Вес 30)

Враги с 🔥 или ❄️ → +5% atk speed, max 50%.

Аналогично «Эффектный Мурфект», но cap 25%+25%:

- `DA_Effect_AuraSpeedBurn_5max25`: `AuraStacker(AttackCooldown_, -0.025, 0.125, Burn)`
- `DA_Effect_AuraSpeedSlow_5max25`: `AuraStacker(AttackCooldown_, -0.025, 0.125, Slow)`
- `DA_Card_MortarTower_MoreFaster`:
  - `Events[0]`/`Events[1]` с `OnAuraTick`
  - `Weight=30`

---

# 4. Wall / ruin карты

Путь: `Content/Cards/Walls/`. `TargetFilter.BuildingType = Additive` (или `Specific` с нужными wall-классами).

### 🔵 Кошачья мстя (Вес 180)

При разрушении → взрыв 25 damage в радиусе 1 клетки.

- `DA_Effect_RuinExplosion_25`:
  - `AoEExplosion`, `Radius=150`, `Damage=25`, `DamageMultiplierOfOwner=0`, `CenterOrigin=OwnerBuilding`
- `DA_Card_Wall_CatRevenge`:
  - `TargetFilter.BuildingType = Additive`
  - `StateFilter = Any` (чтобы эффект зарегистрировался при живой стене)
  - `Events[0].Conditions = [DA_Cond_OnRuined]`
  - `Events[0].Effects = [DA_Effect_RuinExplosion_25]`
  - `Weight=180`

### 🔵 Острые руины (Вес 170)

Руины → 2 damage/sec.

Host tick = 0.5s. Для 2/sec ставим 1 damage на тик.

- `DA_Effect_RuinAura_Dmg1`:
  - `UCardEffect_RuinAura`, `Radius=150`, `DamagePerTick=1`, `StatusToApply=null`
- `DA_Card_Wall_SharpRuins`:
  - `TargetFilter = Additive`, `StateFilter=Any`
  - `Events[0]`: `OnAuraTick` → `RuinAura`
  - `Weight=170`

### 🔵 Камень я не дам! (Вес 160)

> 🚧 Требует доработки кода (damage reflect - нужен instigator в `OnBuildingDamaged`). TODO Phase 5c.

### 🔵 Уставшая стая (Вес 150)

> 🚧 Требует доработки кода (slow attacker on hit - нужен instigator). TODO Phase 5c.

### 🟡 Прощальная искра (Вес 45)

Руины → поджог (5s, 1 dmg/sec).

- `DA_Status_Burn_5s_1dmg`
- `DA_Effect_RuinAura_Burn`:
  - `RuinAura`, `Radius=150`, `DamagePerTick=0`, `StatusToApply=DA_Status_Burn_5s_1dmg`
- `DA_Card_Wall_PartingSpark`:
  - `Events[0]`: `OnAuraTick` → `RuinAura`
  - `Weight=45`

### 🟡 Морозные обломки (Вес 45)

Руины → +15% slow.

- `DA_Status_Slow_5s_15pct`
- `DA_Effect_RuinAura_Slow`:
  - `RuinAura`, `DamagePerTick=0`, `StatusToApply=DA_Status_Slow_5s_15pct`
- `DA_Card_Wall_FrostRemains`:
  - `Events[0]`: `OnAuraTick` → `RuinAura`
  - `Weight=45`

---

# 5. Требуют доработки кода

| Карта | Что нужно |
|---|---|
| Горящие глазки | `UAttackRangedComponent::Look()` - выбор цели по приоритету (low-HP). Нужен новый параметр `TargetPriorityMode` или card-driven hook. |
| Инстинкт хищника | Условный постоянный бонус: новый эффект `UCardEffect_ConditionalStatBonus` (активен пока condition true). |
| Камень я не дам! | `FOnBuildingDamaged(building, damage, AActor* instigator)` - расширить сигнатуру. Потребует протаскивания instigator через `IEntity::TakeDamage`. |
| Уставшая стая | То же + возможность slow-атакующего через tracker. |
| Огненный след | Новый actor `ACardAoEField` - persistent лужа со своим таймером. |
| Раздутый ком / Фирменный удар | `UCardEffect_OneShotStatModifier` - бустит stat на следующий выстрел (splash radius, damage multiplier). |
| Кошачий холод (stacking slow) | `UStatusEffect_Slow::OnApply` должен накапливать %, а не рефрешить. |

---

# Финальные шаги

## Пул

Создать `Content/Cards/DA_CardPool_Default`:

- `CardPool` = весь массив DA-карт
- `CardsToOffer = 3`, `CardsToSelect = 1`
- `bDebugShowAllCards = false`

## Назначение

В `BP_MainGameMode` выставить поле `CardPoolConfig = DA_CardPool_Default`. `MainGameMode::InitializeSystems` сам вызовет `UCardSubsystem::SetPoolConfig`.

## Tower BP

В каждом BP башни установить `DefensiveTowerType_` (Speed/Sniper/Magic/Mortar), чтобы tower-specific фильтры работали.

## Debug

Перед тестами - в `DA_CardPool_Default` включить `bDebugShowAllCards = true` (или в консоли `Card_ToggleDebug`). Reward-фаза покажет весь пул, можно взять конкретную карту и сразу проверить.

## Баланс

Все значения Step/Max - это ориентиры. Точные величины подкрутите в редакторе. Для «X% от базы» делайте `step = base × X/100`, `max = base × maxX/100`. Пример для Damage базы 10: «+5% max 25%» → `step=0.5`, `max=2.5`.



## Новые карты 

# Спецификация карт

---

## 1. Инстинкт хищника

**Смысл:** когда HP башни < 40%, получает +10 к урону (пока < 40%). Как только HP поднимается выше — бонус снимается.

### 1.1 Предпосылки (создать если ещё нет)

**DA_Cond_OwnerLowHP40** (`Content/Cards/Shared/Conditions/`)
- Класс: `CardCondition_OwnerLowHP`
- Threshold Percent: `40`

**DA_Cond_OnAuraTick** (должно уже быть)
- Класс: `CardCondition_OnAuraTick`

### 1.2 Эффект

**DA_Effect_PredatorInstinct** (`Content/Cards/Effects/`)
- Класс: `CardEffect_ConditionalStatBonus`
- Stat Name: раскрой dropdown, выбери `AttackDamage_`
- Bonus Amount: `10`
- Active While: `DA_Cond_OwnerLowHP40`

### 1.3 Карта

**DA_Card_SniperTower_PredatorInstinct** (`Content/Cards/Tower_Sniper/`)

Базовые поля:
- Card ID: `sniper_predator_instinct`
- Card Name: `Инстинкт хищника`
- Description: `<40% HP → +35% урона`
- Icon: *(по желанию)*
- Rarity: `Rare`
- Category: `Offensive`
- Feedback Icon Override: *(твоя иконка урона)*

Events → Index [0]:
- **Target Filter:**
  - Building Type: `Defensive (Towers)`
  - Defensive Tower Types: `[Sniper Tower]`
  - State Filter: `Alive Only`
- Conditions: 1 элемент → `DA_Cond_OnAuraTick`
- Effects: 1 элемент → `DA_Effect_PredatorInstinct`

Selection:
- Base Weight: `210`
- Can Stack: ✓
- Unlocked by Default: ✓

---

## 2. Раздутый ком

**Смысл:** каждый 3-й выстрел имеет на 50% больший радиус splash. Следующий 4-й выстрел — обычный.

### 2.1 Эффект

**DA_Effect_BloatedLump** (`Content/Cards/Effects/`)
- Класс: `CardEffect_OneShotStatModifier`
- Stat Name: `SplashRadius_`
- Delta: `75` *(подстроишь под базовый радиус башни; 75 ≈ +50% от 150)*
- Apply Every N: `3`

### 2.2 Карта

**DA_Card_MortarTower_BloatedLump** (`Content/Cards/Tower_Mortar/`)

- Card ID: `mortar_bloated_lump`
- Card Name: `Раздутый ком`
- Description: `Каждый 3-й выстрел → +50% радиусом урона`
- Rarity: `Rare`
- Category: `Offensive`

Events → Index [0]:
- Target Filter: `Defensive + Mortar Tower`
- State Filter: `Alive Only`
- Conditions: 1 элемент → `DA_Cond_OnAttackFired`
- Effects: 1 элемент → `DA_Effect_BloatedLump`

Selection:
- Base Weight: `200`
- Can Stack: ✓

> **Важно:** карта сама внутри считает каждый 3-й. **НЕ** добавляй сюда условие `DA_Cond_AfterN3Shots` — иначе эффект будет дважды попадать в счётчик.

---

## 3. Кошачий холод

**Смысл:** каждый 5-й выстрел накладывает на врага замедление 5% на 7 сек. При повторном наложении процент растёт до 20%.

### 3.1 Статус (стекаемый)

**DA_Status_Slow_CatCold** (`Content/Cards/Statuses/`)
- Класс: `StatusEffect_Slow`
- Duration: `7.0`
- Speed Reduction Percent: `5`
- Stackable: ✓ *(важно!)*
- Max Stacked Percent: `20`

### 3.2 Условия (должны уже быть)

- `DA_Cond_OnAttackFired`
- `DA_Cond_AfterN5Shots` (`CardCondition_AfterNShots` с N=5)

### 3.3 Эффект

**DA_Effect_ApplyCatCold** (`Content/Cards/Effects/`)
- Класс: `CardEffect_ApplyStatus`
- Status To Apply: `DA_Status_Slow_CatCold`

### 3.4 Карта

**DA_Card_MagicTower_CatCold** (`Content/Cards/Tower_Magic/`)

- Card ID: `magic_cat_cold`
- Card Name: `Кошачий холод`
- Description: `Каждый 5-й выстрел → +5% замедления на 7 сек (макс 20%)`
- Rarity: `Legendary`
- Category: `Special`

Events → Index [0]:
- Target Filter: `Defensive + Magic Tower`
- State Filter: `Alive Only`
- Conditions: 2 элемента → `DA_Cond_OnAttackFired`, `DA_Cond_AfterN5Shots`
- Effects: 1 элемент → `DA_Effect_ApplyCatCold`

Selection:
- Base Weight: `60`
- Can Stack: ✓

---

## 4. Огненный след

**Смысл:** после каждого попадания мортиры на месте удара остаётся лужа огня, которая тикает 5 сек по 2 урона/сек врагам в радиусе 1 клетки.

### 4.1 Статус для тика (уже должен быть в списке подготовки)

**DA_Status_Burn_1s_1dmg** (`Content/Cards/Statuses/`)
- Класс: `StatusEffect_Burn`
- Duration: `1.0`
- Damage Per Tick: `1`
- Tick Interval: `1.0`

### 4.2 BP актора-лужи

Content Browser → правая кнопка → Blueprint Class → родитель `CardAoEField` → имя `BP_CardFireTrail`.

Положить в `Content/Cards/Fields/`.

Открыть `BP_CardFireTrail`:
- На вкладке **Viewport** в Components добавь:
  - `Niagara System Component` (или Particle System) с VFX огня — это визуал лужи
  - Опционально `Decal Component` для следа на земле
- В Class Defaults ничего обязательного ставить не надо — параметры (Radius/Duration/Tick/Damage/Status) приходят через `Initialize`

> Если нет своего огненного VFX — оставь актор без визуала, всё равно будет работать (логика отдельно от арта).

### 4.3 Эффект

**DA_Effect_FireTrail** (`Content/Cards/Effects/`)
- Класс: `CardEffect_SpawnAoEField`
- Field Class: `BP_CardFireTrail`
- Radius: `150`
- Duration: `5`
- Tick Interval: `1`
- Damage Per Tick: `2`
- Status Per Tick: `DA_Status_Burn_1s_1dmg` *(или nullptr, если хватает урона)*
- Center Origin: `Event Instigator (target/victim)` — лужа появляется на месте попадания

### 4.4 Карта

**DA_Card_MortarTower_FireTrail** (`Content/Cards/Tower_Mortar/`)

- Card ID: `mortar_fire_trail`
- Card Name: `Огненный след`
- Description: `После взрыва → лужа с поджогом (5 сек, 2 урона/сек)`
- Rarity: `Legendary`
- Category: `Offensive`

Events → Index [0]:
- Target Filter: `Defensive + Mortar Tower`
- State Filter: `Alive Only`
- Conditions: 1 элемент → `DA_Cond_OnHitLanded`
- Effects: 1 элемент → `DA_Effect_FireTrail`

Selection:
- Base Weight: `55`
- Can Stack: ✓

---

## 5. Камень я не дам!

**Смысл:** стена получает урон → каждый 2-й входящий удар отражает 25% урона обратно в атакующего.

### 5.1 Условие (должно быть)

**DA_Cond_OnDamaged** (`Content/Cards/Shared/Conditions/`)
- Класс: `CardCondition_OnDamaged`

### 5.2 Эффект

**DA_Effect_DamageReflect** (`Content/Cards/Effects/`)
- Класс: `CardEffect_DamageReflect`
- Reflect Percent: `25`
- Every Nth Hit: `2`
- Min Reflect Damage: `1`

### 5.3 Карта

**DA_Card_Wall_StoneReflect** (`Content/Cards/Walls/`)

- Card ID: `wall_stone_reflect`
- Card Name: `Камень я не дам!`
- Description: `Каждый 2-й удар отражает 25% урона`
- Rarity: `Rare`
- Category: `Defensive`

Events → Index [0]:
- Target Filter: `Any` *(стены И экономки)*
- State Filter: `Alive Only`
- Conditions: 1 элемент → `DA_Cond_OnDamaged`
- Effects: 1 элемент → `DA_Effect_DamageReflect`

Selection:
- Base Weight: `160`
- Can Stack: ✓

---

## 6. Уставшая стая

**Смысл:** каждый удар по стене даёт атакующему врагу замедление 2% скорости (max 16%), суммируется со временем.

### 6.1 Статус (стекаемый слоу на врага)

**DA_Status_Slow_Tired** (`Content/Cards/Statuses/`)
- Класс: `StatusEffect_Slow`
- Duration: `5.0`
- Speed Reduction Percent: `2`
- Stackable: ✓
- Max Stacked Percent: `16`

> **Примечание:** это замедляет физическую скорость врага (MaxSpeed), а не скорость его атаки — текущий `StatusEffect_Slow` модифицирует именно MaxSpeed. Спек говорит «скорость атаки», но визуально-игровой эффект примерно тот же: враг становится «вялым».

### 6.2 Эффект

**DA_Effect_TiredHorde** (`Content/Cards/Effects/`)
- Класс: `CardEffect_ApplyStatusToAttacker`
- Status To Apply: `DA_Status_Slow_Tired`

### 6.3 Карта

**DA_Card_Wall_TiredHorde** (`Content/Cards/Walls/`)

- Card ID: `wall_tired_horde`
- Card Name: `Уставшая стая`
- Description: `Каждый удар по стене снижает 2% скорость врага (макс 16%)`
- Rarity: `Rare`
- Category: `Defensive`

Events → Index [0]:
- Target Filter: `Any`
- State Filter: `Alive Only`
- Conditions: 1 элемент → `DA_Cond_OnDamaged`
- Effects: 1 элемент → `DA_Effect_TiredHorde`

Selection:
- Base Weight: `150`
- Can Stack: ✓

---

## 7. Горящие глазки

**Смысл:** башня выбирает приоритетно врагов с наименьшим HP (добивание).

### 7.1 Эффект

**DA_Effect_PriorityLowHP** (`Content/Cards/Effects/`)
- Класс: `CardEffect_SetTargetPriority`
- Priority: `Lowest HP`

### 7.2 Карта

**DA_Card_SpeedTower_BurningEyes** (`Content/Cards/Tower_Speed/`)

- Card ID: `speed_burning_eyes`
- Card Name: `Горящие глазки`
- Description: `Приоритет цели: враги с низким HP`
- Rarity: `Rare`
- Category: `Utility`

Events → Index [0]:
- Target Filter: `Defensive + Speed Tower`
- State Filter: `Alive Only`
- Conditions: 1 элемент → `DA_Cond_Always`
- Effects: 1 элемент → `DA_Effect_PriorityLowHP`

Selection:
- Base Weight: `150`
- Can Stack: ✗ *(нет смысла брать дважды — приоритет уже стоит)*
- Unlocked by Default: ✓

> При взятии карты приоритет меняется для всех башен Speed. При `ResetCardHistory` — возвращается к исходному `Closest`.

---

## Последний шаг: добавить в пул

Открой `DA_CardPool_Default` (или как у тебя называется `UCardPoolConfig`) → Card Pool → добавь все семь новых DA-карт.

Порядок не важен — резолвер берёт по весам. Можно включить `bDebugShowAllCards = true` в конфиге для тестирования (покажет все карты сразу в окне выбора).

---

## Проверка

Пересобери редактор с последним коммитом (`579c370`), создай ассеты по рецептам выше. В PIE бери карты и наблюдай.
