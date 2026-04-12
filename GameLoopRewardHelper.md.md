# GameLoopManager
 
> **Файл:** `Source/Lords_Frontiers/Public/Core/GameLoop/GameLoopManager.h`
> **Базовые классы:** `UGameInstanceSubsystem`, `FTickableGameObject`
 
## Назначение
 
`UGameLoopManager` -- центральный оркестратор игрового цикла. Управляет переходами между фазами (Building -> Combat -> Reward), отслеживает волны и ходы строительства, управляет боевым таймером и координирует работу WaveManager, UnitAIManager и CardSubsystem.
 
Один экземпляр на `GameInstance`. Тикает каждый кадр (через `FTickableGameObject`) для обновления боевого таймера.
 
---
 
## Перечисление EGameLoopPhase
 
| Значение | Описание |
|----------|----------|
| `None` | Цикл не запущен |
| `Startup` | Зарезервировано |
| `Building` | Фаза строительства -- игрок строит и улучшает здания |
| `Combat` | Фаза боя -- враги атакуют, таймер тикает |
| `Reward` | Фаза награды -- начисление ресурсов, выбор карт |
 
---
 
## Константы по умолчанию
 
Пространство имён `GameLoopDefaults` (используются при отсутствии Config):
 
| Константа | Значение | Описание |
|-----------|----------|----------|
| `cDefaultBuildTurns` | `2` | Ходов строительства |
| `cDefaultWavesToWin` | `10` | Волн для победы |
| `cDefaultCombatDuration` | `30.0f` | Длительность боя (сек) |
| `cDefaultCombatStartDelay` | `1.5f` | Задержка перед спауном (сек) |
| `cTimerBroadcastInterval` | `0.1f` | Интервал обновления таймера для UI (сек) |
 
---
 
## Делегаты
 
| Делегат | Параметры | Когда срабатывает |
|---------|----------|-------------------|
| `OnPhaseChanged` | `EGameLoopPhase OldPhase, NewPhase` | При каждом переходе фазы |
| `OnBuildTurnChanged` | `int32 CurrentTurn, MaxTurns` | При завершении хода строительства |
| `OnWaveChanged` | `int32 CurrentWave, TotalWaves` | При смене текущей волны |
| `OnCombatTimerUpdated` | `float TimeRemaining, TotalTime` | Каждые 0.1 сек в фазе боя |
| `OnButtonStateChanged` | `FName ButtonName, bool bEnabled` | При изменении доступности кнопок UI |
| `OnLastWaveCompleted` | `int32 CurrentWave, bool bPerfectWave` | При завершении последней волны (победа) |
 
Кнопки, транслируемые через `OnButtonStateChanged`:
- `"EndTurn"` -- доступна в фазе Building
- `"StartCombat"` -- доступна в фазе Building при `CurrentBuildTurn >= 1`
 
---
 
## Публичные методы
 
### Управление циклом
 
| Метод | Описание |
|-------|----------|
| `InitGameLoop(UGameLoopConfig*, AUnitAIManager*)` | Инициализация: сохраняет Config, создаёт RewardHelper, привязывается к WaveManager |
| `StartLoop()` | Старт цикла: wave=1, turn=0, выдаёт стартовые ресурсы, входит в Building |
| `StopLoop()` | Останавливает цикл: очищает таймер, фаза -> None |
| `Reset()` | Полный сброс: обнуляет все счётчики, отвязывается/привязывается к WaveManager |
 
### Действия игрока
 
| Метод | Условие | Описание |
|-------|---------|----------|
| `EndBuildTurn()` | `Phase == Building` | Собирает доход, списывает содержание, увеличивает ход. Если ходы исчерпаны -- входит в Combat |
| `StartCombatEarly()` | `Phase == Building && Turn >= 1` | Пропускает оставшиеся ходы, сразу входит в Combat |
| `ConfirmRewardPhase()` | `Phase == Reward` | Подтверждает выбор карты, переходит к следующей волне |
| `ReportDamageTaken(float)` | Любая | Если урон > 0, сбрасывает флаг `bPerfectWave_` |
| `SetPerfectWave(bool)` | Любая | Ручное переключение флага идеальной волны |
 
### Геттеры состояния
 
| Метод | Возвращает | Описание |
|-------|-----------|----------|
| `GetCurrentPhase()` | `EGameLoopPhase` | Текущая фаза |
| `GetCurrentWave()` | `int32` | Номер волны (начиная с 1) |
| `GetTotalWaves()` | `int32` | Всего волн (из Config, WaveManager или дефолт 10) |
| `GetCurrentBuildTurn()` | `int32` | Текущий ход строительства (начиная с 1) |
| `GetMaxBuildTurns()` | `int32` | Макс. ходов строительства (из Config или дефолт 2) |
| `GetRemainingBuildTurns()` | `int32` | Оставшихся ходов (`max - current`, мин. 0) |
| `GetCombatTimeRemaining()` | `float` | Секунд до конца боя |
| `GetCombatTotalTime()` | `float` | Полная длительность боя (из Config или дефолт 30) |
| `IsPerfectWave()` | `bool` | `true`, если база не получала урон в текущей волне |
| `IsWaitingForCardSelection()` | `bool` | `true`, если ожидается подтверждение выбора карты |
 
### UI-запросы
 
