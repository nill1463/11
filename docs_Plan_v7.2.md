# Plan v7.2: AITTK 全域 AI 辅助决策系统开发计划

## TL;DR

为《杀戮尖塔2》开发全域 AI 辅助决策插件，覆盖 **出牌、路线、选卡、事件、药水、遗物** 六大决策域。
战斗内出牌推荐采用 **规则引擎实时计算**；非战斗域采用 **规则引擎即时基线 + LLM 异步辅助** 的双阶段模式。
各域遵循统一的 **Collector - Snapshot - Recommender - Overlay** 四层架构，通过 **RunContext** 共享全局运行状态，域间不直接耦合。

选卡推荐采��� **威胁驱动（Threat-Resolution）** 评估体系；RunContext 具备 **Hydration（状态重建）** 机制；知识库采用 **事实数据 + 策略类** 分离架构；UI 采用 **栈式状态机** 管理多层 Overlay��

开发分为 **MVP 首期**（出牌推荐核心闭环）和 **扩展一期**（全域推荐），MVP 首期是唯一硬性交付目标。

---

## 1. 产品目标与范围

### 1.1 产品目标

在玩家游戏过程中的各个关键决策点，基于当前状态输出：

- 推荐的行动方案
- 推荐目标
- 推荐理由
- 推荐强度 / 置信度

结果以游戏内浮层 UI 呈现，不自动执行任何游戏操作。

**六大决策域：**

| 决策域 | 触发时机 | 决策内容 |
|---|---|---|
| 出牌推荐 | 战斗回合内 | 出哪些牌、什么顺序、打谁 |
| 路线推荐 | 地图界面选择下一节点时 | 走哪条路 |
| 卡牌奖励推荐 | 战斗胜利后选卡时 | 选哪张卡 / 是否跳过 |
| 事件推荐 | 进入事件房间时 | 选哪个选项 |
| 药水推荐 | 获得药水 / 战斗前 | 持有/使用/丢弃建议 |
| 遗物价值评估 | 获得遗物选择时 | 遗物对当前构筑的价值 |

### 1.2 范围分级

**MVP 首期范围（必须完成）**

- 战斗状态标准化快照（CombatSnapshot）
- 单回合出牌推荐（规则引擎）
- 战斗内浮层 UI（CombatOverlay）
- Snapshot 导出 / 回放 / Golden Cases
- API 兼容性检查与基础降级
- 统一日志层

**扩展一期范围（MVP 稳定后推进）**

- RunContext 与 Hydration
- 路线推荐
- 卡牌奖励推荐（威胁驱动）
- 事件推荐（事实层 + 策略层 + LLM 兜底）
- 药水推荐
- 遗物价值评估（标签 + 策略类）
- 非战斗域 LLM 异步辅助
- 异步战术复盘

> MVP 首期是唯一硬性交付目标。扩展一期在 MVP 功能稳定、Golden Cases 回归通过后启动，不与 MVP 并行开发。

### 1.3 非目标

当前版本明确不做：

- 自动出牌 / 自动打牌
- 自动选择任何选项（所有域均为纯建议）
- 多回合全局搜索
- 完整复刻战斗结算引擎
- 将 LLM 接入实时战斗推荐主链路（非战斗域允许 LLM 异步辅助）
- 修改游戏逻辑或干预战斗执行
- 完整复刻所有事件效果（首期基于知识库 + LLM 兜底）

### 1.4 设计原则

- **实时性优先**：战斗内推荐必须立即可用
- **稳定性优先**：推荐结果不能高频抖动
- **低打扰优先**：UI 不遮挡关键游戏信息
- **解释性优先**：推荐必须能给出可读理由
- **规则优先**：规则引擎是所有域的即时基线
- **威胁驱动**：选卡/遗物评估以生存缺口为首要考量，而非流派匹配
- **有限复刻**：只复刻少量核心数学修正项，不重建完整引擎
- **热路径低分配**：搜索与评估路径尽量近零分配，避免 GC 尖刺
- **优雅降级**：任何子系统失败不应导致游戏崩溃或 Mod 不可用
- **域间解耦**：各域通过 RunContext 间接通信，不直接耦合
- **数据与逻辑分离**：知识库 JSON 仅存储事实/标签，评估逻辑在 C# 策略类中
- **先正确再优化**：先实现功能正确且可 profile 的版本，在 Golden Cases 与 profiler 数据确认瓶颈后再逐步替换为高性能实现；除热路径外不提前进行复杂微优化

---

## 2. 当前基础与已确认信息

### 2.1 用户决策记录

- AI 策略：规则引擎为主，本地 LLM 为辅
- UI 方式：游戏内浮层 UI
- 首选功能：出牌推荐（扩展至全域）
- 当前状态：CombatCollector 日志验证通过

### 2.2 已完成内容

- Mod 骨架：csproj + Entry.cs + AITTK.json
- BaseLib 集成：NuGet 引用 + 游戏 mods 目录安装
- CombatCollector：已订阅 CombatManager 事件并验证日志
- 启动配置：--log + steam_appid.txt
- 敌人意图采集：IntentType + 攻击伤害
- 完整战斗数据采集：buff/debuff、卡牌伤害/格挡值、遗物、药水、运行上下文
- 全量 API ���向完成：基于完整 ILSpy 反编译
- 编译状态：0 错误、0 警告

### 2.3 已验证游戏版本

| 字段 | 值 |
|---|---|
| 游戏版本 | *(填入当前验证通过的版本号)* |
| BaseLib 版本 | *(填入当前使用的 BaseLib 版本)* |
| 验证日期 | *(填入最近一次完整验证日期)* |

> 每次游戏更新后需重新验证关键 API 可用性，详见 2.5。

### 2.4 已确认 API

以下 API 已确认可作为各域基础：

**CombatManager / CombatState**

- `CombatManager.Instance`
  - Events: `CombatSetUp`, `TurnStarted`, `TurnEnded`, `CombatEnded`, `CombatWon`, `CreaturesChanged`
- `CombatState`: `CurrentSide`, `RoundNumber`, `Players`, `Enemies`, `Allies`, `Creatures`, `HittableEnemies`
  - `RunState`

**Player / PlayerCombatState**

- `Player`: `Relics`, `Potions`, `Gold`, `MaxEnergy`, `Deck`, `Character`
- `PlayerCombatState`: `Hand`, `DrawPile`, `DiscardPile`, `ExhaustPile`, `PlayPile`, `Energy`, `MaxEnergy`, `Stars`, `OrbQueue`, `Pets`
  - `HasEnoughResourcesFor(card, out reason)`

**CardModel**

- `Title`, `EnergyCost`, `Type`, `TargetType`, `Rarity`, `Keywords`, `Tags`
- `IsUpgraded`, `CurrentUpgradeLevel`, `Enchantment`, `Affliction`, `GainsBlock`, `IsBasicStrikeOrDefend`
- `DynamicVars`:
  - 常见 key: `Damage`, `Block`, `Heal`, `Energy`, `Gold`, `HpLoss`
  - Power key: `PoisonPower`, `StrengthPower`, `DexterityPower`, `WeakPower`, `VulnerablePower`, `DoomPower`

**Creature / Powers**

- `Creature`: `CurrentHp`, `MaxHp`, `Block`, `Name`, `Monster`, `Powers`, `IsStunned`, `IsHittable`, `IsPet`
- `PowerModel`: `Type`, `StackType`, `Amount`, `DisplayAmount`, `Title`, `Owner`, `DynamicVars`

**敌人意图**

- `MonsterModel.NextMove` -> `MoveState.Intents` -> `IReadOnlyList<AbstractIntent>`
- `AbstractIntent`: `IntentType`, `IntentTitle`
- `AttackIntent`: `GetSingleDamage(...)`, `GetTotalDamage(...)`, `Repeats`

**Relic / Potion**

- `RelicModel`: `Title`, `Description`, `Status`, `DynamicVars`, `IsWax`, `IsMelted`
- `PotionModel`: `Title`, `Rarity`, `Usage`, `TargetType`, `DynamicVars`, `IsQueued`

**RunState / Map / Event / Reward**

- `IRunState`: `Acts`, `CurrentActIndex`, `Act`, `Map` (`ActMap`), `CurrentMapCoord`, `CurrentMapPoint`, `ActFloor`, `TotalFloor`, `AscensionLevel`, `Players`, `Modifiers`
- `ActMap`: `Grid[col,row]`, `GetAllMapPoints()`, `GetPointsInRow(row)`, `BossMapPoint`, `StartingMapPoint`
- `MapPoint`: `coord` (`MapCoord`), `PointType` (`MapPointType`), `Children`, `parents`
- `MapPointType` enum: `Unassigned`, `Unknown`, `Shop`, `Treasure`, `RestSite`, `Monster`, `Elite`, `Boss`, `Ancient`
- `MapCoord`: `col`, `row` (int)
- `EventModel`: `Title`, `Owner`, `CurrentOptions` (`IReadOnlyList<EventOption>`), `DynamicVars`, `IsFinished`
- `RewardType` enum: `None`, `Card`, `Gold`, `Potion`, `Relic`, `RemoveCard`, `SpecialCard`
- `RewardsSet`: `Rewards` (`List<Reward>`), `Player`, `Room`

**非战斗命令 API（MegaCrit.Sts2.Core.Commands 命名空间）**

- `CardCmd` / `CardPileCmd`：卡牌获得/移除/升级/变形/附魔
- `PotionCmd`：药水获得/使用/丢弃
- `RelicCmd`：遗物获得
- `PlayerCmd`：金币操作、能量操作、药水槽数量变更
- `CreatureCmd`：生命值操作
- `MapCmd`：Boss 遭遇设置

**RunManager 事件**

- `RunManager.Instance` 事件：`RunStarted`, `RoomEntered`, `RoomExited`, `ActEntered`

**Hook 钩子系统（供 Mod 监听游戏状态变化）**

| Hook | 触发时机 | 用途 |
|---|---|---|
| `Hook.ShouldAddToDeck(runState, card)` | 卡牌即将加入牌组 | 选卡跟踪 |
| `Hook.BeforeCardRemoved(runState, card)` | 卡牌移除前 | 牌组变更跟踪 |
| `Hook.ShouldGainGold(runState, ..., amount, player)` | 即将获得金币 | 金币跟踪 |
| `Hook.AfterGoldGained(runState, player)` | 获得金币后 | RunContext 更新 |
| `Hook.ShouldProcurePotion(runState, ..., potion, player)` | 药水拾取前 | 药水推荐触发 |
| `Hook.AfterPotionProcured(runState, ..., potion)` | 药水获得后 | 药水库存更新 |
| `Hook.BeforePotionUsed(runState, ..., potion, target)` | 药水使用前 | 药水跟踪 |
| `Hook.AfterPotionUsed(runState, ..., potion, target)` | 药水使用后 | 药水库存更新 |
| `Hook.AfterPotionDiscarded(runState, ..., potion)` | 药水丢弃后 | 药水库存更新 |
| `Hook.BeforeRoomEntered(runState, room)` | 进入房间前 | 战前药水推荐 |
| `Hook.AfterRoomEntered(runState, room)` | 进入房间后 | 事件/商店触发 |
| `Hook.AfterActEntered(runState)` | 进入新幕后 | 地图重建 |

