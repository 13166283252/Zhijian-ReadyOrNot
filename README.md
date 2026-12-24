# Zhijian · 至简 — Ready or Not Mod Manager

**Version 1.0.0 · Windows x64 · .NET Framework 4.8 · Portable single-file app**

| Language / 语言 | Single file / 单文件 | With documentation and licenses / 含说明与许可 | Source / 源码 |
|---|---|---|---|
| English | [Download EXE](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v1.0.0/ZhijianRON-1.0.0-EN.exe) | [English ZIP](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v1.0.0/Zhijian-ReadyOrNot-1.0.0-EN.zip) | [Source ZIP](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v1.0.0/Zhijian-1.0.0-EN-Source.zip) |
| 简体中文 | [下载 EXE](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v1.0.0/ZhijianRON-1.0.0-CN.exe) | [中文 ZIP](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v1.0.0/Zhijian-ReadyOrNot-1.0.0-CN.zip) | [源码 ZIP](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v1.0.0/Zhijian-1.0.0-CN-Source.zip) |

Manage Ready or Not mods offline: PAKs, UE4SS scripts and bundled runtimes, RONBANK loaders and sound banks, packed voice mods, and optional death music. Version 1.0.0 is the first finished release that combines the mature deployment, recovery and storage workflow developed since 0.9.2. Download one EXE to a writable folder outside the game. Close older versions when upgrading and keep the same program folder so the adjacent mod library is preserved.

至简 1.0.0 是首个正式成品版，把 0.9.2 之后完成的覆盖更新、持久事务回滚、自带 UE4SS 运行时、整合包组件保留、游戏体检与批量存储管理统一整理发布。完全离线，中英文单文件可选。请把 EXE 放在游戏目录外可写的文件夹；升级时关闭旧版并沿用原程序文件夹，以保留相邻模组库。

## What is in 1.0.0 / 正式版能力

### 1. Smart updates and deployment / 智能覆盖与部署

- **Original-name smart overrides** handle base packs plus Update Packs without renaming everything. For same target filenames among selected mods, the highest row wins and only its complete PAK is written under the original name. Lower copies become shadow entries. Base rows stay **Deployed**, with a subtitle showing how many files are supplied by higher priority and by which mod.
- Preview and conflict scanning explain takeover, shadowed copies, withdrawal and new files. Reorder or uncheck an update and Apply again to switch winners. Removing/deleting an active Update Pack restores the other selected base mods first.
- **List order (forced renaming)** remains available when two complete same-name PAKs really must load together. It assigns unique names and descending priority from the top. Switching modes requires another deployment.
- A **persistent deployment transaction** snapshots managed state before every Apply. Same-volume hard-link backups protect PAKs/RONBANK files/Win64 loaders; the Win64 `ue4ss` tree and ledgers are preserved separately. Any validation, copy or commit failure rolls back the entire run across PAK, UE4SS, RONBANK and music. An interrupted run leaves `.ZhijianRON\Transactions\active`; the next launch restores the previous state and notifies the user. Successful commits cannot be rolled back accidentally.
- **原名智能覆盖**：基础包与 Update Pack 可直接保持原名部署，上方优先，只写胜者的完整 PAK，下方副本不单独写入。基础包仍显示“已部署”，副标题注明被覆盖项及来源。重排、取消更新或永久删除更新会自动换回基础版本；“列表优先”强制改名模式保留给需要同时加载两个完整同名包的场合。
- **持久部署事务**：每轮部署前轻量快照受管状态，同卷硬链接备份 PAK、RONBANK 和 Win64 加载器，另存 Win64 `ue4ss` 目录树及所有清单。任何一步失败会跨组件回滚；进程中断后下次启动自动恢复并提示。成功提交后自动清理备份。

### 2. Unified multi-component imports / 多组件统一导入

- One archive no longer stops at its first recognized type. An entry can retain ordinary PAKs, UE4SS Lua/DLL scripts, a RONBANK `dsound.dll` loader, FMOD `.bank` files, the `ronbank.exe` converter tool and recognized packable voice components. The row subtitle lists every actual component; a combined row is **Deployed** only when all parts are installed and **Partial** if any is missing.
- Real **TTI 2011 Combat Master** archive verified: both `pakchunk99-Mods_TTI2011_CombatMaster_P.pak` and `TTI2011_CombatMaster.bank` are retained. Formerly only the PAK was imported.
- Legacy `Modding.bank` is never silently ignored: import stops with the convert-with-ronbank.exe instruction and leaves no half-imported library entry.
- Single-package undeploy, permanent deletion, verification and share-ZIP all cover every component while preserving shared cores/loaders owned by other mods.
- 一个条目可同时包含 PAK、UE4SS 脚本、RONBANK 加载器/音效库/转换工具和可识别语音组件；逐组件显示，全部到位才算已部署，缺一部分显示部分部署。真实 TTI 包已验证 PAK 与 bank 同时保留。旧式 `Modding.bank` 会整包拒绝并提示先转换，不再静默丢弃。

