# Zhijian · 至简 — Ready or Not Mod Manager

**Windows x64 · .NET Framework 4.8 · v0.8.3**

| Language / 语言 | Single file / 单文件 | With documentation and licenses / 含说明与许可 |
|---|---|---|
| English | [Download EXE](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v0.8.3/ZhijianRON-0.8.3-EN.exe) | [English ZIP](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v0.8.3/Zhijian-ReadyOrNot-0.8.3-EN.zip) |
| 简体中文 | [下载 EXE](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v0.8.3/ZhijianRON-0.8.3-CN.exe) | [中文 ZIP](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v0.8.3/Zhijian-ReadyOrNot-0.8.3-CN.zip) |

Manage PAK and UE4SS mods, compare conflicting assets, adjust load order and switch profiles. Download one EXE to a writable folder outside the game. When upgrading, close the previous version and keep the same folder. Verify the game and library paths before deploying.

管理 PAK 和 UE4SS 模组，比较冲突资源、调整加载顺序并切换方案。任选一个语言的 EXE，放在游戏目录外可写的文件夹中。升级时先关闭旧版，沿用原文件夹，部署前核对游戏和模组库路径。

## 0.8.3 · Built-in voice packing / 内置语音打包

**No separate repak.exe required.** Drop a voice pack such as a TOC folder containing OGG files and subtitles. The manager temporarily extracts the bundled [repak 0.2.3](https://github.com/trumank/repak), checks its SHA-256 before running it and removes it after packing. 7z and RAR archives still require 7-Zip. For mixed PAK or UE4SS packages, import loose voices separately.

**无需另放 repak.exe。** 拖入包含 OGG 和字幕的 TOC 等语音目录即可自动打包。至简会临时提取内置的 repak，运行前核对 SHA-256，打包后清理。7z 和 RAR 仍需安装 7-Zip。混合包请单独导入散装语音目录。

Both editions passed simulated deployment and removal. All 285 Saki TOC files matched after conversion. In-game playback remains unverified.

中英文版均通过模拟部署和撤回测试，Saki TOC 转换后 285 个文件逐一校验一致。尚未验证游戏内播放。

## Security / 安全说明
The manager is unsigned. Only install trusted mods. The English 0.8.1 ZIP had an unresolved Bkav Pro detection (1/68). No scan results are provided for 0.8.3. [SHA256SUMS.txt](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v0.8.3/SHA256SUMS.txt) verifies file integrity only.

管理器未签名，请仅安装可信模组。旧版 0.8.1 英文包曾有 Bkav Pro 检出（1/68），尚未确认是否误报。本次未提供 0.8.3 扫描结果。校验文件仅用于核对文件完整性。
