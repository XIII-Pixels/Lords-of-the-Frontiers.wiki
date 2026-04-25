# Как создавать DA-ассет

Любой DA:

- В Content Browser → нужная папка → правая кнопка → Miscellaneous → Data Asset
- В диалоге выбрать класс (ищи по названию, например `CardCondition_Always`)
- Назвать ассет

Для Blueprint-класса:

- Правая кнопка → Blueprint Class
- В диалоге выбрать родителя (например `CardAoEField`)
- Назвать и настроить

## 1. Общие условия (создать один раз)

**Путь:** `Content/Cards/Shared/Conditions/`

| Имя | Класс | Поля |
|---|---|---|
| DA_Cond_Always | CardCondition_Always | (нет полей) |
| DA_Cond_OnAttackFired | CardCondition_OnAttackFired | — |
| DA_Cond_OnBeforeAttackFire | CardCondition_OnBeforeAttackFire | — |
| DA_Cond_OnTargetChanged | CardCondition_OnTargetChanged | — |
| DA_Cond_OnHitLanded | CardCondition_OnHitLanded | — |
| DA_Cond_OnKillLanded | CardCondition_OnKillLanded | — |
| DA_Cond_OnMiss | CardCondition_OnMiss | — |
| DA_Cond_OnDamaged | CardCondition_OnDamaged | — |
| DA_Cond_OnRuined | CardCondition_OnRuined | — |
| DA_Cond_OnAuraTick | CardCondition_OnAuraTick | — |
| DA_Cond_AfterN3Shots | CardCondition_AfterNShots | N = 3 |
| DA_Cond_AfterN5Shots | CardCondition_AfterNShots | N = 5 |
| DA_Cond_AfterN6Shots | CardCondition_AfterNShots | N = 6 |
| DA_Cond_OwnerLowHP40 | CardCondition_OwnerLowHP | ThresholdPercent = 40 |
| DA_Cond_TargetLowHP40 | CardCondition_TargetLowHP | ThresholdPercent = 40 |
| DA_Cond_TargetHasBurn | CardCondition_TargetHasStatus | RequiredStatus = DA_Status_Burn_4s_2dmg (см. ниже) |
| DA_Cond_TargetHasSlow | CardCondition_TargetHasStatus | RequiredStatus = DA_Status_Slow_4s_45pct |

## 2. Статус-эффекты (создать один раз)

**Путь:** `Content/Cards/Shared/Statuses/`

### Burn (поджоги)

| Имя | Класс | Поля |
|---|---|---|
| DA_Status_Burn_4s_2dmg | StatusEffect_Burn | Duration = 4.0, DamagePerTick = 2, TickInterval = 1.0 |
| DA_Status_Burn_5s_1dmg | StatusEffect_Burn | Duration = 5.0, DamagePerTick = 1, TickInterval = 1.0 |
| DA_Status_Burn_6s_3dmg | StatusEffect_Burn | Duration = 6.0, DamagePerTick = 3, TickInterval = 1.0 |
| DA_Status_Burn_3s_1dmg | StatusEffect_Burn | Duration = 3.0, DamagePerTick = 1, TickInterval = 1.0 |
| DA_Status_Burn_1s_1dmg | StatusEffect_Burn | Duration = 1.0, DamagePerTick = 1, TickInterval = 1.0 |

### Slow — движение

| Имя | Класс | Поля |
|---|---|---|
| DA_Status_Slow_2s_32pct | StatusEffect_Slow | Duration = 2.0, SpeedReductionPercent = 32 |
| DA_Status_Slow_4s_45pct | StatusEffect_Slow | Duration = 4.0, SpeedReductionPercent = 45 |
| DA_Status_Slow_5s_15pct | StatusEffect_Slow | Duration = 5.0, SpeedReductionPercent = 15 |
| DA_Status_Slow_CatCold | StatusEffect_Slow | Duration = 7.0, SpeedReductionPercent = 5, bStackable = ✓, MaxStackedPercent = 20 |

### AttackSlow — скорость атаки (для Уставшей стаи)

| Имя | Класс | Поля |
|---|---|---|
| DA_Status_AttackSlow_Tired | StatusEffect_AttackSlow | Duration = 5.0, AttackSpeedReductionPercent = 2, bStackable = ✓, MaxStackedPercent = 16 |