### 3. Official and bundled UE4SS / 官方与自带 UE4SS

- The official `UE4SS_v4.0.0.zip` is recognized as a prerequisite core and installs `dwmapi.dll` plus the full `ue4ss` runtime. Regular script mods require a working core.
- **Self-contained bundles such as FaceDirector v10** are sanitized: official runtime files go into the entry's own `ue4ss-core`, while custom directories such as `Mods/FaceDirector` stay separate scripts/resources together with the included PAK. Custom files are never mixed into the core.
- On a clean game, Apply installs the bundled runtime owned by that entry, then its script and PAK in one transaction. If a usable core already exists—official standalone, another manager-owned core or a manually configured working loader—it is reused unchanged and the bundled runtime is skipped.
- Other scripts can share a bundle-owned core. Removal or permanent deletion is blocked while dependants remain; after dependants are removed, deleting the bundle cleans its owned core, script and PAK. Old 0.9.0 misclassified layouts are flagged **Re-import required** instead of being deployed.
- 官方核心与整合包自带运行时均受管。FaceDirector 等整合包的官方运行时净化到自己的 `ue4ss-core`，自定义脚本与 PAK 独立保存。干净游戏可一键同轮安装；已有可用核心则复用不覆盖；依赖保护与永久删除覆盖全部自有组件。早期 0.9.0 误收的旧布局会提示重新导入。

### 4. Game health check / 游戏体检

Tools → **Game health check (PAKs, build, logs)… / 游戏体检（PAK、构建、日志）…** is read-only and saves its report to `%LOCALAPPDATA%\ZhijianRON\last-doctor.txt`:

- Records a baseline from `ReadyOrNot.exe` and Steam `appmanifest_1144200.acf` buildid; warns when the game likely updated.
- Scans `ReadyOrNot\Content\Paks` and `Engine\Content\Paks`, reporting same-name PAKs across folders, missing registered PAKs, signed base files, and unmanaged/leftover mod PAKs from other tools or old versions. Large PAK files are not rehashed.
- Verifies registered RONBANK files, UE4SS core files and scripts, allowing managed INI configuration changes.
- Reads up to the last 8 MiB of `Win64\ue4ss\UE4SS.log`: version, timestamp, size, explicit Error/Fatal and Warning lines, and whether enabled script/music identifiers appear. Error matching is literal and is a diagnostic clue, not proof of a broken mod.
- 工具菜单的只读体检会记录游戏构建基线，检查重复/缺失/未托管 PAK、受管 RONBANK 核心脚本完整性，并解析 UE4SS 日志。结果分级显示并保存到本地 `last-doctor.txt`；不保证模组兼容性，也不会自动删除未托管文件。

### 5. Storage care / 存储与清理

- Single and batch permanent deletion: right-click one entry, or Ctrl/Shift-select multiple rows to get the batch menu. Active selected components are transactionally undeployed first while other deployed mods stay intact; owned library folders, unreferenced cache and stale tag/order/profile references are then removed. Core dependencies still needed by unselected scripts block deletion.
- Soft move to recycle folder preserves local copies and metadata. Tools → Empty recycle folder permanently really frees that space. Clear unused cache removes only verified unreferenced blobs.
- Tools → **Per-mod disk usage / 查看逐模组磁盘占用** reports each entry's library size, referenced cache and total; shared digests appear per referencing row but are counted only once in totals. Recycle folder count/size and library total are included. Hard-linked deployments use no extra physical file copy; copy mode may use extra space.
- Single permanent delete was introduced in 0.9.0; transaction-safe batch deletion and usage reporting are final-1.0 capabilities.
- 支持单选与 Ctrl/Shift 多选批量永久删除：先事务化撤回选中活动组件，保留其他部署，再清理库、无引用缓存及标签/排序/方案引用；仍被未选中脚本依赖的核心会阻止。也支持批量移入回收目录、正式清空回收目录、清理缓存和逐模组占用报告。原下载压缩包始终保留。

### 6. Existing mature features / 保留能力

- PAK conflict inspection and load-order tools; profiles, tags, search and batch enable/disable.
- RONBANK loader/bank/tool deployment with per-file SHA-256 in `ronbank.db`; only one dsound.dll loader at a time and banks require a loader.
- Official UE4SS core tracking in `ue4ss.db`; scripts tracked in `scripts.db`; managed INI changes are copied back safely.
- Built-in OGG voice packing with bundled repak 0.2.3 and SHA-256 self-check. 7z/RAR input requires installed 7-Zip.
- Optional Guan Yu death-music integration requires its matching pack and keeping Zhijian open during play.
- 保留 PAK 冲突比较、加载顺序、方案/标签/搜索、RONBANK 与 UE4SS 分账管理、INI 保留、内置 repak 0.2.3 语音打包及可选阵亡音乐。

