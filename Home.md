# Aotenjo 模组手册 / Modding handbook

只需要 Lua 基本语法，从第一个可运行模组到自定义藏品、番种、牌材质、合成、材质包与配色。

Start with basic Lua syntax and build custom artifacts, yakus, tile materials, crafting recipes, texture packs, and face colors.

**[中文完整手册](https://github.com/XOCatGames/Aotenjo-Src/blob/main/docs/zh/README.md) · [English handbook](https://github.com/XOCatGames/Aotenjo-Src/blob/main/docs/en/README.md)**

**[7 个完整示例 / Seven complete examples](https://github.com/XOCatGames/Aotenjo-Src/blob/main/example/README.md) · [下载全部 / Download ZIP](https://github.com/XOCatGames/Aotenjo-Src/raw/refs/heads/main/downloads/all-examples.zip)**

- [快速上手 / Getting started](https://github.com/XOCatGames/Aotenjo-Src/wiki/1.-Getting-Started-%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B)
- [自定义藏品 / Custom artifacts](https://github.com/XOCatGames/Aotenjo-Src/wiki/2.-Custom-Artifact-%E8%87%AA%E5%AE%9A%E4%B9%89%E9%81%97%E7%89%A9)
- [自定义番种 / Custom yakus](https://github.com/XOCatGames/Aotenjo-Src/wiki/3.-Custom-Patterns-%E8%87%AA%E5%AE%9A%E4%B9%89%E7%95%AA%E7%A7%8D)
- [牌材质与材质组 / Tile materials and sets](https://github.com/XOCatGames/Aotenjo-Src/wiki/4.-Custom-Tile-Materials-%E8%87%AA%E5%AE%9A%E4%B9%89%E7%89%8C%E4%BD%93)
- [Lua 与游戏对象 / Lua bridge](https://github.com/XOCatGames/Aotenjo-Src/wiki/5.-Lua-Bridge-Lua%E4%B8%8E%E6%B8%B8%E6%88%8F%E5%AF%B9%E8%B1%A1)
- [合成配方 / Crafting recipes](https://github.com/XOCatGames/Aotenjo-Src/wiki/6.-Recipes-%E8%87%AA%E5%AE%9A%E4%B9%89%E5%90%88%E6%88%90)
- [材质包与配色 / Texture packs and colors](https://github.com/XOCatGames/Aotenjo-Src/wiki/7.-Texture-Packs-%E6%9D%90%E8%B4%A8%E5%8C%85)
- [图片与本地化 / Assets and localization](https://github.com/XOCatGames/Aotenjo-Src/wiki/8.-Assets-and-Localization-%E5%9B%BE%E7%89%87%E4%B8%8E%E6%9C%AC%E5%9C%B0%E5%8C%96)
- [玩法食谱 / Gameplay cookbook](https://github.com/XOCatGames/Aotenjo-Src/wiki/9.-Cookbook-%E7%8E%A9%E6%B3%95%E9%A3%9F%E8%B0%B1)
- [测试与发布 / Testing and publishing](https://github.com/XOCatGames/Aotenjo-Src/wiki/10.-Testing-and-Publishing-%E6%B5%8B%E8%AF%95%E4%B8%8E%E5%8F%91%E5%B8%83)

## 查询 / Reference

- [API 签名与源码 / API signatures and source](https://github.com/XOCatGames/Aotenjo-Src/blob/main/reference/api-signatures.md)
- [事件 / Events](https://github.com/XOCatGames/Aotenjo-Src/blob/main/reference/events.md)
- [番种包、番种、材质与字体 ID / ID catalogs](https://github.com/XOCatGames/Aotenjo-Src/blob/main/reference/catalogs.md)
- [贴图目标目录 / Texture target catalog](https://github.com/XOCatGames/Aotenjo-Src/blob/main/reference/textures.csv)
- [源码基准 / Source baseline](https://github.com/XOCatGames/Aotenjo-Src/blob/main/docs/SOURCE.md)
- [测试结果与实机验收边界 / Validation scope](https://github.com/XOCatGames/Aotenjo-Src/blob/main/docs/VALIDATION.md)

本手册按当前源码重写。源码快照不是 Steam 发行版本号；先在目标游戏版本测试 Hello，再逐个增加示例。尚无完整 Lua Builder 的 Boss、小道具、地点等功能不列为已支持。旧 Wiki 地址保留，内容已与新手册同步。

Rewritten against the current source snapshot, which is not a Steam release version. Test Hello on your installed build, then add examples one at a time. Bosses, gadgets, and locations without complete Lua builders are not advertised as supported. Legacy Wiki URLs remain available with updated content.