**MapPointHistoryEntry 自动记录**

- `CardsGained` / `CardsRemoved` / `UpgradedCards` / `CardsTransformed`

### 2.5 游戏版本兼容性策略

《杀戮尖塔2》处于 Early Access 阶段，API 随版本更新可能发生不兼容变化。

**启动时兼容性检查：**

- 在 `Entry.cs` 初始化阶段，通过反射探测关键 API 的可用性
- 检查通过 -> 正常加载所有模块
- 检查失败 -> 禁用推荐功能，在日志和游戏内显示友好提示，Mod 本身不崩溃

**兼容性检查清单：**

| 检查项 | 检查方式 | 影响域 |
|---|---|---|
| `CombatManager.Instance` 可访问 | 反射检查属性存在性 | 出牌 |
| `CombatState` 核心属性完整 | 反射检查 `Players`, `Enemies`, `RoundNumber` | 出牌 |
| `PlayerCombatState.Hand` 可访问 | 反射检查属性 | 出牌 |
| `MonsterModel.NextMove` 可访问 | 反射检查属性 | 出牌 |
| `CardModel.DynamicVars` 可访问 | 反射检查属性 | 出牌/选卡 |
| `IRunState.Map` 可访问 | 反射检查属性 | 路线 |
| `ActMap.GetAllMapPoints()` 可访问 | 反射检查方法 | 路线 |
| `EventModel.CurrentOptions` 可访问 | 反射检查属性 | 事件 |
| `RewardsSet.Rewards` 可访问 | 反射检查属性 | 选卡 |
| `Player.Deck` 可访问 | 反射检查属性 | 选卡/遗物/RunContext |
| `Hook.ShouldProcurePotion` 可注册 | 反射检查 Hook 注册可用性 | 药水 |
| `RunManager.RoomEntered` 可订阅 | 反射检查事件存在性 | 路线/事件/RunContext |
| `Hook.AfterRoomEntered` 可注册 | 反射检查 Hook 注册可用性 | 事件/遗物 |
| `Player.GoldChanged` 可订阅 | 反射检查事件存在性 | RunContext |

**按域降级：** 若某个域的 API 检查失败，仅禁用该域的推荐，其他域正常工作。

**维护策略：**

- 在仓库 README 中维护"已验证游戏版本"列表
- 游戏大版本更新后，优先运行兼容性检查 + Golden Cases 回归

新文件：`Scripts/Compatibility/ApiCompatibilityChecker.cs`

---

## 3. 总体架构

### 3.1 分层架构

```
+------------------------------------------------------------------+
|                          UI 层                                    |
|  CombatOverlay / RouteOverlay / CardRewardOverlay / EventOverlay  |
|  PotionOverlay / RelicOverlay / ReviewPanel                       |
|  OverlayManager (栈式状态机, 单一真相源)                            |
+------------------------------------------------------------------+
|                        Manager 层                                 |
|              RecommendationManager (出牌)                         |
|              DomainRecommendationManager (非战斗域)                |
+------------------------------------------------------------------+
|                     Recommendation 层                             |
|  [出牌] CandidateGenerator -> Evaluator -> Ranker                 |
|  [路线] RouteRecommender                                         |
|  [选卡] CardRewardRecommender (威胁驱动)                           |
|  [事件] EventRecommender (事实数据 + 策略类)                       |
|  [药水] PotionRecommender                                        |
|  [遗物] RelicRecommender (标签 + 策略类)                           |
+------------------------------------------------------------------+
|                      Analysis 层                                  |
|                    CombatAnalyzer                                 |
|                  DeckFunctionalAnalyzer                           |
|                  ThreatWindowAnalyzer                             |
+------------------------------------------------------------------+
|                      Snapshot 层                                  |
|  CombatSnapshot / RouteSnapshot / CardRewardSnapshot              |
|  EventSnapshot / PotionSnapshot / RelicSnapshot                   |
+------------------------------------------------------------------+
|                      RunContext 层                                 |
|        RunContextCollector + RunContext (含 Hydration)             |
|        RunContext = FactualState + DerivedAnalysis                 |
+------------------------------------------------------------------+
|                      Collector 层                                 |
|  CombatCollector / RouteCollector / CardRewardCollector            |
|  EventCollector / PotionCollector / RelicCollector                 |
+------------------------------------------------------------------+
|                    Compatibility 层                                |
|                  ApiCompatibilityChecker                          |
+------------------------------------------------------------------+
|                      Logging 层                                   |
|                      AITTKLogger                                  |
+------------------------------------------------------------------+

    [异步旁路] Review 层: LLMReviewClient / LLMDomainAdvisor / TacticalReviewService
```

### 3.2 多域统一架构原则

所有推荐域遵循统一的四层模式：

1. **Collector**：从游戏 runtime 采集该域的原始数据
2. **Snapshot**：转换为只读纯数据对象
3. **Analyzer / Recommender**：生成推荐
4. **Overlay**：在游戏内展示

各域之间**不直接耦合**。需要跨域信息时，统一通过 `RunContext` 获取。

**战斗药水的例外说明：** 药水域在战斗中不得直接重跑出牌搜索，也不得读取 CombatRecommender 的内部状态；它只能消费出牌域已经发布的**只读结果契约**（如 `PlayRecommendation` 中的 post-line threat metadata），用来判断“最优出牌线后是否仍存在未处理威胁”。这属于**结果级解耦**，不是域间直接耦合。

**成熟度可分层：** 统一的是架构接口与分层结构，不要求所有域在首期达到相同的覆盖率、评估深度或解释粒度。不同域可采用不同成熟度的实现策略（出牌域为高复杂实时系统，药水/遗物域可为轻量规则引擎），但必须保持数据接口一致。

**性能分级：**

| 域 | 时间压力 | 计算位置 | LLM 参与 | 首期成熟度 |
|---|---|---|---|---|
| 出牌推荐 | 实时（<20ms） | 后台线程 | 否 | 高（MVP） |
| 路线推荐 | 低压（秒级） | 主线程或后台 | 异步辅助 | 中 |
| 卡牌奖励 | 低压（秒级） | 主线程或后台 | 异步辅助 | 中 |
| 事件推荐 | 低压（秒级） | 主线程或后台 | 异步辅助 | 中（依赖知识库覆盖率） |
| 药水推荐 | 低压 | 主线程 | 可选 | 轻量 |
| 遗物评估 | 低压（秒级） | 主线程或后台 | 异步辅助 | 轻量 |

### 3.3 实时推荐数据流（出牌）

```
CombatManager Events
   |
CombatCollector
   |
CombatSnapshot (Raw, 含 SchemaVersion)
   |
CombatAnalyzer
   |
DerivedCombatAnalysis
   |
CandidateSequenceGenerator (Beam Search + 粗排)
   |
ActionSequenceEvaluator (精排)
   |
RuleBasedRecommender
   |
RecommendationManager
   |
主线程 UI 轮询并刷新
   |
CombatOverlay
```

### 3.4 非战斗域推荐数据流（通用）

```
游戏场景事件
   |
域 Collector
   |
域 Snapshot + RunContext
   |
域 Recommender (规则引擎, 即时出结果)
   |
域 Overlay (立即显示规则推荐)
   |  (同时, 异步旁路)
LLMDomainAdvisor (后台异步调用)
   |
LLM 返回后更新 Overlay (叠加 LLM 分析, 标注"AI 分析"标签)
```

### 3.5 异步复盘数据流

```
CombatSnapshot / ActualPlayedSequence / Recommendation
   |
LLMPromptBuilder (构建精简 Prompt)
   |
LLMReviewClient
   |
TacticalReviewService
   |
主线程 UI 显示复盘点评
```

---

## 4. 线程模型与并发约束

### 4.1 总原则

- 游戏 runtime object 只允许主线程访问
- Godot SceneTree / Node 只允许主线程访问
- 后台线程只处理纯 C# 数据对象
- 后台线程禁止直接修改 UI 节点

### 4.2 推荐计算线程边界

**主线程负责：**

- 监听游戏事件
- 采样并构建所有域的 Snapshot
- 管理 UI 生命周期
- 非战斗域的规则推荐计算（低压，可在主线程完成）
- RunContext Hydration（需要访问游戏 runtime object）

**后台线程可负责：**

- 基于 CombatSnapshot 的分析与出牌推荐
- LLM 异步调用（所有域）
- 路线前瞻搜索（如计算量较大）

### 4.3 结果发布模型

采用 **不可变结果对象 + 原子交换** 模式：

- 推荐结果封装为不可变对象
- 后台线程完成计算后，通过 `Interlocked.Exchange` 发布最新结果
- UI 主线程在 `_Process` 中读取最新引用并比对版本号
- 若版本变化，则刷新 UI

**UI 引用捕获规则：**

UI 线程在 `_Process` 方法的**第一行**必须将全局引用捕获为局部变量，后续所有读取操作均基于此局部引用，**禁止在同一帧内多次读取全局字段**。

所有域的推荐结果对象内部集合使用 `ImmutableArray<T>`，确保真正不可变。

### 4.4 并发实现约束

- 不使用高频 `lock(obj)` 保护 UI 读取路径
- 推荐结果对象必须不可变
- 结果对象需携带：`Version`、`GenerationId`、`Timestamp`
- 若存在多次并发计算，仅接受最新 `GenerationId` 的结果
- 后台推荐计算通过 `CancellationToken` 支持取消

### 4.5 失败与降级策略矩阵

| 失败场景 | 处理方式 | 用户可见行为 | 日志级别 |
|---|---|---|---|
| API 兼容性检查失败（全局） | 禁用全部推荐模块 | 提示"AITTK: 当前版本不兼容" | Error |
| API 兼容性检查失败（单域） | 禁用该域，其他正常 | 该域 Overlay 不显示 | Warn |
| Snapshot 构建异常 | 捕获异常，跳过本次 | UI 保持上次结果；连续 3 次则清空 | Warn / Error |
| 后台推荐计算超时 | 返回��前最优候选 | 轻微延迟，推荐正常显示 | Warn |
| 后台线程未处理异常 | 捕获，丢弃本次结果 | UI 不更新 | Error |
| LLM（Ollama）不可用 | 禁用 LLM 辅助 | 复盘显示"不可用"；非战斗域仅规则推荐 | Warn（首次） |
| LLM 单次超时 | 丢弃本次结果 | 仅显示规则推荐 | Debug |
| Snapshot 反序列化失败 | 跳过该 case | 回归测试输出跳过原因 | Warn |
| SchemaVersion 不兼容 | 尝试 migration；不可迁移则拒绝 | 回归测试报警 | Error |
| UI 节点已被释放 | `IsInstanceValid()` 后安全退出 | 无崩溃 | Warn |
| 连续 5 次超性能目标 | 触发自适应退化 | 推荐可能略简化 | Warn |
| 知识库未收录 + LLM 不可用 | 按未知项退化策略处理 | 显示"暂无可靠建议" | Info |
| RunContext 为空/未初始化 | 触发全量 Hydration | 非战斗域短暂延迟 | Warn |
| RunContext 一致性校验失败 | 触发全量 Hydration | 推荐结果可能短暂刷新 | Warn |
| Hydration 重建失败 | 禁用非战斗域推荐 | 仅出牌推荐可用 | Error |
| Overlay 栈状态异常 | 清空栈并重建 | 短暂闪烁后恢复 | Warn |