| Метод | Возвращает | Описание |
|-------|-----------|----------|
| `CanEndBuildTurn()` | `bool` | `Phase == Building` |
| `CanStartCombatEarly()` | `bool` | `Phase == Building && Turn >= 1` |
| `IsLastWave()` | `bool` | `CurrentWave >= TotalWaves` |
| `GetTurnWaveText()` | `FText` | Building: `"Wave 3 \| Turn 2/2"`, иначе: `"Wave 3/10"` |
 
---
 
## Диаграмма фаз
 
```mermaid
stateDiagram-v2
    [*] --> None
    None --> Building : StartLoop()
 
    state Building {
        [*] --> Turn1 : turn = 1
        Turn1 --> TurnN : EndBuildTurn()
        TurnN --> TurnN : EndBuildTurn() (ещё есть ходы)
    }
 
    Building --> Combat : Все ходы исчерпаны
    Building --> Combat : StartCombatEarly() (turn >= 1)
 
    state Combat {
        [*] --> Delay : CombatStartDelay
        Delay --> WaveActive : StartWave()
        WaveActive --> TimerExpired : Таймер истёк
    }
 
    Combat --> Reward : OnCombatTimerExpired()
 
    state Reward {
        [*] --> GrantRewards : Доход + Содержание + Награда + Восстановление
        GrantRewards --> CheckLastWave
        CheckLastWave --> Victory : Последняя волна
        CheckLastWave --> CheckCards : Не последняя
        CheckCards --> WaitCard : Есть карты для выбора
        CheckCards --> NextWave : Нет карт
        WaitCard --> NextWave : ConfirmRewardPhase()
    }
 
    Reward --> Building : ProceedToNextWave() (wave++)
    Victory --> [*] : OnLastWaveCompleted
 
    None --> [*] : StopLoop()
```
 
---
 
## Детали фазы Building
 
1. `EnterBuildingPhase()` устанавливает `CurrentBuildTurn_ = 1`, сбрасывает `bPerfectWave_ = true`
2. Вызывает `RewardHelper->RecalculateIncome()` для пересчёта дохода
3. Транслирует `OnBuildTurnChanged(1, maxTurns)` и `OnPhaseChanged`
4. Игрок вызывает `EndBuildTurn()`:
   - Если `CurrentBuildTurn >= MaxBuildTurns` -- сразу входит в Combat
   - Иначе -- собирает доход, списывает содержание, увеличивает счётчик хода
5. `StartCombatEarly()` -- доступен после хотя бы одного хода (`Turn >= 1`)
 
## Детали фазы Combat
 
1. `EnterCombatPhase()` устанавливает `CombatTimeRemaining_ = CombatDuration`
2. Если `CombatStartDelay > 0` -- запускает отложенный таймер перед `StartWave()`
3. `StartWave()` вызывает `UnitAIManager->OnPreWaveStart()` и `WaveManager->StartWaveAtIndex(wave - 1)`
4. Каждый кадр `Tick()` вызывает `UpdateCombatTimer()`:
   - Уменьшает `CombatTimeRemaining_`
   - Каждые 0.1 сек транслирует `OnCombatTimerUpdated`
   - При достижении 0 -- вызывает `OnCombatTimerExpired()`
5. `OnCombatTimerExpired()` отменяет текущую волну и входит в Reward
 
**Особенность:** `HandleWaveEndScheduled(float secondsRemaining)` позволяет WaveManager динамически сократить таймер, установив `CombatTimeRemaining_` в переданное значение.
 
## Детали фазы Reward
 
Операции выполняются строго в этом порядке:
 
1. `RewardHelper->CollectBuildingIncome()` -- сбор дохода
2. `RewardHelper->ApplyMaintenanceCosts()` -- списание содержания
3. `RewardHelper->GrantCombatReward(wave, bPerfect)` -- боевая награда
4. `RewardHelper->RestoreBuildings()` -- восстановление зданий
5. Если последняя волна -> `OnLastWaveCompleted.Broadcast()` (-> победа)
6. Если есть карты для выбора -> `bWaitingForCardSelection_ = true` (ждёт `ConfirmRewardPhase()`)
7. Иначе -> `ProceedToNextWave()` (wave++, переход в Building)
 
---
 
## Тикинг
 
| Метод | Описание |
|-------|----------|
| `IsTickable()` | `true` если `bIsInitialized_ && Phase != None` |
| `IsTickableInEditor()` | `false` |
| `IsTickableWhenPaused()` | `false` -- уважает паузу |
| `Tick(deltaTime)` | В фазе Combat вызывает `UpdateCombatTimer()` |
 
---
 
## Зависимости
 
| Зависимость | Тип ссылки | Откуда получает | Назначение |
|-------------|-----------|----------------|------------|
| `UGameLoopConfig` | `TObjectPtr` (strong) | Параметр `InitGameLoop()` | Параметры баланса |
| `UGameLoopRewardHelper` | `TObjectPtr` (strong) | Создаёт сам (`NewObject`) | Операции с ресурсами |
| `AWaveManager` | `TWeakObjectPtr` | Через `CoreManager` | Спаун волн врагов |
| `AUnitAIManager` | `TWeakObjectPtr` | Параметр `InitGameLoop()` | ИИ юнитов, визуализация путей |
| `UCardSubsystem` | Статический доступ | `UCardSubsystem::Get(World)` | Проверка наличия карт для выбора |
 
---
 
## Связанные страницы
 
- [GameLoopConfig](./GameLoopConfig.md) -- конфигурация баланса
- [GameLoopRewardHelper](./GameLoopRewardHelper.md) -- система наград
- [GameSessionController](./GameSessionController.md) -- высокоуровневое управление сессией
- [Home](./Home.md) -- обзор системы