> 本页与[中英双语模组教程](https://github.com/XOCatGames/Aotenjo-Src/blob/main/README.md)同步更新。想了解参考的源码和已经做过的检查，可以查看 [Source](https://github.com/XOCatGames/Aotenjo-Src/blob/main/docs/SOURCE.md) / [Validation](https://github.com/XOCatGames/Aotenjo-Src/blob/main/docs/VALIDATION.md)。
> Mirrored from the current bilingual handbook; source baseline and test scope are linked above.

## 2. 开启测试控制台

为了方便拿到刚做好的遗物和牌，可以在测试模组的 `init()` 中临时加上 `CS.Constants.CONSOLE_ENABLED = true`。保存后完整重启游戏，开一个测试用的新局，按 F2 打开控制台。

这里的 `Constants` 是游戏运行时的全局类型，没有包含在本次公开源码中。旧版本或其他平台可能没有这个开关；如果它报错，先删掉这一行，通过正常游玩和图鉴检查已有功能，并记下测试的游戏版本。测试请使用单独的新存档，发布模组时也要删掉这个调试开关。

控制台中常用的指令如下：

| 指令 | 例子 | 作用 |
| --- | --- | --- |
| `give` | `give tutorial_artifact:coin_twos` | 获得已注册遗物；正常槽位与规则仍适用 |
| `addSlot` | `addSlot 3` | 增加3个槽位，便于组合测试 |
| `setHand` | `setHand 222m333p` | 替换手牌；m万、p饼、s索、z字牌；不要在正在计分时调用 |
| `setMat` | `setMat 0-2 tutorial_gems:ruby` | 设置索引0、1、2的材质，区间两端都包含 |
| `setFont` | `setFont 0 blue` | 改第0张手牌字体，便于观察配色 |
| `earn` | `earn 20` | 增加20金币 |
| `upgradeYaku` | `upgradeYaku custom_yaku:tutorial_yaku:all_twos 1` | 增加1级，不是设为1级 |
| `seed` | `seed` | 显示当前种子 |
| `help` | `help` | 列出当前发行版可用命令 |

记不清指令时，可以先输入 `help`，查看当前版本支持的用法，再按错误提示调整。不同指令的下标和范围规则也可能不同，例如这里 `setMat` 的范围包含末端，但旧版 `setCorrupted` 不能直接套用这个规则。

## Enable a test console

Temporarily add `CS.Constants.CONSOLE_ENABLED = true` inside the test mod's `init()`, fully restart, enter a fresh test run, and press F2. Constants is a global runtime type absent from this public snapshot. Older builds or other platforms may lack this switch. Remove the line if it errors; test available features through normal gameplay/collections and record the build version. Do not modify a real save to work around this. Remove the switch from release packages.

| Command | Example | Exact meaning |
| --- | --- | --- |
| `give` | `give tutorial_artifact:coin_twos` | Obtain a registered artifact; normal slot/rule checks apply |
| `addSlot` | `addSlot 3` | Add three artifact slots for combination tests |
| `setHand` | `setHand 222m333p` | Replace hand; m=characters, p=circles, s=bamboo, z=honors; do not run while scoring |
| `setMat` | `setMat 0-2 tutorial_gems:ruby` | Set indices 0, 1, 2; both endpoints are included |
| `setFont` | `setFont 0 blue` | Change the font of hand tile 0 |
| `earn` | `earn 20` | Add 20 coins |
| `upgradeYaku` | `upgradeYaku custom_yaku:tutorial_yaku:all_twos 1` | Add one level, not set level to one |
| `seed` | `seed` | Show the current seed |
| `help` | `help` | List commands available in this build |

Use the installed build's help and errors as the final authority. Legacy commands may have different index/range behavior; do not apply setMat's inclusive range rule to an older setCorrupted implementation.
