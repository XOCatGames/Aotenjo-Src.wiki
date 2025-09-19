## 构造与生命周期

| 方法                                                                                                          | 参数                                                                                                        | 返回     | 说明                           |
| ----------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | ------ | ---------------------------- |
| `Player(List<Tile> tilePool, string randomSeed, MahjongDeck deck, MaterialSet set, int ascensionLevel = 0)` | `tilePool:List<Tile>`, `randomSeed:string`, `deck:MahjongDeck`, `set:MaterialSet`, `ascensionLevel:int=0` | —      | 构造玩家实例并完成初始资源、RNG、关卡与牌库等初始化。 |
| `OnEnterGame()`                                                                                             | —                                                                                                         | `void` | 进入游戏回调；清理缓存的组合，重新绑定技能集玩家引用。  |

---

## 基础配置 / 状态设置

| 方法                                             | 参数                     | 返回     | 说明                        |
| ---------------------------------------------- | ---------------------- | ------ | ------------------------- |
| `SetArtifactLimit(int n)`                      | `n:int`                | `void` | 设置遗物栏位上限。                 |
| `SetHandLimit(int n)`                          | `n:int`                | `void` | 设置手牌上限。                   |
| `SetCurrentAccumulatedBlock(Permutation perm)` | `perm:Permutation`     | `void` | 设置当前已成型的组合。               |
| `IncreaseTargetMultiplier(double v)`           | `v:double`             | `void` | 关卡目标倍率累加。                 |
| `ResetScore()`                                 | —                      | `void` | 重置本轮累计分数（番/符封装的 `Score`）。 |
| `SetLevel(int level)`                          | `level:int`            | `void` | 直接设置当前关卡（>0）。             |
| `SetAscensionLevel(int level)`                 | `level:int(0..15)`     | `void` | 直接设置难度层级。                 |
| `SetArtifactOrder(Artifact[] array)`           | `array:Artifact[]`     | `void` | 变更遗物顺序并触发重绑定。             |
| `SetGadgets(List<Gadget> gadgets)`             | `gadgets:List<Gadget>` | `void` | 直接替换持有道具列表。               |
| `SetGadgetLimit(int v)`                        | `v:int`                | `void` | 设置道具栏位上限。                 |

---

## 读取（Getter）