## Upgrading from 0.9.2 or earlier / 从旧版升级

1. Close the old Zhijian window. Keep the same program folder and adjacent library. The new EXE reads the same `%LOCALAPPDATA%\ZhijianRON` records.
2. If you previously used forced-renaming **List order** for Asteria V10 + V10.1, your mode and deployment remain untouched after upgrading. To use smart original-name overrides, click the top-right List order button to switch back, keep the Update Pack above the base character/voice packs, preview, then Apply once. Zhijian restores original names and writes the newer complete PAKs.
3. Entries that 0.9.0 misimported as pure core are marked re-import required. Delete that undeployed entry and re-import its original archive; old pure-PAK imports can use Restore scripts from archive when appropriate.
4. Back up personal settings and any heavily customized mod configuration before major updates.

## Verification / 验证范围

Final 1.0.0 Chinese and English executables were both compiled from the final sources and passed complete isolated regression suites. The final bilingual acceptance runs additionally included real archives:

- **Official UE4SS runtime**: SHA-256 `251AD0D1381A241750E036F5918CBF2B5D7EC58EBC608CB2DD09D459D0C81E45`; imported, 19-file core deployed, hash-verified and removed. This run also caught and fixed classification of the official `ue4ss\Mods\mods.txt` file.
- **Real FaceDirector v10.0.0 bundle**: recognized as runtime + script + PAK; on a clean isolated game, all **1,086 custom files + 4 official core files** deployed, `verifyScripts` passed, then self-contained deployment was removed cleanly. Existing external or separately managed cores were reused without overwrite in regression cases.
- **Real TTI 2011 Combat Master archive**: retained one PAK and one RONBANK-compatible `.bank` in the same entry.
- **Regression scenarios**: RONBANK loader/banks, official and bundled UE4SS, permanent deletion, transaction rollback and crash recovery, smart overlays and forced renaming, multi-component partial state, batch storage metadata cleanup, and health-check PAK/build/log parsing.
- Real UE4SS log was read for diagnostic validation and the parser located a literal Lua registry error. Tests never launched co-op or verified each mod inside a live match; a clean diagnostic report is not a compatibility guarantee.

最终 1.0.0 中英文版均由最终源码编译，并通过完整隔离回归。最终两版验收均额外使用真实压缩包：官方 UE4SS 运行时（19 个核心文件安装、核验、撤回）、真实 FaceDirector v10.0.0（1,086 个自定义文件 + 4 个官方核心文件在干净隔离游戏内一并部署、核验、撤回）、真实 TTI 包（同一库条目保留 PAK 与 bank）。测试还覆盖事务回滚/崩溃恢复、原名智能覆盖、强制改名、批量存储元数据清理、游戏体检。未进行多人游戏实机联调，体检通过也不等于所有模组兼容。

## Security and limits / 安全与边界

- **The executables are unsigned.** No code-signing certificate is included or claimed. Only download from this repository and only deploy mods from trusted sources.
- UE4SS core (`dwmapi.dll`, `UE4SS.dll`), Lua/DLL scripts and RONBANK's `dsound.dll` execute native or active code inside the game process. Zhijian does not certify third-party code as safe.
- No virus-scanner results are claimed for 1.0.0. The old 0.8.1 English ZIP once had a single Bkav Pro detection (1/68); that historical report does not cover this release. `SHA256SUMS.txt` and the release manifest verify file integrity only.
- Transaction rollback is logical restoration, not forensic secure erasure. It cannot prevent other programs from modifying the same files concurrently. Death music requires keeping Zhijian running; use it only with trusted matching packs.
- Limits: Windows x64 with .NET Framework 4.8; no account or Nexus API key required; UTOC/UCAS containers and arbitrary installers are unsupported; external 7-Zip staging needs default-installed 64-bit 7-Zip; very large encrypted/unsupported PAK indexes may be skipped by conflict inspection.

## License / 许可

Zhijian is an independent utility and is not affiliated with VOID Interactive. Code license is included as `LICENSE.txt`; bundled repak license is `REPAK-LICENSE.txt`. Artwork and animation are separate from the code license.

至简为独立工具，与 VOID Interactive 无关联。程序未签名，也未声称任何杀毒扫描认证；请仅从本仓库获取并只部署可信来源模组。代码许可见包内 `LICENSE.txt`，repak 许可见 `REPAK-LICENSE.txt`；美术与动画不包含在代码许可中。