**实现原则：**

- 所有后台线程入口必须包裹 `try-catch`，禁止异常逃逸
- UI 层所有节点操作前必须 `IsInstanceValid()` 检查
- 连续失败需计数器追踪，日志节流（60 秒内同类型最多 3 条）

---

## 5. 数据模型设计

### 5.1 分层

中间模型拆分为两层：

- **Raw Snapshot**：忠实记录当前原始状态，不混入策略判断
- **Derived Analysis**：从 Raw Snapshot 中计算推荐所需的衍生特征

### 步骤 5.1.1: 非战斗事件 API 探测

在实现增量更新前，需先确认以下事件是否可订阅：
- Player.Deck 变更事件（卡牌获得/移除/升级）
- Player.Relics 变更事件（遗物获得）
- Player.Potions 变更事件（药水获得/使用/丢弃）
- Player.Gold 变更事件
- IRunState 地图推进事件

若不可订阅 → 退化方案：每次非战斗场景切换时执行全量 Hydration
（性能可接受：全量 Hydration 预估 <5ms，场景切换频率极低）

### 5.2 Snapshot 版本化

所有域的 Snapshot 均携带 `SchemaVersion` 字段（整数递增）。

**轻量 Migration 机制：**

| 变更类型 | 是否可自动迁移 | 处理方式 |
|---|---|---|
| 新增可选字段 | 是 | 填默认值 |
| 枚举新增成员 | 是 | 回退 `Unknown` |
| 字段重命名 | 是 | Migration hook 映射 |
| 字段类型变更 | 否 | 拒绝加载 |
| 移除必需字段 | 否 | 拒绝加载 |
| 嵌套结构重组 | 视情况 | 按具体情况编写 |

新文件：`Scripts/Debug/SnapshotMigrator.cs`

### 5.3 出牌域模型

```
CombatSnapshot                      (含 SchemaVersion)
+-- PlayerStateInfo
+-- EnemyStateInfo[]
+-- CardInstanceInfo[]
+-- PowerInfo[]
+-- RelicInfo[]
+-- PotionInfo[]
+-- IncomingIntentInfo[]
+-- CombatContextInfo

DerivedCombatAnalysis
+-- TotalExpectedIncomingDamage
+-- PlayableCards[]
+-- EstimatedDamageMap
+-- EstimatedBlockMap
+-- HighThreatTargets[]
+-- AoeOpportunity
+-- NondeterministicActionFlags
+-- CoreModifierSummary

PlayRecommendation
+-- ActionSequence: RecommendedAction[]
+-- Score
+-- Confidence
+-- Reasons: RecommendationReason[]
+-- NondeterministicWarnings[]
+-- UnmitigatedIncomingDamage      (最优出牌线后剩余未处理承伤)
+-- IsStillLethal                  (最优出牌线后是否仍致死)

RecommendationSnapshot
+-- Version
+-- GenerationId
+-- Timestamp
+-- Recommendations: ImmutableArray<PlayRecommendation>
+-- ComputationTimeMs
```

### 5.4 RunContext 模型

RunContext 中区分**事实状态**和**衍生分析**。衍生分析允许按需懒计算或缓存失效重算，不要求每次事件更新都同步全量刷新。

```
RunContext                           (含 SchemaVersion)
|
|-- [事实状态 - FactualState]
|   +-- DeckComposition
|   |   +-- TotalCardCount: int
|   |   +-- AttackCount / SkillCount / PowerCount: int
|   |   +-- AverageEnergyCost: float
|   |   +-- ScalingCardCount: int
|   +-- RelicInventory: RelicInfo[]
|   +-- PotionInventory: PotionInfo[]
|   +-- PlayerRunState
|   |   +-- CurrentHp / MaxHp: int
|   |   +-- Gold: int
|   |   +-- AscensionLevel: int
|   +-- RunProgress
|   |   +-- CurrentAct / CurrentFloor: int
|   |   +-- FloorsToNextBoss: int
|   |   +-- IsEliteNext / IsBossNext: bool
|   +-- MapState
|       +-- CurrentCoord: MapCoordInfo
|       +-- AllPoints: MapPointInfo[]
|       +-- VisitedPoints: MapCoordInfo[]
|
|-- [衍生分析 - DerivedAnalysis, 按需懒计算]
|   +-- FunctionalProfile
|   |   +-- SingleTargetDamagePerTurn: float
|   |   +-- AoeDamagePerTurn: float
|   |   +-- BlockPerTurn: float
|   |   +-- ScalingPotential: float
|   |   +-- DrawPower: float
|   |   +-- HasReliableAoe: bool
|   |   +-- HasBurstDamage: bool
|   |   +-- HasSufficientDefense: bool
|   +-- ThreatWindow
|   |   +-- NextEliteDistance: int?
|   |   +-- NextBossDistance: int
|   |   +-- KnownUpcomingEliteTypes: string[]
|   |   +-- SurvivalGaps: SurvivalGapAnalysis
|   |   |   +-- BlockGap: float
|   |   |   +-- SingleTargetDamageGap: float
|   |   |   +-- AoeGap: float
|   |   |   +-- ScalingGap: float
|   |   |   +-- BurstDamageGap: float
|   |   |   +-- NeedMoreBlock / NeedMoreSingleTargetDamage / ... : bool (由 Gap < 0 推导)
|   |   +-- ThreatLevel: ThreatLevel (Low / Medium / High / Critical)
|   +-- HistoricalPerformance?          (可选增强, 缺失不影响主链路)
|       +-- AverageHpLossPerCombat: float
|       +-- AverageTurnsPerCombat: float
|       +-- EliteWinRate: float
|
|-- [Hydration 元数据]
    +-- IsHydrated: bool
    +-- HydrationSource: string ("EventDriven" / "FullRebuild")
    +-- LastValidatedTimestamp: long
    +-- IsHistoricalDataApproximate: bool
```

> **HistoricalPerformance** 属于弱依赖增强数据。无法恢复或数据近似时，不影响主推荐链路，仅降低部分长期评估的参考精度。不纳入 Hydration 成功的判定标准。

### 5.5 非战斗域模型

```
RouteSnapshot
+-- CurrentCoord: MapCoordInfo
+-- AvailableNextPoints: MapPointInfo[]
+-- LookaheadPaths: RoutePath[]        (从每个候选分支出发的 1-3 层 BFS 前瞻, 总数上限 50)
+-- RuntimeContext (引用, 不序列化)

RoutePath
+-- Nodes: MapPointInfo[]              (长度 1-3)
+-- FirstStepCoord: MapCoordInfo

RouteRecommendation
+-- NextPoint: MapPointInfo
+-- Score: float
+-- Rank: int
+-- Reasons: string[]
+-- Confidence: Confidence (High / Medium / Low)
+-- ScoreGapToNext: float
+-- BestPath: RoutePath

CardRewardSnapshot
+-- AvailableCards: CardInfo[]
+-- CanSkip: bool
+-- RunContext (引用)

EventSnapshot
+-- EventTitle: string
+-- EventOptions: EventOptionInfo[]
+-- RunContext (引用)

PotionSnapshot
+-- CurrentPotions: PotionInfo[]
+-- CandidatePotions: PotionInfo[]
+-- MaxPotionSlots: int
+-- Trigger: PotionTriggerKind
+-- CurrentHp / MaxHp: int
+-- IncomingDamageBeforeCombatLine: int
+-- UnmitigatedThreatAfterBestLine: int
+-- IsLethalAfterBestLine: bool

RelicSnapshot
+-- AvailableRelics: RelicInfo[]
+-- IsShopPurchase: bool
+-- Cost: int?
+-- RunContext (引用)
```

### 5.6 字段设计原则

**原始字段**（卡牌示例）：标题、费用、类型、目标类型、keywords、DynamicVars、PreviewValue、当前区域

**推导字段**（卡牌示例��：EstimatedBaseDamage/Block、IsPlayable、RequiresTarget、ProvidesDefense/Draw/Scaling、HasOrderDependency、IntroducesNonDeterminism

**推导字段**（敌人示例）：ExpectedIncomingDamage、ThreatScore、KillPriority

---

## 6. Phase 1: 状态标准化与采集完善 [MVP]

### 6.1 目标

将已有 CombatCollector 升级为稳定的标准状态层。

### 6.2 工作项

**步骤 1.1: API 逆向确认** -- 已完成

**步骤 1.2: 全量战斗采集** -- 已完成

**步骤 1.3: 建立标准化快照**

- 创建 `CombatSnapshot`（含 `SchemaVersion`）
- 将 runtime object 转换为纯数据对象
- 禁止推荐层直接依赖���戏对象
- 新文件：
  - `Scripts/Models/CombatSnapshot.cs`
  - `Scripts/Models/PlayerStateInfo.cs`
  - `Scripts/Models/EnemyStateInfo.cs`
  - `Scripts/Models/CardInstanceInfo.cs`
  - `Scripts/Models/PowerInfo.cs`
  - `Scripts/Models/CombatContextInfo.cs`

**步骤 1.4: 建立分析层**

- 新文件：
  - `Scripts/Models/DerivedCombatAnalysis.cs`
  - `Scripts/AI/CombatAnalyzer.cs`

**步骤 1.5: 快照序列化与离线回放**

- 新文件：
  - `Scripts/Debug/CombatSnapshotSerializer.cs`
  - `Scripts/Debug/SnapshotMigrator.cs`

**步骤 1.6: 统一日志层**

- 新文件：`Scripts/Debug/AITTKLogger.cs`

**步骤 1.7: API 兼容性检查**

- 新文件：`Scripts/Compatibility/ApiCompatibilityChecker.cs`

### 6.3 验证标准

- 相同状态可生成稳定结构快照
- 快照可序列化 / 反序列化，含 SchemaVersion 校验
- 推荐层不依赖 runtime object
- 日志层可正常输出
- API 兼容性检查可按域通过/拒绝

---

## 7. Phase 2: 规则推荐核心 - 出牌 [MVP]

### 7.1 目标

实现一个 **稳定、合法、可调参、可回归测试** 的实时规则推荐器。

### 7.2 核心原则

- 推荐对象是 **候选出牌序列**
- 不实现完整战斗引擎复刻
- 优先使用 PreviewValue / DynamicVars
- 仅对少数核心乘区做 **有限复刻**
- 非确定性状态采用 **截断 + 启发式**
- 评估器定位为**近似前向评估器（Approximate Forward Evaluator），仅追踪 N 个核心修正项（首期 N <= 4）**

