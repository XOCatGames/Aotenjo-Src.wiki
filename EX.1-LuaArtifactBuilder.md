> 本页与[中英双语模组教程](https://github.com/XOCatGames/Aotenjo-Src/blob/main/README.md)同步更新。想了解参考的源码和已经做过的检查，可以查看 [Source](https://github.com/XOCatGames/Aotenjo-Src/blob/main/docs/SOURCE.md) / [Validation](https://github.com/XOCatGames/Aotenjo-Src/blob/main/docs/VALIDATION.md)。
> Mirrored from the current bilingual handbook; source baseline and test scope are linked above.

[中文用法与回调说明](https://github.com/XOCatGames/Aotenjo-Src/blob/main/docs/zh/artifacts.md) · [English usage and callbacks](https://github.com/XOCatGames/Aotenjo-Src/blob/main/docs/en/artifacts.md)

## LuaArtifactBuilder

Namespace: `Aotenjo` · [源码 / source](https://github.com/XOCatGames/Aotenjo-Src/blob/main/src/API/Artifact/LuaArtifactBuilder.cs)

```csharp
public static LuaArtifactBuilder Create(string name, Rarity rarity);
public LuaArtifactBuilder WithHighlight(Func<Tile, Player, Artifact, bool> f);
public LuaArtifactBuilder WithAvailability(Func<Player, Artifact, bool> f);
public LuaArtifactBuilder WithDescription(Func<Player, Func<string, string>, Artifact, string> f);
public LuaArtifactBuilder WithInShopDescription(Func<Player, Func<string, string>, Artifact, string> f);
public LuaArtifactBuilder WithAdditionalInfo(Func<Player, Artifact, (string, double)> f);
public LuaArtifactBuilder WithNameWithColor(Func<Player, Artifact, string> f);
public LuaArtifactBuilder WithName(Func<Player, Artifact, string> f);
public LuaArtifactBuilder WithSubHeader(Func<Player, Artifact, string> f);
public LuaArtifactBuilder WithSpriteID(Func<Player, Artifact, string> f);
public LuaArtifactBuilder OnObtain(Action<Player, Artifact> f);
public LuaArtifactBuilder OnRemoved(Action<Player, Artifact> f);
public LuaArtifactBuilder PreGameInitialized(Action<Player, Artifact> f);
public LuaArtifactBuilder ResetArtifactState(Action<Player, Artifact> f);
public LuaArtifactBuilder OnTileEffect(Action<Player, Permutation, Tile, List<Effect>, Artifact> f);
public LuaArtifactBuilder OnTilePostEffect(Action<Player, Permutation, Tile, List<Effect>, Artifact> f);
public LuaArtifactBuilder OnDiscardTileEffect(Action<Player, Tile, List<IAnimationEffect>, bool, bool, Artifact> f);
public LuaArtifactBuilder OnUnusedTileEffect(Action<Player, Permutation, Tile, List<Effect>, Artifact> f);
public LuaArtifactBuilder OnBlockEffect(Action<Player, Permutation, Block, List<Effect>, Artifact> f);
public LuaArtifactBuilder OnBlockAnimEffect(Action<Player, Permutation, Block, List<IAnimationEffect>, Artifact> f);
public LuaArtifactBuilder OnSelfEffect(Action<Player, Permutation, List<Effect>, Artifact> f);
public LuaArtifactBuilder OnRoundEndEffect(Action<Player, Permutation, List<IAnimationEffect>, Artifact> f);
public LuaArtifactBuilder OnSubscribeToPlayer(Action<Player, Artifact> f);
public LuaArtifactBuilder OnUnsubscribeToPlayer(Action<Player, Artifact> f);
public LuaArtifactBuilder WithDeckIn(string[] ids);
public LuaArtifactBuilder WithDeckBlocked(string[] ids);
public LuaArtifactBuilder WithSetIn(string[] ids);
public LuaArtifactBuilder WithSetBlocked(string[] ids);
public LuaArtifactBuilder WithMaterialRequired(string[] ids);
public LuaArtifact Build();
public LuaCraftableArtifact BuildCraftable();
public LuaCraftableArtifact BuildAndRegisterCraftable();
public LuaArtifact BuildAndRegister();
```
