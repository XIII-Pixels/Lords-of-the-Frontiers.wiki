# Doc - Cards: VFX

Гайд по визуалу карточных эффектов. Покрывает:

- Из чего состоит VFX-конфиг (`FCardVisualConfig`).
- Как создавать VFX-DA и привязывать их к эффектам.
- Поля `FCardNiagaraSpec` / `FCardIconSpec` / `FCardOverlayMaterialSpec`.
- Семантику `Anchor` (где спавнить) в разных контекстах.
- Семантику `Loop` (one-shot vs sticky) и StateFilter-синк.
- Скейл: трансформ + User-параметр Niagara.
- Поля на земле (`ACardAoEField`) и автоскейл под `Radius`.
- Диагностику и типовые косяки.

> Гайд по созданию самих эффектов карт - [[Doc-Cards-Creating-Effects]].

---

## 1. Папки и нейминги

| Что | Папка | Префикс |
|---|---|---|
| VFX-пресет | `Content/Cards/DataVFX/` | `DA_VFX_<Theme>_<Detail>` |
| BP лужи/облака на земле | `Content/Cards/AoEFields/` | `BP_AoEField_<Theme>` |
| Niagara System | `Content/VFX/Niagara/Cards/` (или своё дерево) | `NS_<Theme>_<Variant>` |
| Иконка статуса/попапа | `Content/UI/Icons/Cards/` | `T_Icon_<Status>_<Variant>` |

**Правила:**

- Один DA = один VFX-пресет. Если у Burn-статусов трёх башен разный
  визуал - это **три разных** `DA_VFX_Burn_*`, не один общий.
- Если визуал РОВНО одинаковый между эффектами - переиспользуй один DA,
  это и есть смысл выделения.
- Никаких русских символов и пробелов в именах ассетов. Локализация
  только в полях `DisplayName` / `Description`.

---

## 2. Создание `DA_VFX_*`

`Content Browser → Right Click → Miscellaneous → Data Asset →`
**Card VFX**.

Положи в `Content/Cards/VFX/`, назови по шаблону
`DA_VFX_<Theme>_<Detail>`. Примеры:

- `DA_VFX_FireExplosion` - взрыв.
- `DA_VFX_BurnLoop` - sticky-огонёк на враге пока горит.
- `DA_VFX_BurnImpact` - короткая вспышка при наложении Burn.
- `DA_VFX_RuinAuraLoop` - sticky-туман на руинах.
- `DA_VFX_SlowMist` - sticky-облачко на замедленном.

Внутри DA - один `FCardVisualConfig` с тремя массивами:

| Подсекция | Что туда |
|---|---|
| **Niagara-эффекты** (`Niagaras`) | Список Niagara-спеков. Можно несколько (вспышка на стволе + взрыв в точке). |
| **Иконки** (`Icons`) | UI-иконки над целью/источником: всплывающие (popup) или постоянные (sticky). |
| **Оверлей** (`Overlay`) | Материал-оверлей на меш (мерцание, заморозка). Только sticky. |

---

## 3. Привязка VFX к эффекту

`UCardEffect` и `UStatusEffectDef` имеют **два** поля для визуала:

| Поле | Когда |
|---|---|
| `VFX (DA)` - `TObjectPtr<UCardVFXAsset>` | **Предпочтительно.** Один DA, много эффектов. Поправил в одном месте - поменялось везде. |
| `Встроенный VisualConfig (legacy)` | Только для старых ассетов с inline-конфигом. Для новых эффектов не используй. |

Резолвер всегда дёргает `GetVisualConfig()`: если `VFX` задан, берётся
он; иначе - inline. Прямых обращений к полю `VisualConfig` в коде нет.

**Workflow:**

1. Создал `DA_VFX_FireExplosion`, заполнил `Niagaras` / `Icons`.
2. В `DA_Effect_AoEExplosion_Sniper.VFX` назначил
   `DA_VFX_FireExplosion`. Inline-поле оставил пустым.
3. То же самое для `DA_Effect_AoEExplosion_Mage` - один и тот же
   `DA_VFX_FireExplosion`. Дизайнер правит цвет/частицы в одном
   месте, обе карты обновляются.

---

