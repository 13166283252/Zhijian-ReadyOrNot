# Zhijian · 至简 — Ready or Not Mod Manager

**Windows x64 · .NET Framework 4.8 · v0.8.6**

| Language / 语言 | Single file / 单文件 | With documentation and licenses / 含说明与许可 | Source / 源码 |
|---|---|---|---|
| English | [Download EXE](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v0.8.6/ZhijianRON-0.8.6-EN.exe) | [English ZIP](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v0.8.6/Zhijian-ReadyOrNot-0.8.6-EN.zip) | [Source ZIP](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v0.8.6/Zhijian-0.8.6-EN-Source.zip) |
| 简体中文 | [下载 EXE](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v0.8.6/ZhijianRON-0.8.6-CN.exe) | [中文 ZIP](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v0.8.6/Zhijian-ReadyOrNot-0.8.6-CN.zip) | [源码 ZIP](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v0.8.6/Zhijian-0.8.6-CN-Source.zip) |

Manage PAK and UE4SS mods, compare conflicting assets, adjust load order and switch profiles. Import loose OGG voice packs, RONBANK native sound-bank loaders, and FMOD `.bank` packs. Download one EXE to a writable folder outside the game. When upgrading, close the previous version and keep the same folder. Verify the game and library paths before deploying.

管理 PAK 和 UE4SS 模组，比较冲突资源、调整加载顺序并切换方案；支持内置语音打包、RONBANK 原生音效库加载器及 FMOD `.bank` 音效包。任选一个语言的 EXE，放在游戏目录外可写的文件夹中。升级时先关闭旧版，沿用原文件夹，部署前核对游戏和模组库路径。

## 0.8.6 · RONBANK and context-aware menus / RONBANK 与按条目右键菜单

### RONBANK native loader and sound banks / 原生加载器与音效库

- Import the **RONBANK loader package** containing `dsound.dll`; Zhijian deploys it to `ReadyOrNot\Binaries\Win64\dsound.dll`.
- Import sound packs containing FMOD `.bank` files; Zhijian deploys them to `ReadyOrNot\Content\FMOD\Desktop\ModBanks`.
- A **converter-only** archive containing `ronbank.exe` is kept in the library as a tool and is never written into the game. Right-click that entry and choose **Run RONBANK converter / 运行 RONBANK 转换器**.
- Only one `dsound.dll` loader may be enabled at a time, and bank packs require an enabled loader. Duplicate bank names and unmanaged destination collisions are blocked. Legacy `Modding.bank` packs must be converted first.
- Deployments are recorded separately in `ronbank.db` with SHA-256 checks and support verified removal and rollback.

- 导入含 `dsound.dll` 的 **RONBANK 主加载器包**，部署到 `ReadyOrNot\Binaries\Win64\dsound.dll`。
- 导入含 FMOD `.bank` 的音效包，部署到 `ReadyOrNot\Content\FMOD\Desktop\ModBanks`。
- 仅含 `ronbank.exe` 的 **Converter 转换工具包**只保存在模组库中，绝不写入游戏；右键该条目选择 **运行 RONBANK 转换器**。
- 同时只能启用一个 `dsound.dll` 加载器，音效库必须同时启用加载器。同名 `.bank`、未托管的同名目标文件会被阻止覆盖；旧式 `Modding.bank` 需先用转换器处理。
- 部署使用独立的 `ronbank.db` 清单记录 SHA-256，支持核验、单包卸载与失败回滚。

### Context-aware right-click menus / 右键菜单按条目显示

The right-click menu is rebuilt for the selected entry before it opens. **试听阵亡音乐 / Preview death music** appears only on death music packs. **运行 RONBANK 转换器 / Run RONBANK converter** appears only when that entry actually contains `ronbank\ronbank.exe`. Script restore and script-folder actions appear only where applicable, and Uninstall is hidden for converter-only tools. Version 0.8.6 prepares the WPF template and theme brushes before opening, fixing the unstyled pale menu seen in the unreleased 0.8.5 iteration.

右键菜单会在打开前按所选条目重新生成。**试听阵亡音乐**只在阵亡音乐包上出现；**运行 RONBANK 转换器**只在条目确实含 `ronbank\ronbank.exe` 时出现。脚本相关操作仅在适用时显示，仅含转换工具时不再显示“卸载”。0.8.6 在打开前准备好 WPF 模板和主题画刷，修复了未公开发布的 0.8.5 迭代中出现的浅色无样式菜单问题。

### Still included / 原有能力

PAK, UE4SS Lua/DLL and mixed packages; conflict inspection and load-order tools; profiles and tags; hard-link/cache storage controls; built-in OGG voice packing with bundled repak 0.2.3 and SHA-256 self-check. 7z and RAR imports require 7-Zip installed. Death-music integration requires its matching pack and keeping Zhijian running during play.

保留 PAK、UE4SS Lua/DLL 与混合包管理、冲突检查、加载顺序、方案与标签、硬链接/缓存存储控制，以及带 SHA-256 自检的内置 repak 0.2.3 语音打包。7z/RAR 导入需安装 7-Zip；阵亡音乐需配套音乐包并在游玩时保持至简运行。

### Verification / 验证范围

Both editions compiled and passed the full isolated regression suites. The real `ronbank.exe` Converter package was imported as a non-deployed tool in a test library. The official RONBANK loader/bank distribution was not available during this build; native loader and bank deployment paths were verified with isolated test fixtures, not an in-game load test.

中英文版均已编译并通过完整隔离回归测试。真实的 `ronbank.exe` Converter 包已在测试库中作为非部署工具成功导入。构建时没有官方 RONBANK 加载器/音效库发行包，因此原生加载器与音效库部署路径使用隔离测试样本验证，尚未进行游戏内实机加载测试。

## Security / 安全说明

The manager is unsigned. Only deploy trusted mods. UE4SS scripts/DLLs and RONBANK's `dsound.dll` are native or active content that runs with the game; installing this manager does not certify a mod as safe. The English 0.8.1 ZIP previously had a single Bkav Pro detection (1/68); that report does not cover 0.8.6, and no scanner results are claimed for this release. [SHA256SUMS.txt](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v0.8.6/SHA256SUMS.txt) verifies file integrity only.

管理器未签名，请仅安装可信模组。UE4SS 脚本/DLL 与 RONBANK 的 `dsound.dll` 会随游戏运行，至简不能替第三方模组的安全背书。旧版英文 0.8.1 压缩包曾有一个 Bkav Pro 检出（1/68），该报告不涵盖 0.8.6，本次也未声称任何扫描结果。校验文件仅用于核对文件完整性。
