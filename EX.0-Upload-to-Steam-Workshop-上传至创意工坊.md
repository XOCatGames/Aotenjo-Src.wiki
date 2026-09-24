> 本页与[中英双语模组教程](https://github.com/XOCatGames/Aotenjo-Src/blob/main/README.md)同步更新。想了解参考的源码和已经做过的检查，可以查看 [Source](https://github.com/XOCatGames/Aotenjo-Src/blob/main/docs/SOURCE.md) / [Validation](https://github.com/XOCatGames/Aotenjo-Src/blob/main/docs/VALIDATION.md)。
> Mirrored from the current bilingual handbook; source baseline and test scope are linked above.

## 5. 打包并上传创意工坊

测试完成后，把自己的模组文件夹打包成 ZIP。其他玩家解压到 `mods` 后，应该能直接找到 `mods/你的文件夹/modinfo.json`，里面只放模组需要的文件，不要把游戏 EXE、src、Unity Library、日志或自己的存档一起打包。

示例中的 `img.png` 是预览图，可以换成自己的图片。教程建议先使用512×512以内的尺寸；这个尺寸是制作建议，并不是从当前源码确认的服务端上限。

想发布到 Workshop，先确认本地模组已经能正常运行，再打开游戏的模组管理器，选中它并点击上传至创意工坊。上传时会使用清单中的 name、description、整个模组文件夹，以及根目录的 `img.png`。

上传前保持 Steam 已连接，并按提示完成需要的创作者协议。新项目默认以 Private 状态创建，可以先打开项目页面检查名字、介绍和预览图，确认无误后再改成公开。

第一次上传后，记下自己 Workshop 页面的 item ID。以后更新时，在同一个模组的清单里加上 `"workshopId": "你的item ID"`，再上传就会更新原来的项目。如果没有填写，会创建一个新项目；这里要使用自己的项目 ID。

上传工具不会检查 Lua 效果是否正确，所以发布前还是要把上面的测试做完，删掉调试开关，并在介绍里写清楚测试过的游戏版本、模组版本、依赖、存档兼容情况和本次改动。最后，把准备分享的 ZIP 解压到一个干净的 `mods` 目录，再按玩家的安装方式试一次。

## ZIP packages and Workshop

Share a ZIP containing your mod's root folder. After extraction, the layout should be `mods/your_folder/modinfo.json`. Do not include the game executable, src, Unity Library, logs, or personal saves. Each example includes `img.png`; replace it with your preview. Keeping it within 512×512 is this tutorial's recommendation, not a server limit verified from this source.

After validating the local mod, select it in the game's mod manager and use Upload to Workshop. The uploader reads name, description, the complete mod folder, and root-level `img.png`. Steam must be connected; complete any creator agreements Steam requests. New items are created with Private visibility; review the item page before making it public.

Record the first upload's item ID. For updates, add `"workshopId": "your item ID"` to the same manifest and upload again. Omitting it creates a new item. Use only your own item ID. Uploading does not validate Lua.

Before publishing, complete the matrix, remove debug switches, and describe the tested game build, mod version, dependencies, save compatibility, and changes. Finally, extract the exact ZIP you will share into a clean mods directory and test once more.

发布前，记得先按[示例测试步骤](https://github.com/XOCatGames/Aotenjo-Src/blob/main/docs/zh/testing.md)在游戏里试一遍。 Complete the [acceptance matrix](https://github.com/XOCatGames/Aotenjo-Src/blob/main/docs/en/testing.md) before publishing.
