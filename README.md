# Zhijian · 至简 — Ready or Not Mod Manager

**Windows x64 · .NET Framework 4.8 · v0.8.1**

[English ZIP](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v0.8.1/Zhijian-ReadyOrNot-0.8.1-EN.zip) · [中文下载](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v0.8.1/Zhijian-ReadyOrNot-0.8.1-CN.zip)

Manage PAK and UE4SS mods, compare conflicting PAK assets, adjust load order and switch profiles. Extract one edition into a writable folder outside the game. Run the EXE and verify the game and library paths before deploying. Install only trusted mods. UE4SS scripts and DLLs can execute code.

管理 PAK 和 UE4SS 模组，比较冲突资源、调整加载顺序并切换方案。任选一个语言包，解压到游戏目录外的可写文件夹，运行 EXE。部署前核对游戏路径和模组库。UE4SS 脚本和 DLL 可以执行代码，请仅安装可信模组。

## 0.8.1
Standard ZIP imports now allow up to 50,000 entries. Ordinary ZIP and folder imports limit selected data to 32 GiB per operation and reserve 256 MiB based on initial local free space. Additional companion file types are filtered. External 7-Zip staging and special music imports are outside these limits.

普通 ZIP 最多 5 万个条目。普通 ZIP 和文件夹单次导入上限为 32 GiB，按本地盘初始可用空间预留 256 MiB。加强附带文件过滤。外部 7-Zip 临时解压和专用音乐导入不适用这些限制。

## Security / 安全说明
Both builds are unsigned. The [English ZIP report](https://www.virustotal.com/gui/file/55a37dd40a4754917eb5c1088bdfee80bdcb31bf631c66a6cb1bc662800307c5) showed one detection (Bkav Pro, 1/68), unresolved. No scan result is available here for the Chinese ZIP. SHA256SUMS.txt verifies file integrity only.

两个版本均未签名。英文包曾有 1/68 检出（Bkav Pro），尚未确认是否误报。暂无中文包的扫描结果。SHA256SUMS.txt 仅用于核对文件完整性。

