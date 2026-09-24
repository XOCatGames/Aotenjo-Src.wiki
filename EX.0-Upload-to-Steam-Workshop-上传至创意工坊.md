> 本页同步自[中英双语模组手册](https://github.com/XOCatGames/Aotenjo-Src/blob/main/README.md)，源码基准和验证边界见 [Source](https://github.com/XOCatGames/Aotenjo-Src/blob/main/docs/SOURCE.md) / [Validation](https://github.com/XOCatGames/Aotenjo-Src/blob/main/docs/VALIDATION.md)。
> Mirrored from the current bilingual handbook; source baseline and test scope are linked above.

## 分享安装包与 Workshop

分享一个包含模组根目录的 ZIP，解压后直接有 `mods/你的文件夹/modinfo.json`。不要放入游戏 EXE、src、Unity Library、日志或自己的存档。每个示例包含 `img.png`，你可以换成自己的预览图；512×512以内是本教程的建议值，不是本次源码里验证出的服务端硬限制。

安装并验证本地模组后，在游戏模组管理器选择它并点击上传至创意工坊。上传器使用 name、description、整个模组目录和根目录 `img.png`。Steam 需要已连接；按 Steam 提示完成必要的创作者协议。新项目以 Private 可见性创建，检查页面后再改为公开。

首次发布保留 Workshop 页面中的 item ID。后续在同一个模组清单里写 `"workshopId": "你的item ID"`，再次上传更新该项目；省略会创建新项目。只用自己的项目 ID。上传器不会替你验证 Lua。

发布前完成上表，移除调试开关，说明测试过的游戏版本、模组版本、依赖、存档兼容范围和改动。最后在干净的 mods 目录解压你将分享的 ZIP 再测一次。

## ZIP packages and Workshop

Share a ZIP containing your mod's root folder. After extraction, the layout should be `mods/your_folder/modinfo.json`. Do not include the game executable, src, Unity Library, logs, or personal saves. Each example includes `img.png`; replace it with your preview. Keeping it within 512×512 is this tutorial's recommendation, not a server limit verified from this source.

After validating the local mod, select it in the game's mod manager and use Upload to Workshop. The uploader reads name, description, the complete mod folder, and root-level `img.png`. Steam must be connected; complete any creator agreements Steam requests. New items are created with Private visibility; review the item page before making it public.

Record the first upload's item ID. For updates, add `"workshopId": "your item ID"` to the same manifest and upload again. Omitting it creates a new item. Use only your own item ID. Uploading does not validate Lua.

Before publishing, complete the matrix, remove debug switches, and describe the tested game build, mod version, dependencies, save compatibility, and changes. Finally, extract the exact ZIP you will share into a clean mods directory and test once more.

先完成[七个示例验收表](https://github.com/XOCatGames/Aotenjo-Src/blob/main/docs/zh/testing.md)。 Complete the [acceptance matrix](https://github.com/XOCatGames/Aotenjo-Src/blob/main/docs/en/testing.md) before publishing.