## 4. `FCardNiagaraSpec` - детально

| Поле | Тип | Что задаёт |
|---|---|---|
| `Niagara-система` | `TSoftObjectPtr<UNiagaraSystem>` | Сам ассет. Загружается через `LoadSynchronous` на первом спавне. |
| `Где играть` | `ECardVisualTarget` | Anchor - на каком актёре спавнить. См. раздел 5. |
| `Зациклить` | `bool` | One-shot vs sticky. См. раздел 6. |
| `Задержка (сек)` | `float` | Через сколько секунд после триггера спавнить. Полезно для синка с анимацией / звуком. |
| `Смещение позиции` | `FVector` | Локальное смещение от точки спавна. |
| `Масштаб` | `FVector` | Трансформ-скейл компонента + значение для User-параметра. См. раздел 7. |
| `Имя User-параметра для масштаба` | `FName`, дефолт `Scale_FX` | Имя float User-параметра внутри Niagara, в который записать `Scale.X` при спавне. Пусто - не пробрасывать. Префикс `User.` добавляется автоматически. |
| `Прикреплять к актёру` | `bool` | `true` - `SpawnSystemAttached` к корню/SkeletalMesh носителя (двигается вместе с актёром). `false` - `SpawnSystemAtLocation` в мире (стоит на месте). |
| `Привязать к скелетному мешу` | `bool` | Если `Прикреплять к актёру=on` и у носителя есть `USkeletalMeshComponent`, аттач идёт к нему - нужно для эмиттеров с Sample Skeletal Mesh data interface. Если меша нет - fallback к root. |

---

## 5. Anchor - где спавнить визуал

Поле `Где играть` (enum `ECardVisualTarget`) определяет, на каком
актёре висит спавн. Значения:

| Значение | Что значит |
|---|---|
| `Не показывать` | Скип спавна. |
| `На носителе эффекта` | Спавн на «основном» актёре эффекта. |
| `На цели` | Спавн на «вторичном» актёре эффекта. |
| `На носителе и цели` | Два спавна, на обоих. |

**Семантика «носитель» / «цель» зависит от того, кто запускает визуал:**

| Контекст | Носитель | Цель |
|---|---|---|
| Карта на башне, триггер `HitLanded` / `KillLanded` | башня (источник выстрела) | жертва (враг, по которому попали / которого убили) |
| Карта на стене, триггер `Damaged` | стена | атакующий (instigator урона) |
| `UCardEffect_AoEExplosion` (после Execute) | башня | жертва-центр AoE (`EventInstigator`). Визуал отыграется один раз - в центре, через дефолтный диспатчер. |
| Статус на враге (Burn, Slow, ...) | сам враг с этим статусом | пусто |
| `UCardEffect_SpawnAoEField` | поле (`ACardAoEField`) | пусто (визуал поля живёт внутри BP, а не в spec) |

**Практика:**

- Для «вспышка на стволе башни» при выстреле → `На носителе эффекта`.
- Для «инпакт на враге, по которому попали» → `На цели`.
- Для статуса Burn на враге → `На носителе эффекта` (носитель = горящий
  враг).
- Для AoE-взрыва, который хочешь видеть в точке взрыва → `На цели`
  (цель = жертва-центр).

---

## 6. Loop - one-shot vs sticky

Чекбокс `Зациклить` **полностью меняет смысл** спека:

| `Зациклить` | Когда спавн | Что играет | Время жизни |
|---|---|---|---|
| **off** | На каждом срабатывании триггера (HitLanded, KillLanded, ...). | Niagara один раз, потом сама умирает. | Длительность системы (autoDestroy). |
| **on** | Один раз при регистрации эффекта на хосте. | Niagara крутится в цикле. | Пока карта-источник активна. Останавливается при revert / unregister. |

Поэтому:

- «Бах при выстреле / убийстве» - `Loop = off`.
- «Тлеющий огонёк на горящем враге» - `Loop = on`.
- «Аура под башней» - `Loop = on`.

**Sticky + StateFilter:**

Если у `FCardEvent.StateFilter` стоит `Destroyed Only` (или `Alive Only`),
sticky-визуал автоматически:

- стартует при переходе в нужное состояние (через `OnBuildingDied` /
  `OnBuildingRestored`).
