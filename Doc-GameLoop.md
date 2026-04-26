Документация

# GameLoop

| Страница | Описание |
|----------|----------|
| [GameLoopConfig](./GameLoopConfig.md) | Конфигурация баланса -- параметры, награды, структура `FResourceReward` |
| [GameLoopRewardHelper](./GameLoopRewardHelper.md) | Система наград -- выдача ресурсов, доход, содержание |
| [GameLoopManager](./GameLoopManager.md) | Менеджер цикла -- фазы, волны, таймеры, действия игрока |
| [GameSessionController](./GameSessionController.md) | Контроллер сессии -- старт, пауза, скорость, завершение |
 
---
 
## Архитектура
 
```mermaid
classDiagram
    class GameSessionController {
        <<UGameInstanceSubsystem>>
        +StartGame()
        +PauseGame() / ResumeGame()
        +EndGame(EGameResult)
        +CycleSpeed()
        +OnGameEndDelegate
        +OnPauseChanged
        +OnSpeedChanged
    }
 
    class GameLoopManager {
        <<UGameInstanceSubsystem>>
        <<FTickableGameObject>>
        +InitGameLoop(config, unitAI)
        +StartLoop() / StopLoop() / Reset()
        +EndBuildTurn()
        +StartCombatEarly()
        +ConfirmRewardPhase()
        +OnPhaseChanged
        +OnLastWaveCompleted
    }
 
    class GameLoopConfig {
        <<UDataAsset>>
        +StartingResources
        +BuildTurnsBeforeCombat
        +CombatDuration
        +BaseCombatReward
        +WaveRewardScaling
        +WavesToWin
        +GetScaledCombatReward()
    }
 
    class GameLoopRewardHelper {
        <<UObject>>
        +GrantStartingResources()
        +GrantCombatReward()
        +CollectBuildingIncome()
        +ApplyMaintenanceCosts()
        +RestoreBuildings()
    }
 
    class WaveManager {
        <<AActor>>
        Спаун волн врагов
    }
 
    class ResourceManager {
        <<UObject>>
        Хранилище ресурсов
    }
 
    GameSessionController --> GameLoopManager : владеет
    GameLoopManager --> GameLoopConfig : конфигурация
    GameLoopManager --> GameLoopRewardHelper : создаёт
    GameLoopManager ..> WaveManager : слабая ссылка
    GameLoopRewardHelper --> GameLoopConfig : читает параметры
    GameLoopRewardHelper ..> ResourceManager : добавляет ресурсы
```
 
---
 
## Фазовый цикл
 
Ядро системы -- цикл из трёх фаз, повторяющийся для каждой волны:
 
```mermaid
stateDiagram-v2
    [*] --> None : Инициализация
 
    None --> Building : StartLoop()
    
    Building --> Combat : Ходы исчерпаны / StartCombatEarly()
    Combat --> Reward : Таймер истёк
    Reward --> Building : Следующая волна (wave++)
    
    Reward --> Victory : Последняя волна пройдена
    Victory --> [*]
 
    None --> [*] : StopLoop()
```
 
### Что происходит в каждой фазе
 
| Фаза | Действия системы | Действия игрока |
|------|-----------------|-----------------|
| **Building** | Пересчёт дохода, обновление UI | Строительство, улучшение, `EndBuildTurn()`, `StartCombatEarly()` |
| **Combat** | Спаун врагов, таймер, отслеживание урона | Управление юнитами, `CycleSpeed()` |
| **Reward** | Сбор дохода, содержание, награда, восстановление зданий | Выбор карт (`ConfirmRewardPhase()`) |
 
---
 
## Жизненный цикл сессии
 
```mermaid
sequenceDiagram
    actor Player as Игрок
    participant GSC as GameSessionController
    participant GLM as GameLoopManager
    participant RH as RewardHelper
    participant WM as WaveManager
 
    Player->>GSC: StartGame()
    GSC->>GSC: ResetState()
    GSC->>GLM: StartLoop()
    GLM->>RH: GrantStartingResources()
 
    loop Каждая волна
        Note over GLM: Фаза Building
        GLM->>RH: RecalculateIncome()
        
        Player->>GLM: EndBuildTurn() (x N)
        GLM->>RH: CollectBuildingIncome()
        GLM->>RH: ApplyMaintenanceCosts()
        
        Note over GLM: Фаза Combat
        GLM->>WM: StartWaveAtIndex(wave - 1)
        Note over GLM: Таймер тикает...
        
        Note over GLM: Фаза Reward
        GLM->>RH: CollectBuildingIncome()
        GLM->>RH: ApplyMaintenanceCosts()
        GLM->>RH: GrantCombatReward(wave, bPerfect)
        GLM->>RH: RestoreBuildings()
    end
 
    GLM-->>GSC: OnLastWaveCompleted
    GSC->>GSC: EndGame(Win)
    GSC-->>Player: OnGameEndDelegate(Win)
```
 
---
 
## Быстрый старт
 
### 1. Создайте Data Asset конфигурации
 
В Content Browser: ПКМ -> **Miscellaneous** -> **Data Asset** -> `GameLoopConfig`
 
### 2. Настройте параметры
 
В панели Details задайте баланс: стартовые ресурсы, количество ходов, длительность боя, награды, количество волн.
 
### 3. Разместите WaveManager на уровне
 
`WaveManager` управляет спауном врагов. Должен быть размещён на уровне до старта игры.
 
### 4. Инициализация (в коде GameMode)
 
```cpp
// GameMode::BeginPlay или CoreManager::InitializeSystems
UGameLoopManager* glm = GetGameInstance()->GetSubsystem<UGameLoopManager>();
glm->InitGameLoop( MyConfig, MyUnitAIManager );
```
 
### 5. Старт игры (из UI)
 
```cpp
UGameSessionController* gsc = GetGameInstance()->GetSubsystem<UGameSessionController>();
gsc->StartGame();
```
 
---

## GameSessionController от 12.04.2026

## GameLoopRewardHelper от 12.04.2026

## GameLoopManager от 12.04.2026

## GameLoopConfig от 12.04.2026