# Aotenjo 模组手册 / Modding handbook

欢迎，各位挖井人！这份教程会从新建模组文件夹开始，带大家添加自己的遗物、番种、牌材质和合成配方，也可以给喜欢的物品换张图片、给牌面换一套颜色。了解 Lua 基本语法，就可以跟着下面的示例动手做。

Start with basic Lua syntax and build custom artifacts, yakus, tile materials, crafting recipes, texture packs, and face colors.

**[中文完整手册](https://github.com/XOCatGames/Aotenjo-Src/blob/main/docs/zh/README.md) · [English handbook](https://github.com/XOCatGames/Aotenjo-Src/blob/main/docs/en/README.md)**

**[7 个完整示例 / Seven complete examples](https://github.com/XOCatGames/Aotenjo-Src/blob/main/example/README.md) · [下载全部 / Download ZIP](https://github.com/XOCatGames/Aotenjo-Src/raw/refs/heads/main/downloads/all-examples.zip)**

- [快速上手 / Getting started](https://github.com/XOCatGames/Aotenjo-Src/wiki/1.-Getting-Started-%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B)
- [自定义遗物 / Custom artifacts](https://github.com/XOCatGames/Aotenjo-Src/wiki/2.-Custom-Artifact-%E8%87%AA%E5%AE%9A%E4%B9%89%E9%81%97%E7%89%A9)
- [自定义番种 / Custom yakus](https://github.com/XOCatGames/Aotenjo-Src/wiki/3.-Custom-Patterns-%E8%87%AA%E5%AE%9A%E4%B9%89%E7%95%AA%E7%A7%8D)
- [牌材质与材质组 / Tile materials and sets](https://github.com/XOCatGames/Aotenjo-Src/wiki/4.-Custom-Tile-Materials-%E8%87%AA%E5%AE%9A%E4%B9%89%E7%89%8C%E4%BD%93)
- [Lua 与游戏对象 / Lua bridge](https://github.com/XOCatGames/Aotenjo-Src/wiki/5.-Lua-Bridge-Lua%E4%B8%8E%E6%B8%B8%E6%88%8F%E5%AF%B9%E8%B1%A1)
- [合成配方 / Crafting recipes](https://github.com/XOCatGames/Aotenjo-Src/wiki/6.-Recipes-%E8%87%AA%E5%AE%9A%E4%B9%89%E5%90%88%E6%88%90)
- [材质包与配色 / Texture packs and colors](https://github.com/XOCatGames/Aotenjo-Src/wiki/7.-Texture-Packs-%E6%9D%90%E8%B4%A8%E5%8C%85)
- [图片与本地化 / Assets and localization](https://github.com/XOCatGames/Aotenjo-Src/wiki/8.-Assets-and-Localization-%E5%9B%BE%E7%89%87%E4%B8%8E%E6%9C%AC%E5%9C%B0%E5%8C%96)
- [更多玩法示例 / Gameplay cookbook](https://github.com/XOCatGames/Aotenjo-Src/wiki/9.-Cookbook-%E7%8E%A9%E6%B3%95%E9%A3%9F%E8%B0%B1)
- [测试与发布 / Testing and publishing](https://github.com/XOCatGames/Aotenjo-Src/wiki/10.-Testing-and-Publishing-%E6%B5%8B%E8%AF%95%E4%B8%8E%E5%8F%91%E5%B8%83)
- [术语（仅 0.7.1.0+） / Terms (0.7.1.0+ only)](https://github.com/XOCatGames/Aotenjo-Src/wiki/11.-Glossary-Terms-%E6%9C%AF%E8%AF%AD)

**版本要求：术语注册和动态牌体的四个外观回调（`WithSpriteID`、`WithSpriteNamespaceID`、`WithOrnamentSpriteID`、`WithShadowID`）仅在 0.7.1.0 及之后版本可用，0.7.0.x 不支持。**
**Version requirement: glossary registration and the four dynamic body callbacks (`WithSpriteID`, `WithSpriteNamespaceID`, `WithOrnamentSpriteID`, `WithShadowID`) require 0.7.1.0 or later; they are unavailable in 0.7.0.x.**

## 查询 / Reference

- [API 签名与源码 / API signatures and source](https://github.com/XOCatGames/Aotenjo-Src/blob/main/reference/api-signatures.md)
- [事件 / Events](https://github.com/XOCatGames/Aotenjo-Src/blob/main/reference/events.md)
- [番种包、番种、材质与字体 ID / ID catalogs](https://github.com/XOCatGames/Aotenjo-Src/blob/main/reference/catalogs.md)
- [贴图目标目录 / Texture target catalog](https://github.com/XOCatGames/Aotenjo-Src/blob/main/reference/textures.csv)
- [源码基准 / Source baseline](https://github.com/XOCatGames/Aotenjo-Src/blob/main/docs/SOURCE.md)
- [测试结果与实机验收边界 / Validation scope](https://github.com/XOCatGames/Aotenjo-Src/blob/main/docs/VALIDATION.md)

教程参考当前源码编写，你在 Steam 安装的游戏可能还没有其中的新功能。可以先运行 Hello，再逐个尝试其他示例。目前 Boss、小道具、地点等内容还没有完整的 Lua Builder，需要相应接口后才能按教程的方式制作。旧 Wiki 链接也可以继续使用，里面已经更新成这版教程。

Rewritten against the current source snapshot, which is not a Steam release version. Test Hello on your installed build, then add examples one at a time. Bosses, gadgets, and locations without complete Lua builders are not advertised as supported. Legacy Wiki URLs remain available with updated content.