| 方法                                                                | 参数                                             | 返回                         | 说明                                   |
| ----------------------------------------------------------------- | ---------------------------------------------- | -------------------------- | ------------------------------------ |
| `GetAccumulatedPermutation()`                                     | —                                              | `Permutation`              | 当前已成型组合，可能为 `null`。                  |
| `GetArtifacts()`                                                  | —                                              | `List<Artifact>`           | 当前持有的遗物实例列表（兼容新老存档）。                 |
| `GetTilePool()`                                                   | —                                              | `List<Tile>`               | 牌库副本。                                |
| `GetArtifactText()`                                               | —                                              | `string`                   | 将遗物清单序列化为可读字符串。                      |
| `GetSkillSet()`                                                   | —                                              | `SkillSet`                 | 技能/番种等级集合。                           |
| `GetYakus()`                                                      | —                                              | `YakuType[]`               | 所有可用番种（含原生）。                         |
| `GetNonNativeYaku()`                                              | —                                              | `YakuType[]`               | 非原生番种（已学习且等级>0）。                     |
| `GetHandLimit()`                                                  | —                                              | `int`                      | 手牌上限。                                |
| `GetDiscardLimit()`                                               | —                                              | `int`                      | 弃牌上限。                                |
| `GetArtifactLimit()`                                              | —                                              | `int`                      | 遗物上限。                                |
| `GetHandDeckCopy()`                                               | —                                              | `List<Tile>`               | 手牌副本。                                |
| `GetSelectedTilesCopy()`                                          | —                                              | `List<Tile>`               | 当前选中手牌副本。                            |
| `GetUnusedTilesInHand()`                                          | —                                              | `List<Tile>`               | 未被选择的手牌。                             |
| `GetLevelTarget()`                                                | —                                              | `double`                   | 当前关卡目标分。                             |
| `GetBasicLevelTarget()`                                           | —                                              | `double`                   | 基础目标分（按当前关卡）。                        |
| `GetBasicLevelTarget(int projectedLevel)`                         | `projectedLevel:int`                           | `double`                   | 指定关卡的基础目标分。                          |
| `GetRoundEndTotalMoney()`                                         | —                                              | `int`                      | 结算基础金钱（利息、回合奖励等）。                    |
| `GetGoldenOrizuruBonusMoney()`                                    | —                                              | `int`                      | **已弃用**，固定返回 `0`。                    |
| `GetMoney()`                                                      | —                                              | `int`                      | 当前金钱。                                |
| `GetCurrentSelectedPerm()`                                        | —                                              | `Permutation`              | 以当前选择推导的组合，可能 `null`。                |
| `GetCurrentSelectedBlocks()`                                      | —                                              | `List<Block>`              | 被选择手牌覆盖到的成型块集合。                      |
| `GetCombinator()`                                                 | —                                              | `BlockCombinator`          | 返回组合器，默认 `BlockCombinator.Default`。  |
| `GetPlayerWind()`                                                 | —                                              | `int`                      | 玩家风位（由 `RoundStatus` 推导）。            |
| `GetPrevalentWind()`                                              | —                                              | `int`                      | 场风（由 `RoundStatus` 推导）。              |
| `GetAvailablePermTypes()`                                         | —                                              | `PermutationType[]`        | 当前可用的牌型类型（由技能开启）。                    |
| `GetAscensionLevel()`                                             | —                                              | `int`                      | 难度层级。                                |
| `GetAllTiles()`                                                   | —                                              | `List<Tile>`               | 所有牌（手牌/弃牌/牌库）。                       |
| `GetSelectionCount()`                                             | —                                              | `int`                      | 同步选择数量（受难度影响）。                       |
| `GetCurrentBlockCount()`                                          | —                                              | `int`                      | 当前组合块数量（优先选中组合）。                     |
| `GetGadgetLimit()`                                                | —                                              | `int`                      | 道具栏位上限。                              |
| `GetGadgets()`                                                    | —                                              | `List<Gadget>`             | 当前持有道具。                              |
| `GetLevelBaseBonusMoney()`                                        | —                                              | `int`                      | 回合基础奖励金（按关卡）。                        |
| `GetAotenjoBonusMoney()`                                          | —                                              | `int`                      | 额外奖励金（目标倍数奖励）。                       |
| `GetDiscardBonusMoney()`                                          | —                                              | `int`                      | 弃牌剩余奖励金。                             |
| `GetInterestBonusMoney()`                                         | —                                              | `int`                      | 利息奖励金。                               |
| `GetSettledTiles()`                                               | —                                              | `List<Tile>`               | 已落定的牌（相对当前选中）。                       |
| `GetExtraLevel(Yaku yaku)`                                        | `yaku:Yaku`                                    | `int`                      | 额外等级（由技能计算）。                         |
| `GetExtraInformationFromTile(Tile tile, Func<string,string> loc)` | `tile:Tile`, `loc:Func<string,string>`         | `string`                   | 展示用扩展信息（默认空字符串）。                     |
| `GetStarterBoosts()`                                              | —                                              | `List<StarterBoostEffect>` | 随机生成的开局增益候选。                         |
| `GetNextBoss()`                                                   | —                                              | `Boss`                     | 下一位 Boss（按计划池推导）。                    |
| `GetBossAtRound(int prevalentWind)`                               | `prevalentWind:int`                            | `Boss`                     | 指定场风下的 Boss。                         |
| `GetInitialWall()`                                                | —                                              | `List<Tile>`               | 初始牌墙（默认完整牌组）。                        |
| `GetUniqueFullDeck()`                                             | —                                              | `List<Tile>`               | 唯一去重牌组（默认 `Hand.PlainUniqueHand()`）。 |
| `GetFullDeck()`                                                   | —                                              | `List<Tile>`               | 完整全牌（默认 `Hand.PlainFullHand()`）。     |
| `GetBaseFuOfTile(Tile tile)`                                      | `tile:Tile`                                    | `double`                   | 基础符（可被事件总线拦截并叠加）。                    |
| `GetBaseEffectFromTile(Tile tile)`                                | `tile:Tile`                                    | `List<IAnimationEffect>`   | 基础计分效果（按基础符转为效果）。                    |
| `GetEffectiveJadeStack(IJade jade)`                               | `jade:IJade`                                   | `int`                      | 玉类道具的生效层数（可被事件修改）。                   |
| `GetYakuPackResultCount()`                                        | —                                              | `int`                      | 抽包数量（受遗物影响）。                         |
| `GetYakuPackPrice(IBook yakuPack)`                                | `yakuPack:IBook`                               | `int`                      | 抽包价格（受遗物影响）。                         |
| `GetFanForYaku(YakuType yakuType, Permutation permutation)`       | `yakuType:YakuType`, `permutation:Permutation` | `double`                   | 番种最终番数（基础×倍率）。                       |
| `GetYakuMultiplier(YakuType yakuType)`                            | `yakuType:YakuType`                            | `double`                   | 番种倍率（事件可改写）。                         |
| `GetLevelTitle(Func<string,string> loc, int Level)` *(static)*    | `loc:Func<string,string>`, `Level:int`         | `string`                   | 关卡标题本地化字符串。                          |