## 3. BP классы (создать один раз)

### BP_CardFeedbackPopup (для визуального фидбека)

**Путь:** `Content/Cards/Shared/Feedback/`

- Blueprint Class → родитель `CardFeedbackPopup` → имя `BP_CardFeedbackPopup`
- Открыть → Class Defaults:
  - Widget Class = `WBP_CardFeedbackIcon` (сначала создай WBP как описано ранее)
  - Widget Draw Size = (X=128, Y=128)
- В `BP_DefaultGameInstance` → Class Defaults → Card Feedback Popup Class = `BP_CardFeedbackPopup`

### BP_CardFireTrail (для Огненного следа)

**Путь:** `Content/Cards/Shared/Fields/`

- Blueprint Class → родитель `CardAoEField` → имя `BP_CardFireTrail`
- Открыть → Viewport → добавить Niagara Component (или Particle) с огневым VFX (если есть)
- Save/Compile

## 4. Общие эффекты (создать один раз)

**Путь:** `Content/Cards/Shared/Effects/`

### Stat-модификаторы (Common-карты)

Все `CardEffect_StatModifier`:

| Имя | Поля |
|---|---|
| DA_Effect_Damage_plus2 | StatName = AttackDamage_, Delta = 2 |
| DA_Effect_Damage_plus3 | StatName = AttackDamage_, Delta = 3 |
| DA_Effect_Damage_plus4 | StatName = AttackDamage_, Delta = 4 |
| DA_Effect_Damage_plus5 | StatName = AttackDamage_, Delta = 5 |
| DA_Effect_Damage_plus7 | StatName = AttackDamage_, Delta = 7 |
| DA_Effect_MaxHP_plus8 | StatName = MaxHealth_, Delta = 8 |
| DA_Effect_AtkSpeed_10 | StatName = AttackCooldown_, Delta = -0.10 |
| DA_Effect_AtkSpeed_15 | StatName = AttackCooldown_, Delta = -0.15 |
| DA_Effect_AtkSpeed_20 | StatName = AttackCooldown_, Delta = -0.20 |
| DA_Effect_Crit_plus8 | StatName = CritChance_, Delta = 8 |
| DA_Effect_Crit_plus12 | StatName = CritChance_, Delta = 12 |
| DA_Effect_Crit_plus15 | StatName = CritChance_, Delta = 15 |
| DA_Effect_Crit_plus20 | StatName = CritChance_, Delta = 20 |
| DA_Effect_Crit_plus25 | StatName = CritChance_, Delta = 25 |
| DA_Effect_CritDmg_plus10 | StatName = CritDamageBonus_, Delta = 10 |
| DA_Effect_CritDmg_plus12 | StatName = CritDamageBonus_, Delta = 12 |
| DA_Effect_CritDmg_plus18 | StatName = CritDamageBonus_, Delta = 18 |
| DA_Effect_CritDmg_plus25 | StatName = CritDamageBonus_, Delta = 25 |
| DA_Effect_CritDmg_plus35 | StatName = CritDamageBonus_, Delta = 35 |

## 5. Общие Common-карты (все башни)

**Шаблон карты:**

- Класс: `CardDataAsset`
- Rarity = Common, Can Stack = ✓, Unlocked by Default = ✓
- Events[0]:
  - Target Filter → Building Type: Defensive (Towers) (без DefensiveTowerTypes)
  - State Filter: Alive Only
  - Conditions: `[DA_Cond_Always]`
  - Effects: `[нужный]`

**Путь:** `Content/Cards/Common/Global/`

| Имя карты | Card ID | Card Name | BaseWeight | Effect |
|---|---|---|---|---|
| DA_Card_MurSila | mur_sila | Мур Сила | 710 | DA_Effect_Damage_plus2 |
| DA_Card_MurSpeed | mur_speed | Мурскорость | 420 | DA_Effect_AtkSpeed_10 |
| DA_Card_LifeForCats | life_for_cats | Жизнь за Котов! | 720 | DA_Effect_MaxHP_plus8 |
| DA_Card_SharpEye | sharp_eye | Меткий глаз | 670 | DA_Effect_Crit_plus8 |
| DA_Card_RaggedWound | ragged_wound | Рваная рана | 750 | DA_Effect_CritDmg_plus12 |

## 6. Common-карты по башням

**Общее:** в `Events[0].TargetFilter`:

- Building Type: Defensive (Towers)
- Defensive Tower Types: 1 элемент = нужная башня
- Условия/эффекты как выше

### 6.1 Скоростная (Speed Tower)

**Путь:** `Content/Cards/Tower_Speed/`

| Карта | CardID | Weight | Effect |
|---|---|---|---|
| DA_Card_Speed_Claws | speed_claws | 830 | DA_Effect_Damage_plus3 |
| DA_Card_Speed_Paws | speed_paws | 450 | DA_Effect_AtkSpeed_10 |
| DA_Card_Speed_Crit | speed_crit | 860 | DA_Effect_Crit_plus15 |
| DA_Card_Speed_CritDmg | speed_critdmg | 800 | DA_Effect_CritDmg_plus25 |

### 6.2 Снайперская (Sniper Tower)

**Путь:** `Content/Cards/Tower_Sniper/`

| Карта | CardID | Weight | Effect |
|---|---|---|---|
| DA_Card_Sniper_Dmg | sniper_dmg | 620 | DA_Effect_Damage_plus4 |
| DA_Card_Sniper_Speed | sniper_speed | 550 | DA_Effect_AtkSpeed_20 |
| DA_Card_Sniper_Crit | sniper_crit | 740 | DA_Effect_Crit_plus20 |
| DA_Card_Sniper_CritDmg | sniper_critdmg | 760 | DA_Effect_CritDmg_plus35 |

### 6.3 Магическая (Magic Tower)

**Путь:** `Content/Cards/Tower_Magic/`

| Карта | CardID | Weight | Effect |
|---|---|---|---|
| DA_Card_Magic_Dmg | magic_dmg | 760 | DA_Effect_Damage_plus7 |
| DA_Card_Magic_Speed | magic_speed | 710 | DA_Effect_AtkSpeed_15 |
| DA_Card_Magic_Crit | magic_crit | 690 | DA_Effect_Crit_plus25 |
| DA_Card_Magic_CritDmg | magic_critdmg | 780 | DA_Effect_CritDmg_plus10 |

### 6.4 Мортирная (Mortar Tower)

**Путь:** `Content/Cards/Tower_Mortar/`

| Карта | CardID | Weight | Effect |
|---|---|---|---|
| DA_Card_Mortar_Dmg | mortar_dmg | 850 | DA_Effect_Damage_plus5 |
| DA_Card_Mortar_Speed | mortar_speed | 650 | DA_Effect_AtkSpeed_15 |
| DA_Card_Mortar_Crit | mortar_crit | 750 | DA_Effect_Crit_plus12 |
| DA_Card_Mortar_CritDmg | mortar_critdmg | 780 | DA_Effect_CritDmg_plus18 |

## 7. Rare/Legendary карты

### 7.1 Скоростная башня

#### Вжик-вжик (220)

**Эффект:**
`DA_Effect_StackSpeedOnShot` (`Content/Cards/Tower_Speed/Effects/`):

- Класс: `CardEffect_StackingBuff`
- StatName = AttackCooldown_
- StepPerTrigger = -0.1
- MaxAccumulated = 0.3
- bResetOnTargetChange = ✓

**Карта:**
`DA_Card_Speed_WhizWhiz` (`Content/Cards/Tower_Speed/`):

- Rarity: Rare
- BaseWeight: 220
- Events: 2 элемента
- Events[0]: TargetFilter Defensive + Speed, StateFilter Alive, Conditions `[OnAttackFired]`, Effects `[DA_Effect_StackSpeedOnShot]`
- Events[1]: тот же фильтр, Conditions `[OnTargetChanged]`, Effects `[DA_Effect_StackSpeedOnShot]` (для reset)

#### Раздвоенный коготь (200)

**Эффект:**
`DA_Effect_ExtraProj_1x100`:

- Класс: `CardEffect_SpawnExtraProjectile`
- ExtraProjectileCount = 1, DamageMultiplier = 1.0

**Карта:**
`DA_Card_Speed_SplitClaw`:

- Rarity: Rare, Weight: 200
- Events[0]: Conditions `[OnAttackFired, AfterN5Shots]`, Effects `[DA_Effect_ExtraProj_1x100]`

#### Стеночный вампир (180)

**Эффект:**
`DA_Effect_HealClosestWall_2`:

- Класс: `CardEffect_HealNeighborWalls`
- Radius = 150, HealAmount = 2, bHealClosestOnly = ✓

**Карта:**
`DA_Card_Speed_WallVampire`:

- Rarity: Rare, Weight: 180
- Events[0]: Conditions `[OnHitLanded]`, Effects `[DA_Effect_HealClosestWall_2]`

#### Горящие глазки (150)

**Эффект:**
`DA_Effect_PriorityLowHP`:

- Класс: `CardEffect_SetTargetPriority`
- Priority = Lowest HP

**Карта:**
`DA_Card_Speed_BurningEyes`:

- Rarity: Rare, Weight: 150, Can Stack: ✗
- Events[0]: Conditions `[DA_Cond_Always]`, Effects `[DA_Effect_PriorityLowHP]`

#### Огненный чих (45)

**Эффект:**
`DA_Effect_ApplyBurn_4s_2dmg`:

- Класс: `CardEffect_ApplyStatus`
- StatusToApply = DA_Status_Burn_4s_2dmg

**Карта:**
`DA_Card_Speed_FireSneeze`:

- Rarity: Legendary, Weight: 45
- Events[0]: Conditions `[OnAttackFired, AfterN6Shots]`, Effects `[DA_Effect_ApplyBurn_4s_2dmg]`

#### Эффект скорострела (20)

**Эффект:**
`DA_Effect_AuraSpeedPerSlowed`:

- Класс: `CardEffect_AuraStacker`
- StatName = AttackCooldown_
- StepPerEnemy = -0.025, MaxAccumulated = 0.125
- RequiredStatus = DA_Status_Slow_4s_45pct
- Radius = 0 (=AttackRange башни)

**Карта:**
`DA_Card_Speed_RapidFire`:

- Rarity: Legendary, Weight: 20
- Events[0]: Conditions `[OnAuraTick]`, Effects `[DA_Effect_AuraSpeedPerSlowed]`

### 7.2 Снайперская башня

#### Звериный гнев (210)

**Эффект:**
`DA_Effect_StackDmgOnShot`:

- Класс: `CardEffect_StackingBuff`
- StatName = AttackDamage_, StepPerTrigger = 1, MaxAccumulated = 5 (→ базовая 28, +25% ≈ +7, подстрой)
- bResetOnTargetChange = ✓

**Карта:**
`DA_Card_Sniper_BeastRage`:

- Rarity: Rare, Weight: 210
- Events[0]: Conditions `[OnAttackFired]`, Effects `[DA_Effect_StackDmgOnShot]`
- Events[1]: Conditions `[OnTargetChanged]`, Effects `[DA_Effect_StackDmgOnShot]` (для reset)

#### Инстинкт хищника (210)

**Эффект:**
`DA_Effect_PrimeDmg_35`:

- Класс: `CardEffect_PrimeNextShotDamageBonus`
- DamageBonusPercent = 35

**Карта:**
`DA_Card_Sniper_PredatorInstinct`:

- Rarity: Rare, Weight: 210
- Events[0]: Conditions `[OnBeforeAttackFire, TargetLowHP40]`, Effects `[DA_Effect_PrimeDmg_35]`

#### Фирменный удар (190)

**Эффект:**
`DA_Effect_ExtraProj_1x3`:

- Класс: `CardEffect_SpawnExtraProjectile`
- ExtraProjectileCount = 1, DamageMultiplier = 3.0

**Карта:**
`DA_Card_Sniper_Signature`:

- Rarity: Rare, Weight: 190
- Events[0]: Conditions `[OnAttackFired, AfterN6Shots]`, Effects `[DA_Effect_ExtraProj_1x3]`

#### Фейерверк смерти (40)

**Эффект:**
`DA_Effect_KillExplosion_Sniper`:

- Класс: `CardEffect_AoEExplosion`
- Radius = 150, Damage = 0, DamageMultiplierOfOwner = 0.65
- StatusToApply = DA_Status_Slow_2s_32pct
- CenterOrigin = Event Instigator

**Карта:**
`DA_Card_Sniper_DeathFireworks`:

- Rarity: Legendary, Weight: 40
- Events[0]: Conditions `[OnKillLanded]`, Effects `[DA_Effect_KillExplosion_Sniper]`

#### Тихоходная смерть (30)