### 7.3 明确不做

- 不复刻全部遗物 / 怪物 / 稀有卡牌逻辑
- 不在实时路径处理全量随机状态
- 核心修正项不超过 4 个，新增需显式评审

### 7.4 首期动作空间边界

**首期搜索空间仅包含：**

- 从当前手牌中打出可合法使用的卡牌
- 选择合法目标
- 结束回合作为兜底动作

**暂不纳入搜索空间：**

- 药水使用（药水推荐由独立的 PotionRecommender 处理，不参与出牌序列搜索）
- 非卡牌主动能力
- 宠物 / 召唤物复杂控制
- 需完整引擎复刻才能准确模拟的特殊动作

> 这意味着系统不会推荐"先喝药再出牌"的组合序列。药水使用建议由药水域独立提供。

> 补充说明：为支持药水域的战术门控，出牌域可以发布“最优出牌线后剩余威胁”的**结果元数据**；这不会把药水动作重新纳入出牌搜索空间。

### 7.5 工作项

**步骤 2.1: 定义推荐接口**

新文件：

- `Scripts/AI/IPlayRecommender.cs`
- `Scripts/AI/PlayRecommendation.cs`

**步骤 2.2: 回合价值函数**

**组件职责边界（全局适用）：**

| 组件 | 唯一职责 | 明确不做 |
|---|---|---|
| `CandidateSequenceGenerator` | 生成候选出牌序列 | 不做评分、不做 UI |
| `ActionSequenceEvaluator` | 精排打分 | 不做生成、不做排序 |
| `FastHeuristic` | 粗排打分 | 不做完整评估 |
| `ValueFunction` | 定义评分维度 | 不做搜索 |
| `RuleBasedRecommender` | 编排 Generator + Evaluator | 不做 UI、不做线程控制 |
| `RecommendationManager` | 生命周期、缓存、取消、发布 | 不做评分、不做 UI |
| `CombatOverlay` | 展示推荐结果 | 不做计算 |

评分维度：

| 维度 | 说明 | 默认权重 |
|---|---|---|
| 生存价值 | 减少承伤、避免致死 | 1.0 |
| 输出价值 | 对高威胁目标伤害 | 0.8 |
| 斩杀价值 | 击杀敌人 | 1.2 |
| 状态价值 | Buff/Debuff 收益 | 0.6 |
| 资源价值 | 抽牌、回能、连锁 | 0.5 |
| 惩罚项 | 浪费、错误顺序等 | 各项独立 |

新文件：`Scripts/AI/Evaluation/ValueFunction.cs`

**步骤 2.3: 候选序列生成器（两阶段搜索）**

**阶段一：粗排（Fast Heuristic）**

| 粗排特征 | 计算成本 |
|---|---|
| 能量是否用满 | 极低 |
| 是否防止致死 | 低 |
| 是否达成斩杀 | 低 |
| 是否明显浪费 | 极低 |
| 非确定性截断 | 极低 |

新文件：`Scripts/AI/Evaluation/FastHeuristic.cs`

**阶段二：精排** 仅对 Beam Search 最终候选（10-15 个）执行完整评估。

**等价目标剪枝（Symmetry Breaking）**

**CancellationToken 批次检查：** 每 32 个节点检查一次。

**首期参数默认值（后续可根据 profiling 调整）：**

| 参数 | 默认值 | 说明 |
|---|---|---|
| Beam Width | 5 | 每层保留 Top-K |
| 最大搜索深度 | 10 | 手牌上限 |
| 最大候选节点数 | 500 | 含等价剪枝冗余 |
| 搜索内部时间预算 | 15ms | 超时返回当前最优 |
| 精排候选上限 | 15 | Beam 输出候选数 |
| 最终 Top-K 输出 | 3 | 返回 UI |
| 取消检查间隔 | 32 节点 | 批次检查 |

全链路：搜索 15ms + 精排 ~3ms + 管理器 ~2ms = < 20ms

新文件：

- `Scripts/AI/Generation/CandidateSequenceGenerator.cs`
- `Scripts/AI/Generation/TargetEquivalenceComparer.cs`

**步骤 2.4: 非确定性截断**

**���骤 2.5: 候选序列评估器（精排）**

新文件：`Scripts/AI/Evaluation/ActionSequenceEvaluator.cs`

**步骤 2.6: 核心乘区有限复刻**

| 修正项 | 用途 |
|---|---|
| Strength | 修正攻击伤害 |
| Dexterity | 修正防御格挡 |
| Vulnerable | 修正受伤倍率 |
| Weak | 修正攻击倍率 |

新文件：`Scripts/AI/Evaluation/EvaluationScratchpad.cs`

**步骤 2.7: 热路径内存策略**

> **落地策略：** Phase 2 先实现功能正确且可 profile 的版本（允许合理的堆分配），在 Golden Cases 与 profiler 数据确认瓶颈后，再逐步替换为近零分配实现。粗排阶段从一开始就设计为零分配（因为接口简单），精排和管理器阶段允许首版使用常规集合，后续按 profiler 结果优化。

**步骤 2.8: 推荐置信度**

输出：High / Medium / Low。

**步骤 2.9: 推荐管理器**

| 参数 | 默认值 |
|---|---|
| 防抖窗口 | 80ms |
| 最大重算频率 | 4 次/秒 |
| 过期计算取消 | 启用 |

新文件：`Scripts/AI/Recommendation/RecommendationManager.cs`

### 7.6 性能预算

**目标值：**

| 指标 | 目标 |
|---|---|
| 单次全链路 | < 20ms |
| 重算频率 | <= 4 次/秒 |
| UI 刷新 | 不阻塞动画 |

**告警阈值：**

| 条件 | 日志 |
|---|---|
| 单次 > 20ms | Debug |
| 单次 > 50ms | Warn |
| 连续 5 次 > 20ms | Warn + 触发退化 |

**自适应退化策略：**

| 级别 | 措施 | 恢复 |
|---|---|---|
| L1 | 精排从 15 降至 8 | 连续 10 次正常 |
| L2 | Beam Width 从 5 降至 3 | 连续 10 次正常 |
| L3 | 防抖升至 200ms | 连续 10 次正常 |
| L4 | 跳过精排 | 连续 10 次正常 |

### 7.7 验证标准

- 合法推荐序列
- combo 顺序识别
- 非确定性截断稳定
- 同一快照下结果稳定
- 满足性能预算
- 等价目标剪枝正确
- 粗排/精排协作正常
- 自适应退化正确

### 7.8 出牌推荐升级方向 [后 MVP]

以下为 MVP 稳定交付后，出牌推荐域投入产出比最高的升级方向。所有新增逻辑均须满足现有性能预算（单次全链路 < 20ms）；新增核心乘区需走 §7.3 的评审流程。

#### 7.8.1 敌人意图感知与战术窗口

**动机：** 当前设计只消费 `TotalExpectedIncomingDamage`，未利用意图的战术含义。敌人蓄力回合本应是安全输出窗口，大攻击前夕应切防御——这些信息在 `AbstractIntent` 中已可获取。

**实现位置：** 合并入 `CombatAnalyzer.cs`（属于衍生分析层，不新增独立文件）。

```csharp
public enum TacticalWindow
{
    FreeOffense,      // 敌人蓄力/Buff中，可安全输出
    MustDefend,       // 大伤害即将到来，必须防御
    SetupTurn,        // 敌人在叠状态，应抢先处理
    BurstOpportunity, // 敌人低血，斩杀窗口
    Unknown
}

public record EnemyTacticalProfile
{
    public TacticalWindow Window { get; init; }
    public float LethalThreshold { get; init; }    // 斩杀线（effectiveHp）
}
```

> `EnemyTacticalProfile` 仅保留 `Window` 和 `LethalThreshold` 两个字段。`UrgencyScore`、`EstimatedSafeTurns`、`IsCharging`、`IsBuffing` 在下游无消费方，砍除。

**核心逻辑：** 根据意图类型推断战术窗口，优先级为 `BurstOpportunity > MustDefend > FreeOffense > SetupTurn > Unknown`。

**对评估器的影响：** 动态权重查表函数内联到 `ValueFunction.cs`（单查表函数不需独立文件）：

| 窗口 | Survival | Offense | Kill | Status | Resource |
|---|---|---|---|---|---|
| FreeOffense | 0.3 | 1.2 | 1.3 | 0.8 | 0.7 |
| MustDefend | 1.5 | 0.3 | 1.0 | 0.2 | 0.3 |
| BurstOpportunity | 0.2 | 1.0 | 2.0 | 0.1 | 0.1 |
| SetupTurn | 0.6 | 1.0 | 1.0 | 1.2 | 0.6 |

**性能成本：** ~0.1ms（纯枚举判断 + 查表），完全在预算内。

#### 7.8.2 Power 牌跨回合折现模型

**动机：** Power 牌（如 Demon Form、Noxious Fumes）在本回合没有即时数值输出，但却是赢下长期战斗的关键。当前评估器无法正确衡量其价值。

**实现位置：** 嵌入 `ActionSequenceEvaluator`，对 Power 类型的牌消费预标注的每回合增量价值。

**方案：** 采用静态预标注 `future_value_per_turn` 替代运行时 `EstimateAttacksPerTurn()`。后者需要牌组频率分析，首期不具备条件。

```csharp
// Power 牌在知识库/Tag 层预标注 future_value_per_turn
// 评估时直接查表折现，无需运行时推断每回合出牌次数
float perTurnValue = card.GetTagFloat("future_value_per_turn");
float discountFactor = 0.85f;
int turns = Math.Clamp(estimatedRemainingTurns, 1, 8);
float totalValue = 0f;
for (int t = 1; t <= turns; t++)
    totalValue += perTurnValue * MathF.Pow(discountFactor, t);
```

**关键约束：**

- `estimatedRemainingTurns` 基于敌人总血量 / 预估每回合输出，clamp [1, 8]
- 折现因子 0.85 保证短期价值仍有优势
- `MustDefend` 窗口下 Power 价值被权重压制（依赖 7.8.1）
- `future_value_per_turn` 作为事实标签维护，与事件/遗物的 Tag 架构一致

**性能成本：** ~0.05ms（查表 + 简单循环）。

#### 7.8.3 斩杀聚焦与目标优先级

**动机：** 击杀一个敌人 = 永久移除一个伤害源，在尖塔中价值极高。当前设计有 KillPriority 但缺乏精确斩杀线计算。

**实现位置：** 合并入 `CombatAnalyzer.cs`（斩杀线分析属于衍生分析层，复用 `EnemyTacticalProfile.LethalThreshold`，不新增独立文件）。

```csharp
public record KillLineResult
{
    public int TargetIndex { get; init; }
    public bool IsKillable { get; init; }
    public float OverkillWaste { get; init; }      // 过杀浪费
    public float DamageNeeded { get; init; }        // 精确击杀需要的伤害
    public float DamageAvailable { get; init; }     // 可用伤害（考虑 Str/Vuln）
}
```