- гасится при выходе из состояния.

Это сделано в `UCardEffectHostComponent::SyncStickyForRecord`. Для
дизайнера прозрачно - просто настраиваешь `StateFilter` на событии
карты, sticky сам подстраивается.

---

## 7. Scale - трансформ и User-параметр

Поле `Масштаб` (`FVector`) работает в двух местах одновременно:

### 7.1. Трансформ компонента

- При `Прикреплять к актёру = on` → `component->SetRelativeScale3D(Scale)`.
- При `Прикреплять к актёру = off` → `Scale` пробрасывается в
  `SpawnSystemAtLocation` как параметр.

Трансформ-скейл раздвигает позиции частиц, но **сам по себе не меняет
размер спрайтов**.

### 7.2. User-параметр Niagara

После спавна `Scale.X` записывается в float User-параметр с именем
`ScaleUserParameter` (дефолт `Scale_FX`).

Если внутри Niagara System в эмиттерах размеры спрайтов / мешей
ссылаются на этот User-параметр - они физически масштабируются.

### 7.3. Лучшая практика для Niagara-ассета

Чтобы скейл действительно работал, **внутри каждого эмиттера**:

1. В стеке `Particle Update` → `+` → **Scale Sprite Size**
   (для спрайтов) или **Scale Mesh Size** (для мешей).
2. В поле `Scale Factor` → стрелка вниз → **Link Inputs** →
   `Engine.Owner.Scale.X`.

Тогда базовый размер каждой частицы умножится на скейл компонента -
эффект ровно отскейлится.

Если предпочитаешь User-параметр (например динамика интенсивности,
не привязанная к трансформу) - линкуй `Scale Factor` к
`User.Scale_FX`, и наш авто-проброс будет работать.

### 7.4. Имя User-параметра

Дефолт - `Scale_FX`. Если в ассете параметр называется иначе
(например `User.SizeMultiplier`), пропиши его имя в поле
`Имя User-параметра для масштаба`. Префикс `User.` добавлять не
обязательно - добавится сам.

Если параметра в ассете нет - `SetVariableFloat` молча игнорирует,
ничего не ломается.

---

## 8. Иконки - `FCardIconSpec`

UI-иконки рендерятся через `ACardFeedbackPopup` (всплывающая) или
`ACardIconStrip` (sticky-полоска иконок над актёром).

| Поле | Тип | Что задаёт |
|---|---|---|
| `Иконка` | `TSoftObjectPtr<UTexture2D>` | Сама текстура. |
| `Где показывать` | `ECardVisualTarget` | Anchor. Семантика та же, что у Niagara. |
| `Режим` | `ECardVisualIconMode` | `Всплывающая` (popup, одноразовая) / `Постоянная` (sticky, пока активен эффект). |
| `Задержка (сек)` | `float` | Перед показом. |
| `Длительность всплытия` | `float` | Только для Popup. |
| `Высота всплытия` | `float` | Z-смещение полёта иконки вверх. Только для Popup. |
| `Базовое смещение по высоте` | `float` | Начальная высота над пивотом носителя. |

---

## 9. Оверлей - `FCardOverlayMaterialSpec`

Накладывает материал-оверлей на `USkeletalMeshComponent` носителя
(мерцание при Burn, синий силуэт при заморозке).

| Поле | Тип | Что задаёт |
|---|---|---|
| `Материал` | `TSoftObjectPtr<UMaterialInterface>` | Что класть в `SetOverlayMaterial`. |
| `Где применять` | `ECardVisualTarget` | Anchor. |
| `Задержка (сек)` | `float` | Перед применением. |

Оверлей всегда sticky - снимается на `EndSticky` / выходе из StateFilter.

---

## 10. `BP_AoEField_*` - лужа / облако / зона на земле

Для эффектов вида «лужа огня» / «облако ядовитого газа» / «круг
замедления».

### 10.1. Создание

`Content Browser → Right Click → Blueprint Class → All Classes →`
**CardAoEField**.

Положи в `Content/Cards/AoEFields/`, назови
`BP_AoEField_<Theme>`. Внутри BP в дереве компонентов добавь к
`SceneRoot_`:

- `DecalComponent` (для отметки на земле).
- `NiagaraComponent` (огонёк / дым).
- `StaticMeshComponent` (диск-индикатор).

### 10.2. Авто-скейл под радиус

В Defaults BP-наследника:

| Поле | Дефолт | Что |
|---|---|---|
| `VisualReferenceRadius` | `200` (см) | Радиус, под который ты рисовал визуал в BP. |
| `bScaleVisualToRadius` | `true` | Включает автоскейл. |

При спавне `Initialize` ставит `SceneRoot_->SetWorldScale3D(Radius / VisualReferenceRadius)` - компоненты в BP отскейлятся вместе.

Например: визуал нарисован под 4 м диаметр (`VisualReferenceRadius=200`).
Карта с `Radius=400` (= 8 м) → визуал в 2 раза больше.

**Помни:** для Niagara внутри `BP_AoEField` - те же требования из
раздела 7.3. Без `Scale Sprite Size → Engine.Owner.Scale` размер
частиц не отскейлится.

### 10.3. Жизненный цикл поля

- Спавнится в `UCardEffect_SpawnAoEField::Execute`.
- `bSnapToGround = true` (дефолт) - луч-трейс вниз по `ECC_WorldStatic`,
  Z подгоняется к полу.
- Тикает `TickInterval` секунд, накладывает `StatusPerTick` / наносит
  `DamagePerTick`.
- Уничтожается по истечении `Duration` или при выходе из фазы Combat
  (`UGameLoopManager::OnPhaseChanged`).

---

## 11. Sticky-визуал и StateFilter

Sticky-визуалы (Niagara `Loop=on`, Icons `Mode=Sticky`, Overlay)
автоматически синхронизируются с состоянием постройки:

| Событие | Что делает хост |
|---|---|
| Карта применена | Эффект зарегистрирован. Sticky **не запускается**, если `StateFilter` не совпадает с текущим состоянием. |
| `OnBuildingDied` | Хост ресинкает все эффекты - sticky с `StateFilter=Destroyed Only` стартует, sticky с `StateFilter=Alive Only` гасится. |
| `OnBuildingRestored` | Обратно. |
| Карта снята / Combat закончился | Все sticky гасятся. |

Это реализовано в `UCardEffectHostComponent::SyncStickyForRecord`.
Дизайнер сам ничего не делает - просто настраивает `StateFilter` на
событии карты.

---

## 12. Статус-эффекты и их визуал

`UStatusEffectDef` имеет своё поле `VFX (DA)` (или legacy
`VisualConfig`). Этот визуал - sticky на враге, пока статус активен.

- `Loop = on` на Niagara → постоянный огонёк/искры, пока горит.
- `Where = На носителе эффекта` → носитель здесь = враг с этим
  статусом.
- При смерти врага sticky гасится автоматически - `AUnit::OnDeath`
  зовёт `UStatusEffectTracker::NotifyOwnerDied`, который тушит все
  визуалы и останавливает тик.

---

## 13. Niagara Component Pool - встроенный

VFX подсистема использует Unreal Niagara Component Pool:

| Режим | Какой `ENCPoolMethod` |
|---|---|
| One-shot (`Loop=off`) | `AutoRelease` - компонент возвращается в пул, когда система отыграла. |
| Sticky (`Loop=on`) | `ManualRelease` - мы держим компонент, пока эффект активен. На `EndSticky` зовём `ReleaseToPool`. |

Поэтому повторные спавны Niagara дешёвые. Что **полезно сделать**:

- **Прогреть пул** для иконок: `UCardVisualSubsystem::PrewarmIconPool(N)`
  на старте уровня. Обычно `N = 16` достаточно.
- **Хард-рефы вместо `TSoftObjectPtr`** для часто-играемых Niagara
  (взрыв, импакт). На первом спавне `LoadSynchronous` блокирует
  поток. Если карта подсосала ассет - стопится фрейм.

---

## 14. Диагностика

### 14.1. Логи

```
Log LogCardVisuals Verbose
Log LogCardEffectHost Verbose
Log LogCardAoEExplosion Verbose
```

