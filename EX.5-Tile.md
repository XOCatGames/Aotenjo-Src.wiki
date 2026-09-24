> 本页与[中英双语模组教程](https://github.com/XOCatGames/Aotenjo-Src/blob/main/README.md)同步更新。想了解参考的源码和已经做过的检查，可以查看 [Source](https://github.com/XOCatGames/Aotenjo-Src/blob/main/docs/SOURCE.md) / [Validation](https://github.com/XOCatGames/Aotenjo-Src/blob/main/docs/VALIDATION.md)。
> Mirrored from the current bilingual handbook; source baseline and test scope are linked above.

[中文方法说明与玩法示例](https://github.com/XOCatGames/Aotenjo-Src/blob/main/docs/zh/cookbook.md) · [English object guide and recipes](https://github.com/XOCatGames/Aotenjo-Src/blob/main/docs/en/cookbook.md)

下面整理了 C# 中的公开方法，方便查询参数。部分方法在不同平台上的 Lua/AOT 绑定可能不同，建议先从教程演示过的接口开始。

Public C# declarations do not guarantee Lua/AOT bindings on every platform; start with the demonstrated APIs.

## Tile

Namespace: `Aotenjo` · [源码 / source](https://github.com/XOCatGames/Aotenjo-Src/blob/main/src/HandAndTile/Tile/Tile.cs)

```csharp
public Tile(Tile tile);
public virtual Tile Copy();
public Tile(Category category, int order);
public Tile(Category category, int order, TileProperties properties);
public virtual double GetBaseFu();
public Category GetCategory();
public int GetOrder();
public virtual bool IsYaoJiu(Player player);
public virtual bool IsHonor(Player player);
public Tile SetMaterial(TileMaterial newMaterial, Player player, bool isCopy = false);
public Tile SetFont(TileFont newFont, Player player, bool isCopy = false);
public Tile SetMask(TileMask newMask, Player player, bool isCopy = false);
public Tile AddMask(TileMask newMask, Player player, bool isCopy = false);
public Tile SetProperties(TileProperties toBecome, Player player, bool isCopy = false);
public Tile(String representation);
public virtual void SubscribeToPlayerEvents(Player player);
public virtual void UnsubscribeFromPlayer(Player player);
public override String ToString();
public virtual int CompareTo(Tile o);
public virtual bool CompatWith(Tile cand);
public bool CompatWith(string representation);
public virtual bool IsSameCategory(Tile cand);
public virtual bool CompatWithCategory(Category cat);
public virtual bool IsSameOrder(Tile cand);
public virtual bool Succ(Tile a);
public bool IsNumbered();
public bool IsNumbered(int ord);
public static bool CategoryIsNumbered(Category tileCategory);
public static int CategoryToInteger(Category category);
public static string CategoryToNameKey(Category category);
public static Category GetCategoryFromChar(char c, int ord);
public static char GetCharFromCategory(Category category);
public bool IsRotationalSymmetric();
public virtual Pair<Category, int> GetLastVisibleDisplay();
public bool ContainsBlue(Player player);
public bool ContainsRed(Player player);
public bool ContainsGreen(Player player);
public bool FulfillAllGreen(Player player);
public bool ContainsNoColor(Player player);
public Tile ModifyOrder(int v, Player player);
public Tile SetOrderForced(int v);
public Tile ModifyCategory(Category category, Player player);
public Tile SetCategoryForced(Category category);
public Tile ModifyCarvedDesign(Tile tile, Player player);
public Tile ModifyCarvedDesign(Category newCat, int newOrd, Player player);
public int GetBaseOrder();
public string GetLocalizedName(Func<string, string> loc);
public string GetSpriteString();
public bool IsModified();
public Category GetBaseCategory();
public void AddTransform(TileTransform tileTransform, Player player);
public TileTransform GetLastTransform();
public void Suppress(Player player);
public bool CompatWithMaterial(TileMaterial mat, Player player);
public void AppendToListUnusedEffect(Player player, Permutation perm, List<Effect> effects);
public void AppendToListOnTileUnusedEffect(Player player, Permutation perm, List<Effect> effects, Tile onTile);
public void AddTransformForced(TileTransform transform);
public void ClearTransform(Player player);
public List<TileTransform> GetTransforms();
public virtual void AppendOnRoundEndEffects(Player player, Permutation permutation, List<IAnimationEffect> onRoundEndEffects);
public void AppendDiscardEffects(Player player, Permutation permutation, List<IAnimationEffect> onDiscardTileEffects, bool withForce, Tile tile, bool isClone);
public bool IsPlayerWind(Player player);
public bool IsPrevalentWind(Player player);
```