**Эффект:**
`DA_Effect_PrimeDmg_30`:

- Класс: `CardEffect_PrimeNextShotDamageBonus`
- DamageBonusPercent = 30

**Карта:**
`DA_Card_Sniper_SlowDeath`:

- Rarity: Legendary, Weight: 30
- Events[0]: Conditions `[OnBeforeAttackFire, TargetHasSlow]`, Effects `[DA_Effect_PrimeDmg_30]`

#### Огненный азарт (30)

**Эффект:**
`DA_Effect_StackSpeedOnBurning`:

- Класс: `CardEffect_StackingBuff`
- StatName = AttackCooldown_, StepPerTrigger = -0.025, MaxAccumulated = 0.125
- bResetOnTargetChange = ✓

**Карта:**
`DA_Card_Sniper_FireExcitement`:

- Rarity: Legendary, Weight: 30
- Events[0]: Conditions `[OnAttackFired, TargetHasBurn]`, Effects `[DA_Effect_StackSpeedOnBurning]`
- Events[1]: Conditions `[OnTargetChanged]`, Effects `[DA_Effect_StackSpeedOnBurning]`

### 7.3 Магическая башня

#### Колдовской ритм (250)

**Эффект:**
`DA_Effect_StackDmg_N6`:

- Класс: `CardEffect_StackingBuff`
- StatName = AttackDamage_, StepPerTrigger = 1, MaxAccumulated = 3
- bResetOnTargetChange = ✓

**Карта:**
`DA_Card_Magic_WizardRhythm`:

- Rarity: Rare, Weight: 250
- Events[0]: Conditions `[OnAttackFired, AfterN6Shots]`, Effects `[DA_Effect_StackDmg_N6]`
- Events[1]: Conditions `[OnTargetChanged]`, Effects `[DA_Effect_StackDmg_N6]`

#### Кошачий холод (60)

**Эффект:**
`DA_Effect_ApplySlow_CatCold`:

- Класс: `CardEffect_ApplyStatus`
- StatusToApply = DA_Status_Slow_CatCold (стекаемый)

**Карта:**
`DA_Card_Magic_CatCold`:

- Rarity: Legendary, Weight: 60
- Events[0]: Conditions `[OnAttackFired, AfterN5Shots]`, Effects `[DA_Effect_ApplySlow_CatCold]`

#### Пиромания стаи (35)

**Эффект:**
`DA_Effect_KillExplosion_Burn`:

- Класс: `CardEffect_AoEExplosion`
- Radius = 150, Damage = 0, DamageMultiplierOfOwner = 0
- StatusToApply = DA_Status_Burn_3s_1dmg
- CenterOrigin = Event Instigator

**Карта:**
`DA_Card_Magic_Pyromania`:

- Rarity: Legendary, Weight: 35
- Events[0]: Conditions `[OnKillLanded, TargetHasBurn]`, Effects `[DA_Effect_KillExplosion_Burn]`

#### Медленная смерть (35)

**Эффект:**
`DA_Effect_KillExplosion_SlowDeath`:

- Класс: `CardEffect_AoEExplosion`
- Radius = 150, Damage = 0, DamageMultiplierOfOwner = 0
- StatusToApply = DA_Status_Slow_5s_15pct
- CenterOrigin = Owner Building (по радиусу башни, не цели)

**Карта:**
`DA_Card_Magic_SlowDeath`:

- Rarity: Legendary, Weight: 35
- Events[0]: Conditions `[OnKillLanded, TargetHasSlow]`, Effects `[DA_Effect_KillExplosion_SlowDeath]`

#### Эффектный Мурфект (30)

**Эффекты (два):**

`DA_Effect_AuraSpeedBurn_6`:

- `CardEffect_AuraStacker`
- StatName = AttackCooldown_, StepPerEnemy = -0.03, MaxAccumulated = 0.18
- RequiredStatus = DA_Status_Burn_4s_2dmg
- Radius = 0

`DA_Effect_AuraSpeedSlow_6`:

- `CardEffect_AuraStacker`
- То же, но RequiredStatus = DA_Status_Slow_4s_45pct

**Карта:**
`DA_Card_Magic_Muurfect`:

- Rarity: Legendary, Weight: 30
- Events[0]: Conditions `[OnAuraTick]`, Effects `[DA_Effect_AuraSpeedBurn_6]`
- Events[1]: Conditions `[OnAuraTick]`, Effects `[DA_Effect_AuraSpeedSlow_6]`

