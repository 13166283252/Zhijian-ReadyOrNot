# Zhijian · 至简 — Ready or Not Mod Manager

**Windows x64 · .NET Framework 4.8 · v0.8.2**

[English ZIP](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v0.8.2/Zhijian-ReadyOrNot-0.8.2-EN.zip) · [中文下载](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v0.8.2/Zhijian-ReadyOrNot-0.8.2-CN.zip)

Manage PAK and UE4SS mods, compare conflicting PAK assets, adjust load order and switch profiles. Extract one edition into a writable folder outside the game. Run the EXE and verify the game and library paths before deploying. Install only trusted mods. UE4SS scripts and DLLs can execute code.

管理 PAK 和 UE4SS 模组，比较冲突资源、调整加载顺序并切换方案。任选一个语言包，解压到游戏目录外的可写文件夹，运行 EXE。部署前核对游戏路径和模组库。UE4SS 脚本和 DLL 可以执行代码，请仅安装可信模组。

## 0.8.2 · Voice pack import / 散装语音导入

**Extract the entire ZIP. Keep repak.exe next to the manager.** Drag in a folder, ZIP, 7z or RAR containing a recognized voice directory such as TOC with OGG files. Zhijian converts voices and adjacent sub_*.csv subtitles into a PAK for normal deployment and removal. 275 voice folders are recognized. For 7z and RAR, install 7-Zip. For mixed PAK or UE4SS packages, import the voice folder separately. Choose one variant if a pack contains multiple versions of the same voice.

**请完整解压，将 repak.exe 保留在管理器旁。** 拖入含 TOC 等原版语音目录的文件夹、ZIP、7z 或 RAR，至简会把 OGG 和同目录的 sub_*.csv 字幕转为可部署、可撤回的 PAK。支持 275 个语音目录。7z 和 RAR 需要安装 7-Zip。混合包请单独导入语音目录，同角色有多个版本时请选择其中一个。

Saki TOC test: all 285 files matched after conversion. Mock deployment and removal passed. In-game playback is unverified. Includes [repak 0.2.3](https://github.com/trumank/repak) under the MIT license.

Saki TOC 转换后 285 个文件逐一校验一致，模拟部署和撤回通过。尚未验证游戏内播放。随附 repak 0.2.3 及 MIT 许可。

## Security / 安全说明
The manager is unsigned. The previous English 0.8.1 ZIP had an unresolved Bkav Pro detection (1/68). No scan results are provided for 0.8.2. SHA256SUMS.txt verifies file integrity only.

管理器未签名。旧版 0.8.1 英文包曾有 Bkav Pro 检出（1/68），尚未确认是否误报。本次未提供 0.8.2 扫描结果。SHA256SUMS.txt 仅用于核对文件完整性。