**评估器集成：** 候选序列如果能击杀一个敌人，获得额外 `KillBonus`；如果能全场清除，获得巨额加分。过杀浪费作为负向惩罚纳入评分。

#### 7.8.4 防御精算：恰好防御 vs 过度防御

**动机：** 尖塔高手的标志之一是"恰好防住"——不浪费牌在多余的格挡上。当前设计缺乏这个概念。

**实现位置：** 内联到 `ValueFunction.cs`

```csharp
public float CalculateDefenseEfficiency(
    float totalBlockGained, float expectedIncoming, TacticalWindow window)
{
    if (window == TacticalWindow.FreeOffense)
        return -totalBlockGained * 0.3f;         // 安全回合叠甲 = 浪费
    float surplus = totalBlockGained - expectedIncoming;
    if (surplus < 0)  return surplus * 1.0f;      // 防御不足：线性惩罚
    if (surplus <= 5)  return 0f;                  // 恰好防住（±5 容差）
    return -(surplus - 5) * 0.15f;                 // 过度防御：递增惩罚
}
```

依赖 7.8.1 的 `TacticalWindow` 判断当前窗口类型。

#### 7.8.5 Combo 识别（Tag Bitmask 内联）

**动机：** 某些牌组合有超线性收益（如易伤 + 重击、抽牌 + 0 费牌、力量 + 多段攻击）。

**方案：** 不新增独立 `ComboDetector.cs`。改用 Tag bitmask 内联到粗排阶段：

- 卡牌在 Tag 层预标注 `combo_role` 位（如 `AppliesVuln`、`HeavyHit`、`DrawEngine`、`ZeroCost`）
- 粗排扫描手牌时用位与运算检测互补 combo pair
- 命中时给 Beam Search 对应展开方向加优先级 boost

**优势：** 与事件/遗物的 Tag 架构一致；无 LINQ / List 堆分配；O(n) 位运算，性能可忽略。

> 原设计的 `ComboDetector.cs` 使用 LINQ + `List<ComboHint>` 在热路径分配堆内存，且与 Tag 方案功能重叠，已删除。

#### 7.8.6 推迟方向

**出牌顺序感知 — 全量前向模拟（推迟至 v7.3）**

原 ForwardState 方案将 `EvaluationScratchpad` 升级为包含 `PerEnemyState[]`（每敌人 HP/Block/Vuln/Weak/Poison）的全量前向追踪器。实质为引擎复刻，与 §7.3 "核心乘区 ≤ 4，新增需显式评审"的约束直接矛盾，scope creep 风险极高。

首期保持 `EvaluationScratchpad` 仅追踪 4 个乘区（Strength / Dexterity / Vulnerable / Weak）不变。序列内顺序收益（如"先 Bash 再 Heavy Strike"）已由现有乘区修正捕获。全量前向模拟留作 v7.3 升级方向，届时需配套完整的偏差度量框架。

**自适应评估校准 — OutcomeTracker（推迟至扩展一期）**

记录每回合推荐 vs 实际结果的偏差（预测承伤/输出/击杀 vs 实际值），为权重微调提供数据支撑。当前消费方式未定义（手动分析？自动回写？到 LLM？），过早实现无意义。移至扩展一期，与 P4 LLM 复盘同期设计消费链路后再落地。

新文件（扩展一期）：`Scripts/AI/Calibration/OutcomeTracker.cs`

#### 7.8.7 依赖关系与优先级

```
7.8.1 敌人意图感知 ←── 最高优先、无依赖、投入产出比最高
  ├── 7.8.2 Power 折现 (依赖 TacticalWindow)
  ├── 7.8.4 防御精算 (依赖 TacticalWindow)
  └── 7.8.3 斩杀聚焦 (可独立，但与 7.8.1 配合效果最佳)
7.8.5 Combo bitmask ←── 独立可做，依赖 Tag 层就绪
```

建议执行顺序：7.8.1 → 7.8.2 + 7.8.4（可并行） → 7.8.3 → 7.8.5

---

## 8. Phase 3: 游戏内浮层 UI [MVP]

### 8.1 目标

以稳定、低打扰、主线程安全的方式展示推荐结果。

### 8.2 UI 原则

- 默认简洁，可展开解释
- 不遮挡关键游戏信息
- 结果稳定，不频繁闪烁
- 不伪装成绝对正确答案
- 支持多层 Overlay 并存

**栈式 UI 状态机模型：**

`OverlayManager` 采用**栈式状态机**管理 Overlay 层级。

**单一真相源原则：** Overlay 的显示、隐藏、Push、Pop 完全由 `OverlayManager` 统一控制。各域的 Overlay（CombatOverlay、RouteOverlay 等）不得自行判断自己的生命周期，只响应 OverlayManager 的指令。这避免了多域并存时生命周期分散、清理漏节点、场景切换残留 UI 等问题。

**状态栈行为：**

| 操作 | 栈行为 |
|---|---|
| 进入战斗 | Push CombatOverlay |
| 战斗中打开药水面板 | Push PotionOverlay |
| 关闭药水面板 | Pop PotionOverlay |
| 战斗结束进入选卡 | 清空 + Push CardRewardOverlay |
| 进入地图 | 清空 + Push RouteOverlay |

**层级管理：**

- 入栈时根据栈深度自动调整 Z-Index
- 栈顶获得完整交互权
- 非栈顶降低透明度或根据配置隐藏
- 栈深度上限 4，超限自动清空重建

### 8.3 工作项

**步骤 3.1: Overlay 架构**

新文件：`Scripts/UI/OverlayManager.cs`

**步骤 3.2: 出牌推荐展示**

新文件：`Scripts/UI/CombatOverlay.cs`

**步骤 3.3: 主线程刷新**

- `_Process` 第一行捕获局部引用
- 仅 Version 变化时刷新
- 所有操作前 `IsInstanceValid()`

**步骤 3.4: 配置项**

**UserConfig（用户可见）：**

| 配置项 | 类型 | 默认值 |
|---|---|---|
| AI 辅助总开关 | bool | true |
| 是否显示出牌顺序 | bool | true |
| 是否显示详细理由 | bool | false |
| Top-N 显示数量 | int | 3 |
| 浮层位置 | enum | Right |
| 最低显示置信度 | enum | Low |
| 是否启用异步复盘 | bool | false |
| 是否启用路线推荐 | bool | true |
| 是否启用选卡推荐 | bool | true |
| 是否启用事件推荐 | bool | true |
| 是否启用药水推荐 | bool | true |
| 是否启用遗物评估 | bool | true |
| 非战斗域 LLM 辅助 | bool | false |

**DevConfig（调试模式可见）：**

| 配置项 | 类型 | 默认值 |
|---|---|---|
| Beam Width | int | 5 |
| 最大搜索深度 | int | 10 |
| 最大候选节点数 | int | 500 |
| 搜索时间预算 | ms | 15 |
| 精排候选上限 | int | 15 |
| 防抖窗口 | ms | 80 |
| 价值函数权重组 | float[] | 见 7.5 |
| 日志级别 | enum | Info |
| 导出 Snapshots | bool | false |
| 性能 Profiling | bool | false |
| 结果粘性时长 | ms | 500 |
| LLM 超时 | ms | 5000 |
| 路线前瞻深度 | int | 3 |
| Overlay 栈深度上限 | int | 4 |

新文件：`Scripts/Config/AITTKConfig.cs`

### 8.4 验证标准

- 各域 UI 稳定显示
- 无跨线程崩溃
- 关闭后无残留
- 不同分辨率正确
- 场景切换正确
- 多层并存 Z-Index 正确
- 栈异常自动恢复
- 各域 Overlay 不自行控制生命周期
- 中文文本正确渲染（所有 Overlay 使用 `OverlayFonts` 系统字体回退链）

---

## 9. Phase 4: 异步战术复盘与 LLM [扩展一期]

### 9.1 目标

本地 LLM 用于非实时的复盘与解释增强，并为非战斗域提供异步辅助。

### 9.2 定位

**LLM 负责：**

- 回合结束后战术点评（含玩家实际出牌 vs AI 推荐对比）
- 战斗结束后总结
- 自然语言解释
- 非战斗域异步辅助分析（事件 / 选卡 / 遗物）
- 未收录事件效果推断

**LLM 不负责：**

- 战斗内实时排序
- 任何域的自动执行

**非战斗域调用模式：**

```
规则引擎即时出基线 -> 立即显示
          |
     (同时异步)
          |
   LLM 返回后叠加显示
          |
   超时/不可用 -> 仅规则推荐
```

**隐私：** 所有数据仅发送至本地 Ollama（`localhost:11434`），不上传云端。

### 9.3 工作项

**步骤 4.1: LLM 复盘客户端**

新文件：`Scripts/AI/Review/LLMReviewClient.cs` — 共享 Ollama HTTP 客户端（GenerateAsync / IsAvailableAsync / ExtractJsonPayload）。

**步骤 4.2: Prompt 分层工程**

Prompt 采用四层结构，由 `LLMPromptBuilder` 统一编排：

```
LLMPromptBuilder
├── SystemPrompt           (全局角色定义 + 输出格式约束 + 反面约束)
├── CombatReviewPrompt     (回合复盘: ContextSerializer 压缩 + 实际出牌 + AI 推荐)
├── BattleSummaryPrompt    (战斗总结: 回合数 + HP 变化 + 胜负)
├── EventAdvisorPrompt     (事件辅助: 事件描述 + 选项 + RunContext 摘要)
├── CardRewardPrompt       (选卡辅助: 候选牌 + 牌组现状 + 威胁窗口)
└── ContextSerializer      (将 Snapshot/RunContext 压缩为 Token 高效的文本)
```

每个 Prompt 模板包含：

| 要素 | 说明 |
|---|---|
| 角色定义 | "你是杀戮尖塔2的战术顾问" — 全局 SystemPrompt |
| 输出格式 | 强制 JSON schema（verdict / reasoning / confidence） |
| 上下文压缩 | ContextSerializer → 精简人类可读摘要 |
| 反面约束 | "不要推荐自动执行"、"不要编造不存在的卡牌效果" |
| Few-shot 示例 | 1 个标准回答范例（提升小模型输出稳定性） |

新文件：
- `Scripts/AI/Review/LLMPromptBuilder.cs` — Prompt 编排 + TokenBudget 常量
- `Scripts/AI/Review/ContextSerializer.cs` — Snapshot/RunContext → 精简文本

**步骤 4.3: 结构化输出契约 + 容错解析**

所有 LLM 输出强制 JSON 格式（Ollama `format: "json"`），C# 侧三级容错：

1. 直接 `JsonSerializer.Deserialize`
2. 正则提取 JSON 块 `{...}`
3. 全部失败 → 返回 null，降级为纯规则推荐

新文件：
- `Scripts/AI/Review/LLMResponseSchema.cs` — 各场景响应 DTO（TurnReviewResponse / CombatSummaryResponse / EventAdvisorResponse / CardRewardResponse）
- `Scripts/AI/Review/LLMResponseParser.cs` — `TryParse<T>()` 容错解析 + `NormalizeConfidence()` 归一化