Эффект (новый)
DA_Effect_StickySleep_Stacks:

Класс: CardEffect_StackingPrimeDamageBonus
Step Per Stack Percent = 2
Max Stacks = 6 (итого max +12%)
bResetOnTargetChange = ✓
Карта DA_Card_Magic_StickySleep
3 события (стак / применение / сброс):

Events[0] — стак при попадании по замедленному:

TargetFilter: Defensive + Magic
Conditions: [OnHitLanded, TargetHasSlow] (или TargetHasSlow с StatusKind=AnySlow)
Effects: [DA_Effect_StickySleep_Stacks]
Events[1] — применение бонуса перед каждым следующим выстрелом:

TargetFilter: Defensive + Magic
Conditions: [OnBeforeAttackFire]
Effects: [DA_Effect_StickySleep_Stacks]
Events[2] — сброс на смене цели:

TargetFilter: Defensive + Magic
Conditions: [OnTargetChanged]
Effects: [DA_Effect_StickySleep_Stacks]

### 7.4 Мортирная башня

#### Раздутый ком (200)

**Эффект:**
`DA_Effect_OneShotSplash_N3`:

- `CardEffect_OneShotStatModifier`
- StatName = SplashRadius_, Delta = 75, ApplyEveryN = 3

**Карта:**
`DA_Card_Mortar_BloatedLump`:

- Rarity: Rare, Weight: 200
- Events[0]: Conditions `[OnAttackFired]`, Effects `[DA_Effect_OneShotSplash_N3]`

#### Осколочная шерсть (220)

**Эффект:**
`DA_Effect_Shrapnel_4x135`:

- `CardEffect_SpawnExtraProjectile`
- ExtraProjectileCount = 4, DamageMultiplier = 1.35

**Карта:**
`DA_Card_Mortar_Shrapnel`:

- Rarity: Rare, Weight: 220
- Events[0]: Conditions `[OnHitLanded, AfterN3Shots]`, Effects `[DA_Effect_Shrapnel_4x135]`

#### Огненный след (55)

**Эффект:**
`DA_Effect_FireTrail`:

- `CardEffect_SpawnAoEField`
- FieldClass = BP_CardFireTrail
- Radius = 150, Duration = 5, TickInterval = 1
- DamagePerTick = 2, StatusPerTick = None (или DA_Status_Burn_1s_1dmg если хочешь поджог)
- CenterOrigin = Event Instigator

**Карта:**
`DA_Card_Mortar_FireTrail`:

- Rarity: Legendary, Weight: 55
- Events[0]: Conditions `[OnHitLanded]`, Effects `[DA_Effect_FireTrail]`

#### Обидчивый котик (40)

**Эффект:**
`DA_Effect_StackDmgOnMiss`:

- `CardEffect_StackingBuff`
- StatName = AttackDamage_, StepPerTrigger = 1, MaxAccumulated = 5
- bResetOnTargetChange = ✓

**Карта:**
`DA_Card_Mortar_SulkyKitty`:

- Rarity: Legendary, Weight: 40
- Events[0]: Conditions `[OnMiss]`, Effects `[DA_Effect_StackDmgOnMiss]`
- Events[1]: Conditions `[OnTargetChanged]`, Effects `[DA_Effect_StackDmgOnMiss]`

#### Огненные оковы (35)

**Эффект:**
`DA_Effect_ApplySlow_4s_45pct`:

- `CardEffect_ApplyStatus`
- StatusToApply = DA_Status_Slow_4s_45pct

**Карта:**
`DA_Card_Mortar_FireChains`:

- Rarity: Legendary, Weight: 35
- Events[0]: Conditions `[OnHitLanded, TargetHasBurn]`, Effects `[DA_Effect_ApplySlow_4s_45pct]`

#### Вечерний огонек (35)

**Эффект:**
`DA_Effect_ApplyBurn_6s_3dmg`:

- `CardEffect_ApplyStatus`
- StatusToApply = DA_Status_Burn_6s_3dmg

**Карта:**
`DA_Card_Mortar_EveningLight`:

- Rarity: Legendary, Weight: 35
- Events[0]: Conditions `[OnHitLanded, TargetHasSlow]`, Effects `[DA_Effect_ApplyBurn_6s_3dmg]`