---

## 出牌流程与牌操作

| 方法                                                                               | 参数                                                            | 返回           | 说明                         |
| -------------------------------------------------------------------------------- | ------------------------------------------------------------- | ------------ | -------------------------- |
| `Play(Hand hand)`                                                                | `hand:Hand`                                                   | `List<Tile>` | 结算一次出牌（扣手、摸牌、杠处理、计分堆栈等）。   |
| `SkipSettle()`                                                                   | —                                                             | `void`       | 跳过结算（加弃牌次数、阶段推进等）。         |
| `OnRoundEndButtonPressed()`                                                      | —                                                             | `bool`       | 结算前置确认（可被事件取消）。            |
| `OnRoundEnd()`                                                                   | —                                                             | `bool`       | 关卡结算（过关/失败分支、Boss安排、复位）。   |
| `ResetTilePool()`                                                                | —                                                             | `void`       | 将手牌与弃牌回收至牌库、清除变换。          |
| `KongTile(Tile tile, Block block, Permutation perm)`                             | `tile:Tile`, `block:Block`, `perm:Permutation`                | `int`        | 加杠：事件校验→刻子加杠→弃置→摸牌。返回摸牌位置。 |
| `OnKong(Block block, Permutation perm)`                                          | `block:Block`, `perm:Permutation`                             | `void`       | 虚方法，杠后回调（供派生类覆盖）。          |
| `DetermineForceDiscard(Tile tile)`                                               | `tile:Tile`                                                   | `bool`       | 是否强制弃置（可被事件修改）。            |
| `CanDiscardTile(Tile tile, bool forceDiscard, bool consumeDiscardChance)`        | `tile:Tile`, `forceDiscard:bool`, `consumeDiscardChance:bool` | `bool`       | 是否允许弃置（含次数与事件判定）。          |
| `PreDiscardTile(Tile tile, bool forced)`                                         | `tile:Tile`, `forced:bool`                                    | `bool`       | 弃置前事件（可取消）。                |
| `DiscardTile(Tile tile, bool forced)`                                            | `tile:Tile`, `forced:bool`                                    | `int`        | 执行弃置，返回弃置位置；失败返回 `-1/-2`。  |
| `ReplaceTileAndKeepPosition(Tile tile)`                                          | `tile:Tile`                                                   | `int`        | 不重排手牌的替换弃置/摸牌。             |
| `SortDeck()`                                                                     | —                                                             | `void`       | 手牌排序。                      |
| `RemoveTileFromDiscarded(Tile toRemove, string message = "")`                    | `toRemove:Tile`, `message:string=""`                          | `bool`       | 从弃牌堆移除（事件可取消）。             |
| `RemoveTileFromPool(Tile toRemove)`                                              | `toRemove:Tile`                                               | `bool`       | 从牌库永久移除（事件可取消）。            |
| `RemoveTileFromHand(Tile toRemove, bool forced = false, bool destroyed = false)` | `toRemove:Tile`, `forced:bool=false`, `destroyed:bool=false`  | `bool`       | 从手牌移除（可强制/销毁）。             |
| `AddTileToPool(Tile toAdd)`                                                      | `toAdd:Tile`                                                  | `void`       | 加入牌库并订阅事件。                 |
| `AddNewTileToPool(Tile toAdd)`                                                   | `toAdd:Tile`                                                  | `bool`       | 新牌加入牌库（前/后事件，可取消）。         |
| `AddTileToDiscarded(Tile newTile)`                                               | `newTile:Tile`                                                | `void`       | 加入弃牌堆并订阅。                  |
| `AddTileToHand(Tile toAdd)`                                                      | `toAdd:Tile`                                                  | `void`       | 手牌加入并订阅。                   |
| `InitHandDeck()`                                                                 | —                                                             | `void`       | 抽至手牌上限（并检查重复）。             |
| `DrawTilesFromPool(int n)`                                                       | `n:int`                                                       | `List<Tile>` | 从牌库临时抽取 n 张（非入手）。          |
| `DrawTilesFromPool(int n, Predicate<Tile> pred)`                                 | `n:int`, `pred:Predicate<Tile>`                               | `List<Tile>` | 过滤抽取。                      |
| `DrawTileToHandDeck(bool sortDeck = true)`                                       | `sortDeck:bool=true`                                          | `int`        | 从牌库摸一张至手，返回索引，失败 `-1`。     |
| `MoveFromHandToDiscard(Tile tile)`                                               | `tile:Tile`                                                   | `int`        | 从手移至弃，返回原位置。               |
| `MoveFromDiscardToPool(Tile tile)`                                               | `tile:Tile`                                                   | `int`        | 从弃移至库，返回原弃置位置。             |
| `MoveFromHandToPool(Tile tile)`                                                  | `tile:Tile`                                                   | `int`        | 从手移至库，返回原手牌位置。             |
| `AddPrioritizedDrawingTile(Tile tile)`                                           | `tile:Tile`                                                   | `void`       | 将指定牌加入优先摸牌队列。              |
| `TrySetPair(Tile t1, Tile t2)`                                                   | `t1:Tile`, `t2:Tile`                                          | `bool`       | 尝试将雀头固定为（t1,t2）。           |
| `ClearCachedSelectedPerm()`                                                      | —                                                             | `void`       | 清理缓存的选中组合。                 |
| `RedrawHandTiles(List<Tile> hand)`                                               | `hand:List<Tile>`                                             | `void`       | 重抽手牌（将原手归库并替换为给定集合）。       |
| `TileSettlingOrder(Tile t1, Permutation perm)`                                   | `t1:Tile`, `perm:Permutation`                                 | `int`        | UI 排列优先级（选中/雀头优先）。         |
| `SyncSelectingTiles(List<Tile> tiles)`                                           | `tiles:List<Tile>`                                            | `void`       | 同步当前选中手牌（通常由前端交互驱动）。       |
| `EraseBlock(Block block)`                                                        | `block:Block`                                                 | `void`       | 从当前组合移除某块并回退阶段。            |

