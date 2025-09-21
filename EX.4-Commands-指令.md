<h1>Aotenjo 控制台使用与速查表</h1>
<p><em>Aotenjo Console Usage &amp; Quick Reference</em></p>
<hr>
<h2>1. 启用控制台 / Enable Console</h2>
<p>在代码中启用控制台：<br>
Enable the console in code:</p>
<pre><code class="language-csharp">CS.Aotenjo.Constants.CONSOLE_ENABLED = true;
</code></pre>
<p>进入游戏后按F2即可使用输入框调用调试命令。<br>
Press <strong>F2</strong> in-game to open the input field and run debug commands.</p>
<hr>
<h2>2. 常用指令速查表 / Common Command Cheat Sheet</h2>

指令 / Command | 用法 / Usage | 说明 / Description
-- | -- | --
setHand | setHand 111m222p333s | 将手牌设置为指定牌序列（支持标准 Riichi 牌谱格式）Set player hand to given tiles
earn | earn 999 | 增加金币 / Add coins
give | give jade_mirror | 给玩家指定遗物/ Give artifact
giveGadget | giveGadget rice| 给玩家指定小道具 / Give player a gadget
addBaseFu | addBaseFu 0 20 | 给手牌第 0 张牌增加 20 符 / Add Fu to tile index
upgradeYaku | upgradeYaku QingYiSe 3 | 升级指定番种到指定等级 / Upgrade Yaku to level
setLevel | setLevel 5 | 将当前关卡设置为 南风东 / Set current level
setBoss | setBoss Heartless [hard] | 设置当前 Boss，支持 hard 参数 / Set current boss (with optional hard mode)
passLevel | passLevel | 跳过当前关卡，直接结算胜利 / Skip current level
addSlot | addSlot 3 | 增加 3 个遗物槽位 / Add artifact slots
giveDiscard | giveDiscard 5 | 增加 5 次弃牌机会 / Add discard chances
setAscensionLevel | setAscensionLevel 8 | 设置进阶等级为 天级 / Set ascension level
setCorrupted | setCorrupted 0-4 | 将手牌第 0–4 张牌设为腐化 / Corrupt tiles by index
setMat | setMat 0-13 agate | 将手牌第 0-13 张牌设为玛瑙牌 / Set tiles materials by index
unlockAllYakus | unlockAllYakus | 解锁全部番种 / Unlock all Yakus
seed | seed | 输出当前运行种子 / Print current run seed
help | help | 显示所有可用指令 / List all commands