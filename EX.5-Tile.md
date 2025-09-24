# `Tile` 类 / `Tile` Class

麻将牌（Tile）是游戏的核心元素，每一张牌都带有花色、序号、牌体、颜色、状态以及变换信息。
Tiles are the fundamental unit in Mahjong. Each tile carries information such as category, order, material, font, mask, and applied transformations.

---

## 构造函数 / Constructors

```csharp
Tile(Category category, int order)
Tile(Category category, int order, TileProperties properties)
Tile(Tile tile)               // Copy constructor
Tile(string representation)   // e.g. "1m", "9s", "5z"
```

* `category`：牌的花色，例如万(Wan)、索(Suo)、饼(Bing)。
* `order`：牌的序号，例如 1–9。
* `properties`：牌的属性（牌体、颜色、状态）。
* `representation`：Riichi 格式的简写字符串。

---

## 基础方法 / Core Methods

### `double GetBaseFu()`

返回该牌的基础符数。数字牌基于序号计算，字牌固定为 10。
Returns the base fu value of the tile. Numbered tiles are calculated based on order, honor tiles are fixed at 10.

---

### `Category GetCategory()`

返回该牌的当前花色（可能经过 `TileTransform` 修改）。
Returns the current category of the tile (transforms may override).

### `int GetOrder()`

返回该牌的当前序号（可能经过 `TileTransform` 修改）。
Returns the current order of the tile (transforms may override).

### `int GetBaseOrder()`

返回最初始的序号，不受变换影响。
Returns the original base order (ignores transforms).

### `Category GetBaseCategory()`

返回最初始的花色，不受变换影响。
Returns the original base category (ignores transforms).

---

## 判断方法 / Check Methods

### `bool IsYaoJiu(Player player)`

判断该牌是否为幺九牌。
Checks whether this tile is Non-Simple (terminal/honor).

### `bool IsHonor(Player player)`

判断该牌是否为字牌。
Checks whether this tile is an honor tile.

### `bool IsNumbered()`

判断是否为数牌（万/索/饼）。
Checks whether the tile is a numbered tile (Wan/Suo/Bing).

### `bool CompactWith(Tile other)`

判断与另一张牌是否相同（花色与序号相同）。
Checks if this tile matches another tile (same category and order).

### `bool Succ(Tile other)`

判断另一张牌是否是自己的后一位。
Checks if another tile is the successor of this one in a sequence.

---

## 属性修改 / Property Modification

这些方法通常需要传入 `Player` 参数，以便遗物或事件系统拦截。
These methods usually take `Player` as parameter so that artifacts or events can intercept changes.

* `SetMaterial(TileMaterial newMaterial, Player player, bool isCopy = false)`
* `SetFont(TileFont newFont, Player player, bool isCopy = false)`
* `SetMask(TileMask newMask, Player player, bool isCopy = false)`
* `AddMask(TileMask newMask, Player player, bool isCopy = false)`
* `SetProperties(TileProperties newProperties, Player player, bool isCopy = false)`
* `ModifyOrder(int v, Player player)`
* `ModifyCategory(Category category, Player player)`
* `ModifyCarvedDesign(Tile tile, Player player)`

---

## 颜色相关 / Color Checks

* `bool ContainsRed(Player player)`
* `bool ContainsGreen(Player player)`
* `bool ContainsBlue(Player player)`
* `bool ContainsNoColor(Player player)`
* `bool FulfillAllGreen(Player player)`

这些方法用于判断牌是否包含特殊颜色（赤、绿、蓝等），与字体和遗物有关。
These methods determine if the tile contains special colors (red, green, blue), affected by font and artifacts.

---

## 变换 / Transforms

* `AddTransform(TileTransform transform, Player player)`
* `ClearTransform(Player player)`
* `GetLastTransform()`
* `GetTransforms()`

通过 `TileTransform`，可以在运行时动态改变牌的显示和判定，一般为小道具所使用。
`TileTransform` allows dynamic runtime modification of tile appearance and behavior, usually applied by gadgets.

---

## 显示 / Display

* `string GetLocalizedName(Func<string, string> loc)`
  返回本地化后的牌名。
  Returns localized name of the tile.

* `string GetSpriteString()`
  返回用于 TMP 富文本 `<sprite>` 标签的字符串。
  Returns TMP sprite tag string for rendering tile icon in text.

* `Pair<Category, int> GetLastVisibleDisplay()`
  返回最后可见的显示花色与序号。
  Returns the last visible display (category, order).

---

## 枚举 / Enums

### `Tile.Category`

* `Wan` (万 Characters)
* `Suo` (索 Bamboos)
* `Bing` (饼 Dots)
* `Feng` (风牌 Winds)
* `Jian` (箭牌 Dragons)
* `SiJi` (四季 Seasons)
* `JunZi` (君子 Flowers)
* `SiYi` (四艺 Arts)
* `SiYe` (四业 Jobs)

辅助函数 / Static Methods：

* `CategoryIsNumbered(Category cat)` → 是否为数牌
* `CategoryToInteger(Category cat)` → 转为整数序号
* `CategoryToNameKey(Category cat)` → 转为本地化 Key
* `GetCategoryFromChar(char c, int order)` → 从字符获取花色, (s/m/p/z) => (索/万/饼/字) (s/m/p/z) => (Bamboo/Character/Dot/Honor)
* `GetCharFromCategory(Category cat)` → 花色转字符

---

## 示例 / Example

### Lua: 获取牌的基础符 / Getting Base Fu

```lua
local tile = CS.Aotenjo.Tile(CS.Aotenjo.Tile.Category.Wan, 1)
print(tile:GetBaseFu())  -- 输出符底 / Output Base Fu
```

### Lua: 修改牌体 / Change Tile Material

```lua
tile:SetMaterial(CS.Aotenjo.TileMaterial.Jade(), player, false)
```

### Lua: 判断是否幺九牌 / Determine whether the tile is Non-Simple

```lua
if tile:IsYaoJiu(player) then
    print("This is a terminal/honor tile")
end
```