---

## 遗物（Artifacts）

| 方法                                                                                          | 参数                                                                            | 返回               | 说明                               |
| ------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ---------------- | -------------------------------- |
| `TryDrawRandomArtifact(int n)`                                                              | `n:int`                                                                       | `List<Artifact>` | 抽取 n 个遗物候选（按权重与可用性）。             |
| `BuyArtifact(Artifact artifact, bool reduced, int price)`                                   | `artifact:Artifact`, `reduced:bool`, `price:int`                              | `int`            | 购买遗物：`0` 成功；`-1` 金额不足；`-2` 条件不符。 |
| `ObtainArtifact(Artifact artifact, bool forced = false)`                                    | `artifact:Artifact`, `forced:bool=false`                                      | `bool`           | 获得遗物（可强制忽略槽位限制）。                 |
| `SellArtifact(Artifact artifact)`                                                           | `artifact:Artifact`                                                           | `bool`           | 售出遗物并获得售价。                       |
| `RemoveArtifact(Artifact artifact, bool resetArtifactState, bool reshuffleIntoPool = true)` | `artifact:Artifact`, `resetArtifactState:bool`, `reshuffleIntoPool:bool=true` | `bool`           | 从持有列表移除（可重置状态并返还到抽池）。            |
| `OnArtifactOrderChanged()`                                                                  | —                                                                             | `void`           | 遗物顺序变更后：合成表判定与事件重绑。              |
| `ListAvailableArtifacts(int count)`                                                         | `count:int`                                                                   | `void`           | 调试：输出前 `count` 个可用遗物。            |
| `IsArtifactDebuffed(Artifact artifact)`                                                     | `artifact:Artifact`                                                           | `bool`           | 遗物是否被减益（受特定遗物与位置影响）。             |
| `DetermineNeighborArtifacts(Artifact left, Artifact right)`                                 | `left:Artifact`, `right:Artifact`                                             | `bool`           | 两遗物是否相邻。                         |

---

## 小道具（Gadgets）

