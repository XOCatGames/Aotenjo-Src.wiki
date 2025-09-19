## Tile 相关

### `OnTileEffect(Action<Player, Permutation, Tile, List<Effect>, Artifact> f)`

麻将牌计分时触发。

* **参数**

  * `Player player`: 当前玩家
  * `Permutation perm`: 当前组合（面子、雀头等）
  * `Tile tile`: 触发效果的 Tile
  * `List<Effect> effects`: 可向其中添加的计分效果
  * `Artifact artifact`: 当前遗物实例

---

### `OnTilePostEffect(Action<Player, Permutation, Tile, List<Effect>, Artifact> f)`

麻将牌计分后触发。参数与 `OnTileEffect` 相同。

---

### `OnUnusedTileEffect(Action<Player, Permutation, Tile, List<Effect>, Artifact> f)`

一枚麻将牌被此遗物观赏时触发。参数与 `OnTileEffect` 相同。

---

## Block 相关

### `OnBlockEffect(Action<Player, Permutation, Block, List<Effect>, Artifact> f)`

当 Block（面子）触发计分效果时触发。

* **参数**

  * `Player player`: 当前玩家
  * `Permutation perm`: 当前组合
  * `Block block`: 触发的 Block
  * `List<Effect> effects`: 可加入的效果列表
  * `Artifact artifact`: 当前遗物实例

---

### `OnBlockAnimEffect(Action<Player, Permutation, Block, List<IAnimationEffect>, Artifact> f)`

更泛用的OnBlockEffect, 可以穿插非OnBlock的计分效果

* `List<IAnimationEffect>` 用于加入泛计分效果。

---

## 自身与回合

### `OnSelfEffect(Action<Player, Permutation, List<Effect>, Artifact> f)`

触发遗物自身计分效果时调用。

---

### `OnRoundEndEffect(Action<Player, Permutation, List<IAnimationEffect>, Artifact> f)`

每小局结束时调用。

* 可以用来触发结算动画或状态重置。

---

## 生命周期

### `OnObtain(Action<Player, Artifact> f)`

当遗物被玩家获得时触发。

### `OnRemoved(Action<Player, Artifact> f)`

当遗物从玩家移除时触发。

### `PreGameInitialized(Action<Player, Artifact> f)`

在对局初始化前触发。

### `ResetArtifactState(Action<Player, Artifact> f)`

用于重置遗物内部状态。

---

## 订阅

### `OnSubscribeToPlayer(Action<Player, Artifact> f)`

当遗物挂载到玩家时调用，可以在这里订阅玩家事件。

### `OnUnsubscribeToPlayer(Action<Player, Artifact> f)`

当遗物从玩家卸载时调用，用于解除订阅。