`SpawnNiagaraNow` в `LogCardVisuals Verbose` пишет:
```
SpawnNiagaraNow: <System> on host=<Actor> attach=0/1 sticky=0/1 loc=(x,y,z) scale=(x,y,z) scaleParam=Scale_FX
```

Раньше выходов из функции есть Warning-ветки:

- `LoadSynchronous returned null` - система не подгрузилась.
- `SpawnSystem returned null` - пул не дал компонент / Niagara
  отказался спавнить.

И Verbose-логи для:

- `Anchor=None` - спек выключен.
- `no hosts resolved` - `ResolveTargetHosts` ничего не вернул (owner и
  target оба null или Anchor=None).

### 14.2. Чек-лист «эффект не показывается»

1. Срабатывает ли триггер? - `LogCardEffectHost` покажет
   `DispatchTrigger reason=...`.
2. Доходит ли до `Execute`? - `LogCardSubsystem Verbose` / специфичный
   лог эффекта (например `LogCardAoEExplosion`).
3. Зовётся ли `PlayOneShot` / `BeginSticky`? - `LogCardVisuals Verbose`,
   ищи `SpawnNiagaraNow`.
4. Если есть `SpawnNiagaraNow` строка, а ничего не видно -
   проблема в самом Niagara-ассете (LOD, cull-distance, нулевой
   spawn rate). Открой ассет в Preview.
5. Если зашёл `Anchor=Target`, а `target=null` - проверь, в каком
   контексте вызывается `PlayOneShot` (см. таблицу из раздела 5).

---

## 15. Типовые косяки

- **Loop включён, ждёшь «бах при убийстве»** - Loop=on это sticky,
  он стартует при регистрации, на убийство не реагирует. Выключи.
- **Anchor=Target для статуса** - у статусов target нет, так что
  визуал не спавнится вообще. Для статусов используй
  `На носителе эффекта`.
- **Спавн в (0,0,0)** - обычно `host->GetActorLocation()` вернул нулевой
  вектор, потому что host был null или невалидный. Проверь Anchor и
  таблицу контекстов.
- **Radius у AoE маленький (60 см)** - оверлап ничего не находит, в
  цикле никого, визуал не плачет (если он завязан на per-enemy
  спавн внутри эффекта). Большинство AoE-визуалов играет один раз
  в центре через дефолтный диспатчер - для них радиус
  не критичен.
- **`Scale.X != 1`, а в Niagara не отскейлилось** - внутри ассета нет
  модуля `Scale Sprite Size` с привязкой к `Engine.Owner.Scale` (или к
  `User.Scale_FX`). См. раздел 7.3.
- **Sticky остался на трупе** - проверь, что юнит зовёт
  `UStatusEffectTracker::NotifyOwnerDied` в `OnDeath`. Для `AUnit` -
  работает. Для кастомного класса юнита - может не быть хука.

---

## 16. Чек-лист на новый VFX

- [ ] Niagara-системы (`NS_*`) лежат в `Content/VFX/Niagara/Cards/` (или
      проектной папке).
- [ ] Внутри каждого эмиттера есть `Scale Sprite Size` /
      `Scale Mesh Size` с привязкой к `Engine.Owner.Scale.X` (или к
      `User.Scale_FX`).
- [ ] `DA_VFX_*` создан в `Content/Cards/VFX/`.
- [ ] `Niagaras[i].Где играть` соответствует контексту использования
      (см. таблицу раздела 5).
- [ ] `Зациклить` выставлен осознанно: off для разовых вспышек, on для
      sticky.
- [ ] `Масштаб` имеет смысл; если внутри ассета не привязан, оставь
      `(1,1,1)` чтобы не получить визуальный сюрприз.
- [ ] Эффект (`UCardEffect`) или статус (`UStatusEffectDef`)
      использует поле `VFX (DA)`, а не legacy `VisualConfig`.
- [ ] Для `BP_AoEField_*` выставлен `VisualReferenceRadius`,
      соответствующий тому радиусу, под который ты рисовал.
- [ ] Sticky-визуалы используются только с `Loop=on` Niagara,
      `Mode=Sticky` Icon, или Overlay. One-shot - `Loop=off` /
      `Mode=Popup`.
- [ ] В PIE визуал отыгрывается; `LogCardVisuals Verbose` не пишет
      Warning-ов.