| 方法                                                                                                             | 参数                                                                                              | 返回             | 说明                    |
| -------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | -------------- | --------------------- |
| `AddGadget(Gadget gadget, bool allowPartial = false)`                                                          | `gadget:Gadget`, `allowPartial:bool=false`                                                      | `bool`         | 追加道具（支持同名可叠加与部分转移）。   |
| `RemoveGadget(Gadget gadget)`                                                                                  | `gadget:Gadget`                                                                                 | `void`         | 移除道具。                 |
| `GenerateFreeGadgets()`                                                                                        | —                                                                                               | `List<Gadget>` | 生成免费的道具候选（可能减免一次性数量）。 |
| `GenerateGadgets(int n, bool inShop = true, int commonWeight = 10, int rareWeight = 2)`                        | `n:int`, `inShop:bool=true`, `commonWeight:int=10`, `rareWeight:int=2`                          | `List<Gadget>` | 生成道具候选（通用）。           |
| `GenerateGadgets(int n, Predicate<Gadget> pred, bool inShop = true, int commonWeight = 9, int rareWeight = 2)` | `n:int`, `pred:Predicate<Gadget>`, `inShop:bool=true`, `commonWeight:int=9`, `rareWeight:int=2` | `List<Gadget>` | 生成道具候选（带过滤）。          |
| `PostUsedGadget(Gadget gadget)`                                                                                | `gadget:Gadget`                                                                                 | `void`         | 使用后扣次数与清理（可触发事件）。     |
| `CanInsertGadgets(List<Gadget> gadgetsToInsert)`                                                               | `gadgetsToInsert:List<Gadget>`                                                                  | `bool`         | 检测背包是否能放入这些道具（考虑叠加）。  |

---

## 金钱系统

| 方法                     | 参数          | 返回     | 说明                       |
| ---------------------- | ----------- | ------ | ------------------------ |
| `EarnMoney(int money)` | `money:int` | `void` | 获得金钱（负数等价于支出）。可被事件修改/取消。 |
| `SpendMoney(int v)`    | `v:int`     | `void` | 支出金钱并记录统计。               |
| `SettleMoney()`        | —           | `void` | 依据各项奖励计算并发放金钱。           |

---

## Boss / 关卡

| 方法                              | 参数           | 返回     | 说明                  |
| ------------------------------- | ------------ | ------ | ------------------- |
| `EncounterNextBoss(Boss nextB)` | `nextB:Boss` | `void` | 记录下一位 Boss。         |
| `SetCurrentBoss(Boss boss)`     | `boss:Boss`  | `void` | 切换当前 Boss（解绑旧、订阅新）。 |
| `GenerateNewUpcomingBosses()`   | —            | `void` | 生成未来 Boss 队列。       |
| `HarderBossesEnabled()`         | —            | `bool` | 是否启用高难 Boss（受难度影响）。 |

---

## 番种 / 技能

| 方法                                                   | 参数                                    | 返回                        | 说明                       |
| ---------------------------------------------------- | ------------------------------------- | ------------------------- | ------------------------ |
| `ConsumeYakuPack(YakuPack pack)`                     | `pack:YakuPack`                       | `YakuPackConsumeResult`   | 消耗番种包并返回抽取结果。            |
| `BuyAndConsumeYakuPack(YakuPack pack, int price)`    | `pack:YakuPack`, `price:int`          | `YakuPackConsumeResult`   | 购买并消耗番种包（余额不足返回 `null`）。 |
| `UpgradeYaku(YakuType yaku, int level)`              | `yaku:YakuType`, `level:int(>0)`      | `void`                    | 提升番种等级。                  |
| `DestoryYaku(YakuType yakuTypeID)`                   | `yakuTypeID:YakuType`                 | `void`                    | 清空番种等级（触发删除事件）。          |
| `OnPreUpgradeYaku(YakuType yaku, int level)`         | `yaku:YakuType`, `level:int`          | `PlayerYakuEvent.Upgrade` | 升级前事件（可用于修正）。            |
| `UpgradeYakuFromYakuPack(YakuPackConsumeResult res)` | `res:YakuPackConsumeResult`           | `void`                    | 将抽包结果转为实际等级提升。           |
| `PostReadIBook(IBook book, List<Yaku> drawnYakus)`   | `book:IBook`, `drawnYakus:List<Yaku>` | `void`                    | 抽包结果通知（用于展示/统计）。         |
| `FindRelevantYakus(Skill.SkillType skill)`           | `skill:Skill.SkillType`               | `List<Yaku>`              | 与某技能相关的番种集合。             |
| `UpgradeSkill(Skill.SkillType skill)`                | `skill:Skill.SkillType`               | `void`                    | 提升技能并广播番种变化。             |

---

## 随机 & 生成