**步骤 4.4: Token 预算（按场景分配）**

| 场景 | 核心输入 | 输入预算 | 输出预算 |
|---|---|---|---|
| 回合复盘 | CombatSnapshot 精简 + 实际出牌 + AI 推荐 | 600 tok | 200 tok |
| 战斗总结 | 回合数 + HP + 敌人 | 500 tok | 300 tok |
| 事件辅助 | 事件描述 + 选项 + RunContext | 250 tok | 150 tok |
| 选卡辅助 | 候选牌 + 牌组摘要 + 威胁窗口 | 350 tok | 200 tok |
| 遗物辅助（后续） | 遗物描述 + 牌组标签 | 200 tok | 150 tok |

ContextSerializer 负责将完整 Snapshot 压缩为人类可读摘要（非完整 JSON 序列化），确保不超预算。

**步骤 4.5: 请求去重与结果缓存**

新文件：`Scripts/AI/Review/LLMRequestCache.cs` — 基于 prompt SHA256 Hash 去重，LRU 缓存（容量 20 条），避免玩家反复开关界面时重复调用。

**步骤 4.6: 域适配层**

新文件：
- `Scripts/AI/Review/ILLMDomainAdapter.cs` — 域适配接口（DomainName / MaxInputTokens / MaxOutputTokens / ShouldRequest / BuildPrompt / ParseResponse）
- `Scripts/AI/Review/LLMDomainAdapters.cs` — EventLLMAdapter / CardRewardLLMAdapter 具体实现

`ShouldRequest()` 方法：如果规则引擎已给出 High confidence 推荐，可跳过 LLM 调用，节省计算资源。

**步骤 4.7: 玩家实际出牌采集**

新文件：
- `Scripts/Models/TurnPlayedSequence.cs` — PlayedCardRecord / TurnPlayedSequence 模型
- `Scripts/Collectors/PlayedCardTracker.cs` — Harmony Patch `Hook.AfterCardPlayed`，每张牌打出后记录

CombatCollector 在 OnTurnStarted / OnTurnEnded / OnCombatEnded 中调用 PlayedCardTracker 生命周期钩子，回合结束时快照化供 TacticalReviewService 对比分析。

**步骤 4.8: 复盘编排服务**

文件：`Scripts/AI/Review/TacticalReviewService.cs` — 集成 LLMReviewClient + LLMPromptBuilder + LLMRequestCache + LLMResponseParser。Fire-and-forget 异步调用，结果通过 volatile + Interlocked revision 暴露给 UI。

**步骤 4.9: 非战斗域 LLM 辅助**

文件：`Scripts/AI/Review/LLMDomainAdvisor.cs` — 事件域专用 Ollama 异步辅助入口（已实现 IEventLlmAdvisor）。

**推荐模型表：**

| 模型 | 参数量 | 中文 | 推荐场景 | 最低 VRAM |
|---|---|---|---|---|
| Qwen3-8B | 8B | 优秀 | 首选（复盘 + 全域辅助） | ~6GB |
| Qwen2.5-7B | 7B | 优秀 | 稳定备选 | ~5GB |
| Qwen3-4B | 4B | 良好 | 低配（仅事件/遗物辅助） | ~3GB |
| Phi-3-mini | 3.8B | 较弱 | 最低配（英文为主） | ~3GB |

> 注：Llama3 系列中文能力弱，不推荐。Qwen3 支持 thinking mode，复盘场景可启用（代价是更慢）。

### 9.4 验证标准

**工程验证：**

- LLM 异步返回，不阻塞游戏线程
- 失败不影响规则推荐（三级降级：缓存 → 重试 → null → 纯规则）
- Token 预算按场景表执行（ContextSerializer 保证）
- Ollama 不可用时自动降级
- LLMRequestCache 避免重复请求（相同 prompt hash 命中缓存）

**LLM 输出质量验证：**

| 验证项 | 标准 | 方法 |
|---|---|---|
| 输出格式合规率 | > 95% 返回可解析 JSON | 自动化测试 |
| 事件推荐与规则一致率 | 已收录事件 > 80% 一致 | 对比测试 |
| 幻觉率 | < 5% 提及不存在的卡牌/效果 | 人工抽检 |
| 推荐可解释性 | reasoning 字段非空且相关 | 人工抽检 |
| 响应时间 P95 | < 3s（8B 模型） | 性能测试 |

---

## 10. Phase 5: RunContext 与路线推荐 [扩展一期]

### 10.1 目标

建立全局运行上下文，实现路线推荐。

### 10.2 RunContext 工作项

**步骤 5.1: RunContext 数据采集与 Hydration**

**增量更新（Event-driven）：** 基于 Hook 系统精准订阅游戏状态变化事件：

| Hook / 事件 | 更新的字段 | 清除衍生缓存 |
|---|---|---|
| `CombatManager.CombatWon` | 全量 Hydrate（战后多变化同时发生） | 全部 |
| `CombatManager.CombatEnded` | `PlayerRunState.CurrentHp` | 无 |
| `RunManager.RoomEntered` | `RunProgress`（楼层/Act） | 无 |
| `RunManager.ActEntered` | `RunProgress` + `MapState`（全量重建） | 全部 |
| `RunManager.RunStarted` | 全量 Hydrate | 全部 |
| `Player.GoldChanged` | `PlayerRunState.Gold` | 无 |
| `Hook.AfterPotionProcured/Used/Discarded` | `PotionInventory` | 无 |
| 卡牌加入/移除牌组 | `DeckComposition`（Version++） | `FunctionalProfile` + `ThreatWindow` |

**Hook 订阅失败降级：** 若某个 Hook 不可用（API 变更），退化为该域的场景切换全量更新，不影响其他 Hook。

**全量重建（Hydration）：**

| 触发场景 | 行为 |
|---|---|
| Mod 首次加载（游戏已在进行中） | 全量重建 |
| Save & Quit 后重新加载 | 检测空/过期，全量重建 |
| 进入任何新场景 | 一致性校验，不一致则重建 |

**全量重建流程：**

```
Player.Deck -> DeckComposition
Player.Relics -> RelicInventory
Player.Potions -> PotionInventory
Player (HP/Gold) -> PlayerRunState
IRunState (Act/Floor/Map) -> RunProgress + MapState
MapState -> ThreatWindow (衍生, 懒计算)
HistoricalPerformance -> 填默认值 + 标记近似
标记 IsHydrated = true
```

**一致性校验：**

- `DeckComposition.TotalCardCount` == `Player.Deck.Count`
- `RelicInventory.Length` == `Player.Relics.Count`
- `PlayerRunState.CurrentHp` == `Player.CurrentHp`
- 任何不一致 -> 全量重建 + Warn

新文件：

- `Scripts/Models/RunContext.cs`
- `Scripts/Models/DeckComposition.cs`
- `Scripts/Models/FunctionalProfile.cs`
- `Scripts/Models/SurvivalGapAnalysis.cs`
- `Scripts/Collectors/RunContextCollector.cs`

**步骤 5.2: 牌组功能分析器 + 威胁窗口分析器**

**DeckFunctionalAnalyzer（不识别"流派"，分析功能性指标）：**

| 指标 | 计算方式 |
|---|---|
| 单体输出/回合 | 攻击牌均伤 x 可出牌数估算 |
| AOE 输出/回合 | AOE 牌可用性和伤害 |
| 格挡/回合 | 防御牌平均格挡 |
| 成长潜力 | 缩放牌数量和质量 |
| 抽牌能力 | 抽牌牌数量 |

**ThreatWindowAnalyzer：**

基于 `MapState + RunProgress + FunctionalProfile + PlayerRunState`，分析近期威胁与生存缺口。

当前首期策略：

- `NextBossDistance = FloorsToNextBoss`
- `NextEliteDistance` 通过 `MapState.AllPoints` 中 `PointType == "Elite"` 且 `Coord.Row > CurrentCoord.Row` 的最近节点求得
- `SurvivalGapAnalysis` 采用量化 Gap：`BlockGap / AoeGap / SingleTargetDamageGap / ScalingGap / BurstDamageGap`
- `ThreatLevel` 采用规则判定：`Critical -> High -> Medium -> Low`
- `KnownUpcomingEliteTypes` 首期固定为空数组，保留字段供未来扩展

> **设计原则：永远不要因为"流派匹配"而推荐一张不解决当前问题的牌。**

新文件：

- `Scripts/AI/CardReward/DeckFunctionalAnalyzer.cs`
- `Scripts/AI/CardReward/ActThreatProfile.cs`
- `Scripts/AI/CardReward/ThreatWindowAnalyzer.cs`

### 10.3 路线推荐工作项

**步骤 5.3: 路线数据采集**

**触发时机：** 地图界面可交互且存在多个候选分支时（非动画播放中，非不可交互状态）。

**当前首期采集策略：**

- Collector 只在主线程访问游戏 runtime object
- 以 `RunManager.RoomExited / RoomEntered / RunStarted` 驱动采集生命周期
- 仅当地图界面打开且 `CurrentMapPoint.Children.Count > 1` 时产出 `RouteSnapshot`
- 前瞻路径使用深度 3 的 BFS，从每个直接子节点展开，路径总数上限 50
- 若只有 1 个子节点，则直接返回 `null`（无推荐必要）

新文件：`Scripts/Collectors/RouteCollector.cs`

**步骤 5.4: 路线快照**

新文件：

- `Scripts/Models/RouteSnapshot.cs`
- `Scripts/Models/RouteRecommendation.cs`

**步骤 5.5: 路线评估器**

| 维度 | 说明 |
|---|---|
| 节点基础价值 | Monster / Elite / RestSite / Shop / Treasure / Event / Boss / Unknown |
| 路径累计价值 | `Σ(NodeValue[i] × DistanceDecay[i])`, 衰减 = `[1.0, 0.7, 0.5]` |
| Shop 额外加分 | 基础打击/防御牌占比 > 40% 时，商店可移除废牌 |
| HP 安全边际修正 | 低血路径含 Elite 时整条路径 × 0.5 |
| Boss 准备度修正 | Boss 临近且路径无 RestSite、血量不足时整条路径 × 0.7 |
| 方向最终得分 | 以该方向为第一步的所有前瞻路径中最大 `PathValue` |

**输出契约：** `IRouteRecommender.Recommend(RouteSnapshot, RunContext) -> RouteRecommendation[]`

**置信度规则：**

- Top-1 与 Top-2 分差 `> 0.3` -> `High`
- 分差 `0.1 ~ 0.3` -> `Medium`
- 分差 `< 0.1` -> `Low`

新文件：

- `Scripts/AI/Route/IRouteRecommender.cs`
- `Scripts/AI/Route/RouteRecommender.cs`

**步骤 5.6: 路线 UI**

**首期展示策略：**

- 默认折叠，仅显示每个方向的排名、分数条和 1 条核心理由
- Top-1 高亮显示
- 展开后显示最优前瞻路径，如 `精英 -> 休息 -> 商店`
- 低置信度时显示警示标记
- 通过版本号变化驱动刷新，避免 UI 抖动
- 面板仅保留最小交互区域，尽量不遮挡地图可点击节点