#### Чем больше, тем быстрее (30)

**Эффекты (два):**

`DA_Effect_AuraSpeedBurn_5`:

- `CardEffect_AuraStacker`
- StatName = AttackCooldown_, StepPerEnemy = -0.025, MaxAccumulated = 0.125
- RequiredStatus = DA_Status_Burn_4s_2dmg, Radius = 0

`DA_Effect_AuraSpeedSlow_5`:

- То же, RequiredStatus = DA_Status_Slow_4s_45pct

**Карта:**
`DA_Card_Mortar_MoreFaster`:

- Rarity: Legendary, Weight: 30
- Events[0]: Conditions `[OnAuraTick]`, Effects `[DA_Effect_AuraSpeedBurn_5]`
- Events[1]: Conditions `[OnAuraTick]`, Effects `[DA_Effect_AuraSpeedSlow_5]`

### 7.5 Руины и стены

Все эти карты:

- TargetFilter.BuildingType = Any
- StateFilter = Any

#### Кошачья мстя (180)

**Эффект:**
`DA_Effect_RuinExplosion_25`:

- `CardEffect_AoEExplosion`
- Radius = 150, Damage = 25, DamageMultiplierOfOwner = 0
- StatusToApply = None
- CenterOrigin = Owner Building

**Карта:**
`DA_Card_Wall_CatRevenge`:

- Rarity: Rare, Weight: 180
- Events[0]: Conditions `[OnRuined]`, Effects `[DA_Effect_RuinExplosion_25]`

#### Острые руины (170)

**Эффект:**
`DA_Effect_RuinAura_Dmg1`:

- `CardEffect_RuinAura`
- Radius = 150, DamagePerTick = 1, StatusToApply = None

**Карта:**
`DA_Card_Wall_SharpRuins`:

- Rarity: Rare, Weight: 170
- Events[0]: Conditions `[OnAuraTick]`, Effects `[DA_Effect_RuinAura_Dmg1]`

#### Камень я не дам! (160)

**Эффект:**
`DA_Effect_DamageReflect`:

- `CardEffect_DamageReflect`
- ReflectPercent = 25, EveryNthHit = 2, MinReflectDamage = 1

**Карта:**
`DA_Card_Wall_StoneReflect`:

- Rarity: Rare, Weight: 160
- Events[0]: Conditions `[OnDamaged]`, Effects `[DA_Effect_DamageReflect]`

#### Уставшая стая (150)

**Эффект:**
`DA_Effect_TiredHorde`:

- `CardEffect_ApplyStatusToAttacker`
- StatusToApply = DA_Status_AttackSlow_Tired

**Карта:**
`DA_Card_Wall_TiredHorde`:

- Rarity: Rare, Weight: 150
- Events[0]: Conditions `[OnDamaged]`, Effects `[DA_Effect_TiredHorde]`

#### Прощальная искра (45)

**Эффект:**
`DA_Effect_RuinAura_Burn`:

- `CardEffect_RuinAura`
- Radius = 150, DamagePerTick = 0
- StatusToApply = DA_Status_Burn_5s_1dmg

**Карта:**
`DA_Card_Wall_PartingSpark`:

- Rarity: Legendary, Weight: 45
- Events[0]: Conditions `[OnAuraTick]`, Effects `[DA_Effect_RuinAura_Burn]`

#### Морозные обломки (45)

**Эффект:**
`DA_Effect_RuinAura_Slow`:

- `CardEffect_RuinAura`
- Radius = 150, DamagePerTick = 0
- StatusToApply = DA_Status_Slow_5s_15pct

**Карта:**
`DA_Card_Wall_FrostRemains`:

- Rarity: Legendary, Weight: 45
- Events[0]: Conditions `[OnAuraTick]`, Effects `[DA_Effect_RuinAura_Slow]`

## 8. Пул карт

`DA_CardPool_Default` (`Content/Cards/`):

- Класс: `CardPoolConfig`
- CardPool: добавить все созданные `DA_Card_*`
- StartingCards: пусто (или стартовые эффекты)
- CardsToOffer = 3, CardsToSelect = 1
- bDebugShowAllCards = false (на тестах можешь включить)

В `BP_MainGameMode` → выставить CardPoolConfig = `DA_CardPool_Default`.