| 方法                                                                                                                                                                        | 参数                                        | 返回                     | 说明                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------- | ---------------------- | ----------------------- |
| `GenerateRandomInt(int v, string category)`                                                                                                                               | `v:int`, `category:string`                | `int`                  | 按类别使用独立 RNG 生成 `[0,v)`。 |
| `GenerateRandomInt(int v)`                                                                                                                                                | `v:int`                                   | `int`                  | 默认类别 RNG。               |
| `GenerateRandomTileWithEffects(int v, bool normal = false)`                                                                                                               | `v:int`, `normal:bool=false`              | `List<Tile>`           | 生成带随机属性的单牌。             |
| `GenerateRandomTileGroupWithEffects(int n, int normalWeight = 80, int commonWeight = 19, int epicWeight = 1, int fontedPercentage = 25, bool canGenerateHonorSeq = true)` | 多参数                                       | `List<Tile>`           | 生成一组带属性的同类/顺子候选。        |
| `GeneratePropertyPacks(int commonWeight = 98, int rareWeight = 2)`                                                                                                        | `commonWeight:int=98`, `rareWeight:int=2` | `List<PropertiesPack>` | 随机生成属性包（带稀有概率）。         |
| `GenerateRandomTileProperties(int plainWeight, int commonWeight, int rareWeight, int fontedPercentage)`                                                                   | 多参数                                       | `TileProperties`       | 随机材质/字体/遮罩。             |
| `GenerateRandomBlock()`                                                                                                                                                   | —                                         | `Block`                | 随机刻/顺子块候选。              |
| `GenerateDestinations()`                                                                                                                                                  | —                                         | `List<Destination>`    | 生成下一屏路径节点（含打折/红事件替换逻辑）。 |
| `GenerateRandomDeterminationResult(int v)`                                                                                                                                | `v:int`                                   | `bool`                 | 概率判定（`1/v` 概率为真）。       |

---

## 规则判定 / 选择

| 方法                                                                           | 参数                                  | 返回     | 说明                   |
| ---------------------------------------------------------------------------- | ----------------------------------- | ------ | -------------------- |
| `Selecting(Tile tile)`                                                       | `tile:Tile`                         | `bool` | 指定牌是否处于选中状态（可被事件修正）。 |
| `DetermineMaterialCompactbility(Tile tile, TileMaterial mat)`                | `tile:Tile`, `mat:TileMaterial`     | `bool` | 材质是否兼容（事件可改写）。       |
| `DetermineFontCompactbility(Tile tile, TileFont font)`                       | `tile:Tile`, `font:TileFont`        | `bool` | 字体是否兼容（事件可改写）。       |
| `DetermineTileCompactbility(Tile tile, int cat, int order)`                  | `tile:Tile`, `cat:int`, `order:int` | `bool` | 雕纹（类别/序）是否兼容（事件可改写）。 |
| `DetermineYaojiu(Tile tile)`                                                 | `tile:Tile`                         | `bool` | 是否幺九（可被事件改变默认逻辑）。    |
| `DetermineHonor(Tile tile)`                                                  | `tile:Tile`                         | `bool` | 是否字牌（风/箭）。           |
| `DetermineShiftedPair(Block b1, Block b2, int step, bool categorySensitive)` | 多参数                                 | `bool` | 是否偏移对子（事件可改写）。       |
| `IsPlayerWind(int v)`                                                        | `v:int`                             | `bool` | 是否为玩家风位（事件可拦截）。      |
| `IsPrevalentWind(int v)`                                                     | `v:int`                             | `bool` | 是否为场风（事件可拦截）。        |
| `CanSelectTile(Tile tile)`                                                   | `tile:Tile`                         | `bool` | 牌是否可被选择（事件可取消）。      |
| `GetMaxPlayingStage()`                                                       | —                                   | `int`  | 单回合最多出牌阶段数。          |
| `HarderBossesEnabled()`                                                      | —                                   | `bool` | 是否启用高难 Boss。         |


## 其它

| 方法                                             | 参数                         | 返回     | 说明             |
| ---------------------------------------------- | -------------------------- | ------ | -------------- |
| `RedrawHandTiles(List<Tile> hand)`             | `hand:List<Tile>`          | `void` | 重设手牌（回退原手至库）。  |
| `RandomlyMergeTwoTile(Tile tile1, Tile tile2)` | `tile1:Tile`, `tile2:Tile` | `Tile` | 随机融合两张牌的雕纹与属性。 |