新文件：`Scripts/UI/RouteOverlay.cs`

### 10.4 验证标准

- RunContext 整局稳定维护
- **Save & Quit 后 Hydration 正确重建**
- **一致性校验检测不一致并自动重建**
- **Hydration 失败时非战斗域被正确禁用**
- DeckFunctionalAnalyzer 输出功能性指标
- ThreatWindowAnalyzer 识别生存缺口
- 路线推荐 2-3 层前瞻正常
- 低血量（约 25%）时，`RestSite > Monster`
- 高金币（约 300）时，`Shop > Monster`
- 路径含 `Elite` 且 HP < 40% 时，整条路径得分被显著折价
- 只有 1 个子节点时，`RouteCollector.TryCollect` 返回 `null`
- BFS 路径数达到 50 时停止，不超出上限

---

## 11. Phase 6: 选卡 / 事件 / 药水 / 遗物推荐 [扩展一期]

### 11.1 卡牌奖励推���（威胁驱动）

**触发时机：** 战斗胜利后卡牌选择界面展开且可点击时。

**评估优先级（显式排序）：**

1. **生存底线**：ThreatLevel = Critical 且牌直接解决缺口 -> 大幅加分
2. **威胁解决**：牌的功能与 SurvivalGaps 匹配 -> 主要加分
3. **地板价值**：牌的通用强度（独立于构筑） -> 基础分
4. **膨胀惩罚**：牌组过厚 -> 全局扣分，"跳过"加分
5. **协同加分**：与已有牌/遗物配合 -> 次要加分（**权重上限不超过总分的 20%**）

> **设计原则：永远不要因为"流派匹配"而推荐一张不解决当前问题的牌。协同价值是锦上添花，不是决策主因。**

新文件：

- `Scripts/Collectors/CardRewardCollector.cs`
- `Scripts/Models/CardRewardSnapshot.cs`
- `Scripts/AI/CardReward/CardRewardRecommender.cs`
- `Scripts/UI/CardRewardOverlay.cs`

### 11.2 事件推荐（事实 + 策略类 + LLM 兜底）

**触发时机：** 事件选项已展开且可点击时。

**三层分离：**

| 层 | 职责 | 格式 |
|---|---|---|
| 事实层 | 客观效果描述 | `EventEffects.json` |
| 策略层 | 动态价值计算 | `EventOptionEvaluator.cs` |
| 兜底层 | 未收录事件 | `LLMDomainAdvisor.cs` |

EventEffects.json 仅存事实（如 "Heal 5"、"MaxHpDown 5"），不含评估逻辑。EventOptionEvaluator 根据 RunContext 动态计算价值（满血时 Heal 价值为 0，低血时极高）。

新文件：

- `Scripts/Collectors/EventCollector.cs`
- `Scripts/Models/EventSnapshot.cs`
- `Scripts/AI/Event/EventRecommender.cs`
- `Scripts/AI/Event/EventEffectRegistry.cs`
- `Scripts/AI/Event/EventOptionEvaluator.cs`
- `Scripts/Data/EventEffects.json`
- `Scripts/UI/EventOverlay.cs`

### 11.3 药水推荐

**触发时机（基于 Hook 精确触发）：**

| 子场景 | 触发 Hook / 事件 | 说明 |
|---|---|---|
| 拾取弹窗 | `Hook.ShouldProcurePotion` | 药水即将被拾取时自动触发推荐 |
| 战斗前准备 | `Hook.BeforeRoomEntered` + room 类型为 Monster/Elite/Boss | 进入战斗房间前评估是否使用 Buff 类药水 |
| 战斗中关键节点 | 出牌域 post-line threat 元数据 | `IsLethalAfterBestLine` 为 true 时触发保命药水推荐 |

**工程约束：**

1. **严格拆分两类策略接口，禁止单一评估函数混用上下文。**
   - `InventoryPotionEvaluator`：用于拾取弹窗和战斗前准备阶段，只评估保留价值、槽位稀缺性与替换价值。
   - `TacticalPotionUsageEvaluator`：用于战斗中关键节点，只评估当前战术收益，**绝不**与长期保留价值混算。

2. **战斗药水提示必须由出牌域的 post-line threat 门控。**
   - 输入不是原始 `CombatSnapshot.TotalExpectedIncomingDamage`，而是最优出牌线执行后仍剩余的 `UnmitigatedThreatAfterBestLine` / `IsLethalAfterBestLine`。
   - 若最优出牌线已完全化解威胁，则药水域不得“抢活”弹出多余提示。

3. **致死缺口场景采用硬门槛而非加权折中。**
   - 若最优出牌线后仍致死，则保命类药水（防御/续航）获得压倒性优先级，强制前置推荐。
   - 成长型/长线型药水在此场景不得因保留价值而压过止损建议。

4. **满槽替换必须使用标准 max-delta 查找。**
   - 遍历当前每一瓶药水，计算 `Value(new) - Value(current[i])`。
   - 仅当最大净增值高于替换阈值时才建议替换，否则建议跳过，避免同价值药水反复横跳。

| 子场景 | 核心维度 |
|---|---|
| 拾取弹窗 | 保留价值 / 槽位稀缺性 / max-delta 替换 |
| 战斗前准备 | Elite/Boss 保留价值（基于 ThreatWindow） |
| 战斗中关键节点 | post-line 剩余威胁 / 当前止损收益 |

新文件：

- `Scripts/Collectors/PotionCollector.cs`
- `Scripts/Models/PotionSnapshot.cs`
- `Scripts/AI/Potion/PotionRecommender.cs`
- `Scripts/AI/Potion/IPotionInventoryEvaluator.cs`
- `Scripts/AI/Potion/IPotionTacticalUsageEvaluator.cs`
- `Scripts/AI/Potion/InventoryPotionEvaluator.cs`
- `Scripts/AI/Potion/TacticalPotionUsageEvaluator.cs`
- `Scripts/AI/Potion/PotionHeuristics.cs`
- `Scripts/UI/PotionOverlay.cs`

### 11.4 遗物价值评估（标签 + 策略类）

**触发时机：** 获得遗物选择确认前（精英奖励/商店/事件）。

RelicTags.json 仅存功能标签（如 `["OnAttackPlayed", "GrantsStrength"]`），不含评估逻辑。RelicValueEvaluator 根据标签 + RunContext 动态计算价值。

新文件：

- `Scripts/Collectors/RelicCollector.cs`
- `Scripts/Models/RelicSnapshot.cs`
- `Scripts/AI/Relic/RelicRecommender.cs`
- `Scripts/AI/Relic/RelicTagRegistry.cs`
- `Scripts/AI/Relic/RelicValueEvaluator.cs`
- `Scripts/Data/RelicTags.json`
- `Scripts/UI/RelicOverlay.cs`

### 11.5 未知项退化策略

当知识库未覆盖、标签缺失或效果解析失败时，按以下优先级降级：

1. **若有可识别的客观效果** -> 展示客观描述 + 低置信推荐
2. **若存在保守模板规则**（如"获得遗物通常为正收益"）-> 输出低置信模板建议
3. **若启用本地 LLM 且可用** -> 异步提供补充分析，标注"AI 推测"
3.5. **若事件选项执行后通过 Hook 监听到了状态变化**（如 HP/金币/卡牌变动）-> 展示观察到的实际效果 + 低置信建议，标注"基于观察推测"
4. **否则** -> 明确标注"暂无可靠建议，请自行判断"
> **原则：系统宁可说"不知道"，也不在数据不足时"装懂"给出高置信推荐。**

### 11.6 验证标准

- **威胁驱动正确：高威胁场景下优先推荐解决缺口的牌**
- **流派陷阱测试通过：不因协同匹配而忽视生存需求**
- 事件知识库覆盖常见事件
- LLM 兜底可处理未收录事件
- 未知项退化策略正确执行
- 遗物标签���策略类联动正确

---

## 12. 测试、评估与回归

### 12.1 目标

建立稳定的离线回放与回归测试体系。

### 12.2 Golden Cases

**出牌域 [MVP]：**
- 必须优先防御、可斩杀、AOE 最优、先状态再攻击
- 0 费链路、非确定性截断
- 多等价目标、高能量多手牌

**路线域 [扩展一期]：**
- 低血量优先休息点
- 有金币时商店价值高
- Boss 前避免连续精英
- 只有 1 个候选分支时不产出 RouteSnapshot
- BFS 前瞻路径数到 50 时截断

**选卡域 [扩展一期]：**
- 牌组过厚推荐跳过
- 缺 AOE 时 AOE 牌加分
- **流派陷阱测试：有毒牌基础但下一层高伤精英，应推荐防御牌**
- **跳过测试：功能完整偏厚牌组，三张中等质量，应推荐跳过**
- **生存缺口测试：血量低于 30%，防御/治疗牌大幅加分**

**RunContext [扩展一期]：**
- **Hydration 测试：Save & Quit 后重建正确**
- **一致性校验测试：不一致时自动重建**

**药水域 [扩展一期]：**
- **策略拆分测试：战术用药不得与长期保留价值混算**
- **门控测试：最优出牌线已解掉威胁时，不弹战斗药水提示**
- **致死缺口测试：最优出牌线后仍致死时，保命药水必须前置**
- **替换测试：满槽拾取必须按 max-delta + threshold 决策**

### 12.3 质量指标

| 指标 | 适用域 |
|---|---|
| 推荐合法率 | 出牌 |
| 必防正确率 | 出牌 |
| Lethal 正确率 | 出牌 |
| Combo 顺序识别率 | 出牌 |
| Top-1 人工接受率 | 所有域 |
| 平均耗时 / P99 耗时 | 出牌 |
| GC 次数/峰值 | 出牌 |
| 高置信正确率 | 所有域 |
| 退化触发频率 | 出牌 |
| 事件覆盖率 | 事件 |
| 功能分析准确率 | 选卡/遗物 |
| 威胁驱动正确率 | 选卡 |
| Hydration 成功率 | RunContext |

---

## 13. Phase 7: 后续扩展

- 商店购买推荐
- 休息点选择推荐
- 多角色构筑模板库
- 社区贡献知识库更新
- 跨局统计与玩家画像

---

## 14. 关键文件清单

