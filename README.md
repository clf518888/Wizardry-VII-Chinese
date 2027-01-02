# 巫术 7 Gold 简体中文补丁 v1.0.1

适用于 Steam 上的 Windows 版《Wizardry 7: Crusaders of the Dark Savant》，即 **Wizardry Gold 1.1b**。支持原版和已安装 Genpei Turtle 的 Gold Bugfix v1.0.0 的版本。

汉化覆盖角色创建、属性与技能、战斗、物品、怪物、地图、对话和主线剧情。游戏内有 8,137 条消息记录、1,568 个名称字段和 72 条 Windows 界面文本。英文语音沿用原版，回答 NPC、输入口令和操作终端时请使用英文。

## 窗口自适应放大

游戏画面按原来的 16∶10 比例放大，鼠标点击位置随画面调整。宽屏两侧可能留有空白。启动菜单等 Windows 弹窗保持原尺寸。

从 v1.0 升级时，先退出游戏并备份旧文件，再同时替换 `wing32.dll` 和 `jpmod/jpmod.ini`。新版默认用 `height=9999` 适应窗口。想恢复原来的 640×400 画面，可将 `jpmod.ini` 中 `[display]` 下的 `height` 改为 `0`，然后重启游戏。

## 安装

1. 退出游戏。在 Steam 库中右击游戏，选择“管理”中的“浏览本地文件”，打开里面的 `wizardry7gold` 文件夹。确认能看到 `WIZARD.EXE`、`MSG.GLD` 和 `SCENARIO.GLD`。
2. 如果已经有 `wing32.dll` 或 `jpmod`，先把它们移到游戏目录外备份。请保留上一级 `Wizardry7` 目录里的 `WING32.DLL`。
3. 将本补丁的 `wizardry7gold` 文件夹里的 **wing32.dll 和 jpmod** 一起复制到游戏的 `wizardry7gold` 目录。安装后应能在同一级看到 `WIZARD.EXE`、`wing32.dll` 和 `jpmod`。
4. 从 Steam 启动 Windows Gold 版。也可以直接运行该目录里的 `WIZARD.EXE`。如果主菜单仍是英文，先检查是否选了 DOS 版，或把文件复制到了多一层的文件夹。

## 可选的玩法修正

想修复外交、战斗节奏和 NPC 交涉问题，可以另行下载 [Wizardry 7 Gold Bugfix v1.0.0](https://www.moddb.com/games/wizardry-vii-crusaders-of-the-dark-savant/downloads/wizardry-7-gold-bugfix-patch)。先把原版 `WIZARD.EXE` 备份到游戏目录外，再用该作者发布的 `Wiz7GoldPatch.zip` 里的同名程序替换它。简体中文补丁的安装步骤相同。

本包仅提供汉化文件、源码和使用说明。游戏本体、存档和第三方修正程序由玩家自行提供。修正程序会缩短部分剧情等待时间。

## 游戏内输入

对话框里请用英文。括号中的词是提示，输入时去掉括号，把下划线换成空格。例如黑市提示 `BLACK_MARKET` 应输入 `BLACK MARKET`。旅店可试 `ROOM` 或 `DRINK`。更多词条见 [对话关键词](对话关键词.txt)。

## 卸载和恢复

退出游戏，把这次放入的 `wing32.dll` 和 `jpmod` 移出 `wizardry7gold`。如果安装过其他汉化，可恢复之前备份的文件。若还要撤销玩法修正，再将原版 `WIZARD.EXE` 放回同一目录。

Steam 验证游戏文件完整性可能替换修正程序。重新安装前请核对下方的版本信息。

## 版本核对

在游戏的 `wizardry7gold` 文件夹中打开 PowerShell，运行 `Get-FileHash .\WIZARD.EXE -Algorithm SHA256`。本版核对过以下两个程序。

| 程序 | SHA-256 |
| --- | --- |
| Steam Gold 1.1b | `1c5680d4074856adb5e524fd147c38f0e335c6314e87a62ffea159e9dd2f6933` |
| Gold Bugfix v1.0.0 | `0c522e996391edd875dbbcfa0a12c39ca2cd06477a68102ef0dde27d5dfeaf84` |

窗口放大功能已在独立 Gold 修正版副本上试用。反馈时请附地点、上一句对白、输入词和截图。

## 源码与致谢

中文汉化由白璃与玩家共同推进。文字显示模块基于 higesho 的 [wiz-ja · wiz7-v1.1.6](https://github.com/higesho/wiz-ja/tree/wiz7-v1.1.6/wiz7)，保留其 [MIT 许可证](LICENSE)。感谢 Genpei Turtle 制作独立的玩法修正补丁。

译文位于 `wizardry7gold/jpmod`，文件使用 UTF-8。游戏内消息用编号索引，名称表按游戏数据中的位置匹配，Windows 词表按原文匹配。请保留原有的英文输入词、占位符和演出控制符。

使用 MinGW-w64 在 `src` 目录中编译 32 位 DLL。发布版配置默认关闭调试日志。

```sh
gcc -m32 -O2 -std=gnu99 -fno-strict-aliasing -mpreferred-stack-boundary=2 -mincoming-stack-boundary=2 -fno-omit-frame-pointer -shared -static-libgcc -I. wing32_proxy.c wing32.def -o wing32.dll -lgdi32 -luser32 -DWIZ7JP_TEST
```
