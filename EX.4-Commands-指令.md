> 本页同步自[中英双语模组手册](https://github.com/XOCatGames/Aotenjo-Src/blob/main/README.md)，源码基准和验证边界见 [Source](https://github.com/XOCatGames/Aotenjo-Src/blob/main/docs/SOURCE.md) / [Validation](https://github.com/XOCatGames/Aotenjo-Src/blob/main/docs/VALIDATION.md)。
> Mirrored from the current bilingual handbook; source baseline and test scope are linked above.

## 开启测试控制台

在测试模组 `init()` 里临时写 `CS.Constants.CONSOLE_ENABLED = true`，完整重启，进入测试新局，按 F2。这个类型是游戏运行时的全局类型，不在当前公开源码快照中。旧版、不同平台可能没有该开关。它报错时删掉该行；通过正常游玩/图鉴测试可用功能，记录发行版信息，不要为了测试而修改真实存档。发布包不要留该开关。

| 指令 | 例子 | 精确含义 |
| --- | --- | --- |
| `give` | `give tutorial_artifact:coin_twos` | 获得已注册藏品；正常槽位与规则仍适用 |
| `addSlot` | `addSlot 3` | 增加3个槽位，便于组合测试 |
| `setHand` | `setHand 222m333p` | 替换手牌；m万、p饼、s索、z字牌；不要在正在计分时调用 |
| `setMat` | `setMat 0-2 tutorial_gems:ruby` | 设置索引0、1、2的材质，区间两端都包含 |
| `setFont` | `setFont 0 blue` | 改第0张手牌字体，便于观察配色 |
| `earn` | `earn 20` | 增加20金币 |
| `upgradeYaku` | `upgradeYaku custom_yaku:tutorial_yaku:all_twos 1` | 增加1级，不是设为1级 |
| `seed` | `seed` | 显示当前种子 |
| `help` | `help` | 列出当前发行版可用命令 |

以实际 `help` 和错误提示为准。某些旧指令的索引、范围语义不同，例如不要把 `setMat` 的包含末端规则套到旧版 `setCorrupted`。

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