| 文件 | 阶段 |
|---|---|
| `Scripts/Collectors/CombatCollector.cs` | P1 [MVP] |
| `Scripts/Models/CombatSnapshot.cs` | P1 [MVP] |
| `Scripts/Models/PlayerStateInfo.cs` | P1 [MVP] |
| `Scripts/Models/EnemyStateInfo.cs` | P1 [MVP] |
| `Scripts/Models/CardInstanceInfo.cs` | P1 [MVP] |
| `Scripts/Models/PowerInfo.cs` | P1 [MVP] |
| `Scripts/Models/CombatContextInfo.cs` | P1 [MVP] |
| `Scripts/Models/DerivedCombatAnalysis.cs` | P1 [MVP] |
| `Scripts/AI/CombatAnalyzer.cs` | P1 [MVP] |
| `Scripts/Debug/CombatSnapshotSerializer.cs` | P1 [MVP] |
| `Scripts/Debug/SnapshotMigrator.cs` | P1 [MVP] |
| `Scripts/Debug/AITTKLogger.cs` | P1 [MVP] |
| `Scripts/Compatibility/ApiCompatibilityChecker.cs` | P1 [MVP] |
| `Scripts/AI/IPlayRecommender.cs` | P2 [MVP] |
| `Scripts/AI/PlayRecommendation.cs` | P2 [MVP] |
| `Scripts/AI/RecommendationSnapshot.cs` | P2 [MVP] |
| `Scripts/AI/Generation/CandidateSequenceGenerator.cs` | P2 [MVP] |
| `Scripts/AI/Generation/TargetEquivalenceComparer.cs` | P2 [MVP] |
| `Scripts/AI/Evaluation/ActionSequenceEvaluator.cs` | P2 [MVP] |
| `Scripts/AI/Evaluation/EvaluationScratchpad.cs` | P2 [MVP] |
| `Scripts/AI/Evaluation/ValueFunction.cs` | P2 [MVP] |
| `Scripts/AI/Evaluation/FastHeuristic.cs` | P2 [MVP] |
| `Scripts/AI/Recommendation/RuleBasedRecommender.cs` | P2 [MVP] |
| `Scripts/AI/Recommendation/RecommendationManager.cs` | P2 [MVP] |
| `Scripts/UI/OverlayManager.cs` | P3 [MVP] |
| `Scripts/UI/OverlayFonts.cs` | P3 [MVP] |
| `Scripts/UI/CombatOverlay.cs` | P3 [MVP] |
| `Scripts/Config/AITTKConfig.cs` | P3 [MVP] |
| `Scripts/AI/Review/LLMReviewClient.cs` | P4 |
| `Scripts/AI/Review/LLMPromptBuilder.cs` | P4 |
| `Scripts/AI/Review/LLMResponseSchema.cs` | P4 |
| `Scripts/AI/Review/LLMResponseParser.cs` | P4 |
| `Scripts/AI/Review/ContextSerializer.cs` | P4 |
| `Scripts/AI/Review/LLMRequestCache.cs` | P4 |
| `Scripts/AI/Review/ILLMDomainAdapter.cs` | P4 |
| `Scripts/AI/Review/LLMDomainAdapters.cs` | P4 |
| `Scripts/AI/Review/TacticalReviewService.cs` | P4 |
| `Scripts/AI/Review/LLMDomainAdvisor.cs` | P4 |
| `Scripts/Models/TurnPlayedSequence.cs` | P4 |
| `Scripts/Collectors/PlayedCardTracker.cs` | P4 |
| `Scripts/Models/RunContext.cs` | P5 |
| `Scripts/Models/DeckComposition.cs` | P5 |
| `Scripts/Models/FunctionalProfile.cs` | P5 |
| `Scripts/Models/SurvivalGapAnalysis.cs` | P5 |
| `Scripts/Models/ThreatWindow.cs` | P5 |
| `Scripts/Collectors/RunContextCollector.cs` | P5 |
| `Scripts/AI/CardReward/DeckFunctionalAnalyzer.cs` | P5 |
| `Scripts/AI/CardReward/ActThreatProfile.cs` | P5 |
| `Scripts/AI/CardReward/ThreatWindowAnalyzer.cs` | P5 |
| `Scripts/Collectors/RouteCollector.cs` | P5 |
| `Scripts/Models/RouteSnapshot.cs` | P5 |
| `Scripts/Models/RouteRecommendation.cs` | P5 |
| `Scripts/AI/Route/IRouteRecommender.cs` | P5 |
| `Scripts/AI/Route/RouteRecommender.cs` | P5 |
| `Scripts/UI/RouteOverlay.cs` | P5 |
| `Scripts/Collectors/CardRewardCollector.cs` | P6 |
| `Scripts/Models/CardRewardSnapshot.cs` | P6 |
| `Scripts/AI/CardReward/CardRewardRecommender.cs` | P6 |
| `Scripts/UI/CardRewardOverlay.cs` | P6 |
| `Scripts/Collectors/EventCollector.cs` | P6 |
| `Scripts/Models/EventSnapshot.cs` | P6 |
| `Scripts/AI/Event/EventRecommender.cs` | P6 |
| `Scripts/AI/Event/EventEffectRegistry.cs` | P6 |
| `Scripts/AI/Event/EventOptionEvaluator.cs` | P6 |
| `Scripts/Data/EventEffects.json` | P6 |
| `Scripts/UI/EventOverlay.cs` | P6 |
| `Scripts/Collectors/PotionCollector.cs` | P6 |
| `Scripts/Models/PotionSnapshot.cs` | P6 |
| `Scripts/AI/Potion/PotionRecommender.cs` | P6 |
| `Scripts/AI/Potion/IPotionInventoryEvaluator.cs` | P6 |
| `Scripts/AI/Potion/IPotionTacticalUsageEvaluator.cs` | P6 |
| `Scripts/AI/Potion/InventoryPotionEvaluator.cs` | P6 |
| `Scripts/AI/Potion/TacticalPotionUsageEvaluator.cs` | P6 |
| `Scripts/AI/Potion/PotionHeuristics.cs` | P6 |
| `Scripts/UI/PotionOverlay.cs` | P6 |
| `Scripts/Collectors/RelicCollector.cs` | P6 |
| `Scripts/Models/RelicSnapshot.cs` | P6 |
| `Scripts/AI/Relic/RelicRecommender.cs` | P6 |
| `Scripts/AI/Relic/RelicTagRegistry.cs` | P6 |
| `Scripts/AI/Relic/RelicValueEvaluator.cs` | P6 |
| `Scripts/Data/RelicTags.json` | P6 |
| `Scripts/UI/RelicOverlay.cs` | P6 |
| `Scripts/AI/Calibration/OutcomeTracker.cs` | 扩展一期 |
| `Scripts/Entry.cs` | P1-P6 |
| `Scripts/AI/Event/EventEffectLog.cs` | P6 |

> §7.8 升级方向中的 TacticalWindow / KillLine 分析合并入 `CombatAnalyzer.cs`；ComboDetector 改为 Tag bitmask 内联粗排，无独立文件。


---

## 16. 风险与应对

| # | 风险 | 应对策略 |
|---|---|---|
| 1 | 评估器膨胀 | <=4 核心乘区；准入标准 |
| 2 | 搜索失控 | 非确定性截断 |
| 3 | GC 尖刺 | 先正确再优化；profiler 确认后再替换 |
| 4 | 跨线程 UI 崩溃 | 主线程轮询 + 不可变 + 引用捕获 |
| 5 | 置信度误导 | top1/top2 分差；不确定性降级 |
| 6 | LLM 拖累 | 战斗不参与；非战斗异步+超时 |
| 7 | API 不兼容 | 反射��测；按域降级 |
| 8 | Schema 变更 | SnapshotMigrator |
| 9 | 分支爆炸 | 等价剪枝 + 节点预算 500 |
| 10 | Token 轮询开销 | 批次检查 32 节点 |
| 11 | 性能超标 | 三层预算 + 自适应退化 |
| 12 | 知识库维护 | JSON 仅存事实/标签；C# 策略类；LLM 兜底 |
| 13 | 读档断层 | Hydration + 一致性校验 |
| 14 | UI 叠加冲突 | 栈式状态机 + 单一真相源 |
| 15 | 功能分析误判 | 保守阈值；威胁驱动优先 |
| 16 | 流派陷阱 | 协同上限 20%；威胁解决为首要维度 |
| 17 | 数据腐化 | 数据与逻辑分离；标签可增量补充 |
| 18 | Overlay 冲突 | 栈管理；Z-Index；深度上限 |
| 19 | 首期 scope creep | MVP/扩展一期分级；MVP 是唯一硬性目标 |
| 20 | 药水上下文污染 | 拆分 Inventory/Tactical evaluators，战斗中禁止比较保留价值 |
| 21 | 药水与出牌域抢活 | 仅消费 post-line threat metadata，最优出牌线已解威胁时不提示 |
| 22 | 药水替换抖动 | 满槽拾取使用 max-delta + threshold，拒绝微小净增值替换 |
| 23 | Power 折现过度膨胀 | `estimatedRemainingTurns` clamp [1,8]；折现因子 0.85；MustDefend 窗口权重压制 |
| 24 | 全量前向模拟 scope creep | ForwardState 推迟至 v7.3；首期保持 EvaluationScratchpad <=4 乘区不变 |
| 25 | 动态权重过拟合 | TacticalWindow 仅 5 档查表；不做连续参数调节；新窗口类型需评审 |
| 26 | 校准消费链路缺失 | OutcomeTracker 推迟至扩展一期，与 P4 LLM 复盘同期设计消费方式后再落地 |
| 23 | Hook API 变更 | 每个 Hook 独立 try-catch 订阅；失败则该域退化为全量更新 |
| 24 | 增量更新中间状态 | CombatWon 后全量 Hydrate；其他 Hook 单项重算 |

---

## 17. 建议执行顺序

```
=== MVP 首期 ===

P1  : Snapshot + Analysis + 日志 + API 检查
         |
P2  : 出牌推荐 (正确版本优先, 后续优化)
         |
P2.5: 截断 + 乘区修正 + profiling (发现瓶颈后再做零分配优化)
         |  (并行)
P2.6: replay / Golden Cases
         |
P3  : 栈式 UI + CombatOverlay
         |
      >>> MVP 交付 <<<

=== 扩展一期 ===

P4  : LLM 复盘 + LLMDomainAdvisor 框架
         |
P5  : RunContext (Hydration) + Functional/Threat 分析 + 路线推荐
         |
P6  : 选卡(威胁驱动) / 事件(事实+策略) / 药水 / 遗物(标签+策略)
         |
P7  : 全域 LLM 联调
```

---

## 18. 最终定义

> 一个面向《杀戮尖塔2》的全域 AI 辅助决策插件，覆盖出牌、路线、选卡、事件、药水、遗物六大决策域；
> 开发分为 MVP 首期（出牌推荐核心闭环）和扩展一期（全域推荐），MVP 首期是唯一硬性交付目标；
> 以标准化快照和 RunContext（含 Hydration 状态重建）为数据基础，各域遵循统一的 Collector - Snapshot - Recommender - Overlay 四层架构，成熟度可分层，域间通过 RunContext 间接通信；
> 战斗内出牌推荐采用规则引擎实时计算，搜索空间仅含手牌出牌与目标选择；
> 选卡/遗物评估采用威胁驱动体系，以生存缺口为首要考量；
> 知识库采用事实数据与策略类分离架构，未知项有明确退化策略；
> UI 采用栈式状态机管理多层 Overlay，由 OverlayManager 作为单一真相源；
> 遵循先正确再优化原则，性能优化在 profiler 确认瓶颈后进行；
> 所有数据仅在本地处理，不上传云端。
