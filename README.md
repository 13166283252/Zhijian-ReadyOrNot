# Zhijian · 至简 — Ready or Not Mod Manager

**Windows x64 · .NET Framework 4.8 · v0.9.2**

| Language / 语言 | Single file / 单文件 | With documentation and licenses / 含说明与许可 | Source / 源码 |
|---|---|---|---|
| English | [Download EXE](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v0.9.2/ZhijianRON-0.9.2-EN.exe) | [English ZIP](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v0.9.2/Zhijian-ReadyOrNot-0.9.2-EN.zip) | [Source ZIP](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v0.9.2/Zhijian-0.9.2-EN-Source.zip) |
| 简体中文 | [下载 EXE](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v0.9.2/ZhijianRON-0.9.2-CN.exe) | [中文 ZIP](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v0.9.2/Zhijian-ReadyOrNot-0.9.2-CN.zip) | [源码 ZIP](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v0.9.2/Zhijian-0.9.2-CN-Source.zip) |

Manage PAK and UE4SS mods, install the official UE4SS core, and import self-contained mods that bundle UE4SS with their own scripts and PAK. Compare conflicting assets, adjust load order and switch profiles. Import loose OGG voice packs, RONBANK native sound-bank loaders, and FMOD `.bank` packs. Permanently delete mods and reclaim library and cache space with safe undeploy. Download one EXE to a writable folder outside the game. When upgrading, close the previous version and keep the same folder. Verify the game and library paths before deploying.

管理 PAK 和 UE4SS 模组，可直接安装官方 UE4SS 前置核心，也能正确导入自带 UE4SS、脚本和 PAK 的整合包。比较冲突资源、调整加载顺序并切换方案；支持内置语音打包、RONBANK 原生音效库加载器及 FMOD `.bank` 音效包，也可以安全卸载后从硬盘彻底删除模组并回收库与缓存空间。任选一个语言的 EXE，放在游戏目录外可写的文件夹中。升级时先关闭旧版，沿用原文件夹，部署前核对游戏和模组库路径。

## 0.9.2 · Smart original-name PAK overrides / 原名智能覆盖，稳定安装升级包

This is the first milestone of the next maturity pass: base packs and Update Packs now work together without forcing experimental renaming. The previous workaround made Asteria V10 + V10.1 require list-priority mode and renamed every deployed PAK. The normal **Original names** mode now understands same-target overrides directly.

- With different selected mods contributing the same target filename, list order decides the winner, top first. Zhijian writes **only the highest-priority package's complete PAK**, under its original name; lower copies become shadow entries and are not written separately. Contents are never merged or patched byte-by-byte.
- A base mod whose files are supplied by a higher Update Pack still shows **Deployed**, and its subtitle explains how many files are provided by higher priority and which mod supplies them. Moving or unchecking a row marks the affected entries pending, and the preview plus conflict scanner explain the takeover and each shadowed copy before you apply.
- Reordering or changing the selected set marks winners pending. Applying writes the new winner's files over the old managed copies, removes files that are no longer needed, and updates ownership in the same verified deployment flow. Unchecking an Update Pack or moving it below the base switches those targets back to the base files. Permanently deleting an active Update Pack also restores the other selected base mods automatically before its library and cache are deleted.
- Forced renaming (**List order**) is still available when two complete same-name PAKs really must both load. Switching modes changes deployed names and requires applying again. All existing safety checks remain: duplicate target names inside the same mod, modified managed files and untracked external targets are blocked; SHA-256 verification, rollback and verified removal are unchanged.
- Already on 0.9.1 and using forced renaming for Asteria? Your saved mode and current deployment are preserved. Close 0.9.1, open 0.9.2, then click the top-right **List order ↑ / 列表优先 ↑** button to switch to original-name smart overrides. Keep `V10.1 Update Pack` above `Char V10` and `VoiceJP V10` among the selected Asteria packages, check Preview, then Apply. Zhijian will switch the generated names back to original names and write the newer whole PAKs. You can also stay in forced-renaming mode; the new behavior applies to Original names mode.
- Verification: both editions passed the full isolated suites with the new `SMART OVERLAY PASS` scenario. It covers top-wins resolution, actual ledger ownership, original deployed names and updated contents, per-row covered-file explanations, pending states after reorder, switching winners back when reordered, disabling an Update Pack and removing its unique file, automatic base restoration after permanently deleting the active update, conflict-scan messages, and cleanup. Existing RONBANK, UE4SS core, bundled FaceDirector, permanent deletion and ranked-mode tests also passed. Only generated fixtures were used; the real user library and deployment were not changed during the build.

这是下一阶段成熟度升级的第一项：基础包与 Update Pack 现在可以直接配合，不必再被迫改名。0.9.1 中 Asteria V10 + V10.1 只能借助“列表优先”实验模式，所有 PAK 都要改名；0.9.2 的普通 **原名模式** 已经能直接理解同名目标的覆盖关系。

- 不同已勾选模组贡献相同目标文件名时，按列表从上到下决定优先级，只写入 **最高优先包的完整 PAK**，并保持原始文件名；下方副本记录为被覆盖项，不重复写入。至简不会把两个包的内容逐字节合并或打补丁。
- 某个基础包的文件由更高优先级的更新包提供时，它仍显示绿色 **“已部署”**，副标题会说明有几项由更高优先级提供、具体由哪个包提供。移动或取消勾选后，受影响条目显示待同步；预览和冲突检测会在应用前逐项说明接管关系与不单独加载的副本。
- 调整顺序或勾选组合后重新应用，会以校验过的部署流程写入新胜者、删除不再需要的旧文件并更新归属。取消勾选更新包，或把它移到基础包下方，再次应用就会自动换回基础包文件。永久删除正在生效的更新包时，会先自动恢复其他已勾选基础包，再删除更新包的库目录与缓存。
- 如果确实需要两个完整的同名 PAK 同时加载，仍可切换到强制改名的 **列表优先** 模式。切换模式会改变已部署文件名，需要重新应用。原有安全规则不变：同一模组内部重名、已托管文件被修改、未托管的外部同名目标仍会阻止；SHA-256 校验、回滚和核验撤回仍照常生效。
- 已经在 0.9.1 用“列表优先”部署 Asteria 的用户：保存的模式和当前部署不会被升级自动改动。关闭 0.9.1，打开 0.9.2，点击右上角 **“列表优先 ↑”** 切回原名智能覆盖；确保在当前 Asteria 候选中 `V10.1 Update Pack` 排在 `Char V10`、`VoiceJP V10` 上方，先看预览再点应用。至简会把生成的改名文件换回原始文件名，并写入新版完整 PAK。也可以继续使用强制改名模式；新逻辑只作用于原名模式。
- 验证：中英文版均通过完整隔离回归，新增 `SMART OVERLAY PASS`，覆盖顶部优先解析、实际清单归属、原名部署与更新内容、逐行覆盖说明、重排后的待同步状态、改回基础优先时胜者与文件切换、取消更新及撤回独有文件、永久删除生效更新时自动恢复基础版、冲突检测说明与清理。原有 RONBANK、UE4SS 核心、FaceDirector 整合包、永久删除及列表优先回归也全部通过。只使用生成样本，构建过程未改动真实模组库或当前部署。

## 0.9.1 · Bundled UE4SS mods correctly recognized / 自带 UE4SS 的整合包识别修复

Version 0.9.0 added UE4SS core installation, but its classifier mistook an archive that bundles the core together with custom mods for a pure core package. This mainly affected FaceDirector v10, whose archive contains `dwmapi.dll`, `ue4ss`, `Mods/FaceDirector`, and its own PAK.

- 0.9.2 distinguishes the bundled runtime from custom script folders. Fresh import now stores FaceDirector under the normal `ue4ss/Mods/FaceDirector` library layout together with `pakchunk99-FaceDirectorV9_175_P.pak`; the bundled `dwmapi.dll` / `UE4SS.dll` are not misclassified as the mod itself.
- If a usable UE4SS is already installed (including the loader supplied by Zhijian's death-music integration or a manually managed official install), the bundled loader is ignored and the existing files are left untouched. The script and its PAK are deployed normally.
- If no core is installed, the bundled script still reports the missing prerequisite rather than overwriting anything. Import the official `UE4SS_v4.0.0.zip` separately as the prerequisite core, then deploy it together with FaceDirector. This release does not silently install a bundled core over an unknown existing loader.
- Entries already imported by 0.9.0 into the wrong layout are detected and shown as **“Re-import required / 需重新导入”**. They are not deployed as a huge fake core. Permanently delete that old, undeployed entry, then import the original FaceDirector archive again with 0.9.2.
- Verification: the real FaceDirector v10.0.0 archive was imported in an isolated library and classified as a normal UE4SS mod plus one PAK; its 1,086 FaceDirector files were preserved under `Mods/FaceDirector`. Tests also covered a clean game with separately installed core, reuse of an existing core without overwriting it, and blocking legacy misimports. Both Chinese and English regression suites passed. The real user library was not modified during the build.

0.9.0 新增了 UE4SS 前置核心安装，但会把“UE4SS 核心 + 自定义模组”的整合包误判成纯核心包，主要受影响的是 FaceDirector v10：它的压缩包同时包含 `dwmapi.dll`、`ue4ss`、`Mods/FaceDirector` 和自己的 PAK。

- 0.9.2 会区分自带运行时和真正的自定义脚本目录。重新导入后，FaceDirector 会按普通 UE4SS 模组保存到库内 `ue4ss/Mods/FaceDirector`，同时保留 `pakchunk99-FaceDirectorV9_175_P.pak`；不再把整包误当成一个核心条目。
- 如果游戏里已经有可用的 UE4SS（包括至简阵亡音乐功能装好的加载器，或手工安装的官方版本），会直接复用且不改动现有 `dwmapi.dll`、设置或脚本运行环境，只部署 FaceDirector 脚本和 PAK。
- 如果游戏里没有核心，仍会明确提示缺少 UE4SS 前置；请单独导入官方 `UE4SS_v4.0.0.zip` 作为前置核心，再与 FaceDirector 一起部署。本版不会用整合包里的核心去覆盖来源不明的现有加载器。
- 0.9.0 已经误收进错误目录的旧条目会被标记为 **“需重新导入”**，不能作为纯核心部署。请右键永久删除该未部署的旧条目，然后用 0.9.2 重新导入原始 FaceDirector 压缩包。
- 验证：真实 FaceDirector v10.0.0 压缩包已在隔离库中成功导入为普通 UE4SS 模组加一个 PAK，`Mods/FaceDirector` 下的 1,086 个文件完整保留；同时测试了无核心时阻止部署、独立安装官方核心后组合部署、复用已有外部核心且不覆盖文件，以及旧版误收条目的阻止与重新导入提示。中英文完整回归均通过；构建过程未改动真实用户模组库。

## Also in 0.9.2 · Permanent deletion and storage cleanup / 保留的硬盘彻底删除与存储清理

Inspired by the smoother storage-care workflow of Zhijian for Helldivers 2, this release adds real delete-from-disk operations to the Ready or Not manager:

- Right-click a mod and choose **“Permanently delete this mod (uninstall and remove from disk)…” / “永久删除此 MOD（从硬盘彻底删除）…”**. If it is deployed, Zhijian first safely undeploys only the files it installed for that mod, then permanently removes the entire library folder, its unreferenced game-drive cache, and stale tag/order/profile entries. It covers PAK, UE4SS scripts, RONBANK loaders/banks, the UE4SS prerequisite core, death-music packs, and tools.
- A protected prerequisite is not ripped out underneath dependants: deleting the UE4SS core while other deployed scripts still require it is blocked, and the library and game files remain untouched.
- **“Move to recycle folder (keep local copy)…” / “移到回收目录（保留本地副本）…”** is the softer two-step option. It moves only the library copy to the manager's `Removed` folder so it can be restored manually. **Tools → “Empty recycle folder permanently…” / “清空回收目录（永久删除）…”** then really frees that space. **Tools → Clear unused cache** remains available for unreferenced cache blobs.
- Permanent deletion is explicit and confirmed with **No as the default**. It bypasses the Windows Recycle Bin and cannot be undone by Zhijian. The original downloaded archive is never deleted. Only a direct child of the current library is accepted; junction/reparse paths and unsafe targets are rejected, and the folder is first renamed to a same-volume holding name before recursive removal so a failed move never leaves a half-claimed mod entry.
- Verification: both editions compiled and passed the full isolated regression suites with a new `PERMANENT DELETE PASS` scenario. Tests cover undeployed deletion, deployed PAK removal plus cache and metadata cleanup, keeping the original archive, deleting an active script without touching its core, blocking deletion of a core still in use, deleting the core afterwards, and emptying the recycle folder. All deletion tests used generated fixtures in a sandbox; no real user mod or game file was deleted.

这一版参考了绝地潜兵2至简更顺手的存储维护体验，为严阵以待管理器加入真正的硬盘删除能力：

- 右键任意模组选择 **“永久删除此 MOD（从硬盘彻底删除）…”**。如果它已部署，至简会先只撤回自己为该模组安装到游戏里的文件，然后永久删除模组库中的整个文件夹、它对应的非引用游戏盘缓存，以及残留的标签、排序、方案引用。PAK、UE4SS 脚本、RONBANK 加载器与音效库、UE4SS 前置核心、阵亡音乐包和工具条目都适用。
- 不会拆掉别的模组还依赖的前置：仍有已部署脚本使用 UE4SS 核心时，删除核心会被阻止，库内和游戏文件都保持原样。
- **“移到回收目录（保留本地副本）…”** 是温和的两步方案：只把库内副本移动到管理器旁的 `Removed` 文件夹，可手动恢复。确认不再需要后，在 **工具 → “清空回收目录（永久删除）…”** 真正释放空间；**工具 → 清理未部署的缓存** 仍可单独清理未引用缓存。
- 永久删除必须在明确的警告对话框中确认，默认选项为 **否**。它不经过 Windows 回收站，至简也无法撤销；**原下载压缩包永远不会被自动删除**。删除目标只能是当前模组库的直接子条目，含链接/联接的路径和不安全目标会被拒绝；删除前先把目录原子改名到同卷暂存名，避免失败时留下半删除的条目。
- 验证：中英文版均通过完整隔离回归测试，新增 `PERMANENT DELETE PASS`：覆盖未部署条目直接删除、已部署 PAK 的卸载加缓存与元数据清理、原压缩包保留、删除运行中的脚本而不影响核心、仍有脚本时阻止删除核心、随后删除核心、清空回收目录。所有删除测试只使用沙箱内生成的测试样本，没有删除任何真实用户模组或游戏文件。

## Retained from 0.8.7 · UE4SS prerequisite core / UE4SS 前置核心

- The official `UE4SS_v4.0.0.zip` is now recognized as a **UE4SS prerequisite core**, not rejected as an unknown mod. It is stored in the library and appears with a clear “UE4SS prerequisite core · dwmapi.dll + ue4ss → Win64” description.
- Enable the core and the script mods together, close the game, then click Deploy. Zhijian installs `dwmapi.dll` directly into `ReadyOrNot\Binaries\Win64` and the complete `ue4ss` directory (`UE4SS.dll`, `UE4SS-settings.ini`, `UE4SS_SDK_Backends`, built-in mods and support files) beneath Win64. Script deployment is allowed in that same run because the core is installed first.
- A script mod remains blocked when no core is installed or planned. Existing untracked `dwmapi.dll` / `ue4ss` files are never overwritten. The core is tracked separately in `ue4ss.db` with per-file SHA-256 values, verified removal and rollback. It cannot be removed while managed UE4SS scripts remain enabled.
- Verification: both editions passed the full isolated regression suites. The actual official UE4SS 4.0.0 archive (SHA-256 `251AD0D1381A241750E036F5918CBF2B5D7EC58EBC608CB2DD09D459D0C81E45`, 19 files) was imported, installed, hash-verified and removed in the sandbox; tests also covered combined core + script deployment, blocked core removal, and external-file protection. No in-game load test was performed.

- 官方 `UE4SS_v4.0.0.zip` 现在会被识别为 **UE4SS 前置核心**，不再当成陌生模组拒绝。核心保存在独立模组库中，列表会明确显示“UE4SS 前置核心 · dwmapi.dll + ue4ss → Win64”。
- 同时勾选核心和脚本模组，关闭游戏后点击“应用部署”。至简会把 `dwmapi.dll` 直接安装到 `ReadyOrNot\Binaries\Win64`，并把完整的 `ue4ss` 目录（`UE4SS.dll`、`UE4SS-settings.ini`、`UE4SS_SDK_Backends`、内置模组及支持文件）装到 Win64 下。核心会先安装，因此同一轮部署允许脚本通过前置检查。
- 未安装且未勾选核心时，脚本模组仍会被阻止。已有但未由至简托管的 `dwmapi.dll` / `ue4ss` 文件不会被覆盖。核心使用独立的 `ue4ss.db` 逐文件记录 SHA-256，支持核验、回滚和卸载；仍有已部署的 UE4SS 脚本时不能撤回核心。
- 验证：中英文版均通过完整隔离回归测试。真实官方 UE4SS 4.0.0 压缩包（SHA-256 `251AD0D1381A241750E036F5918CBF2B5D7EC58EBC608CB2DD09D459D0C81E45`，19 个文件）已在沙箱中完成导入、安装、逐一核验与卸载；同时测试了核心与脚本同轮部署、阻止卸载核心及外部文件保护。未进行游戏内实机加载测试。

## Also in 0.9.2 · Previous features retained / 保留的已有能力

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

The right-click menu is rebuilt for the selected entry before it opens. **试听阵亡音乐 / Preview death music** appears only on death music packs. **运行 RONBANK 转换器 / Run RONBANK converter** appears only when that entry actually contains `ronbank\ronbank.exe`. Script restore and script-folder actions appear only where applicable, and Uninstall is hidden for converter-only tools. The menu's WPF template and theme brushes are prepared before opening; this styling fix from 0.8.6 is retained.

右键菜单会在打开前按所选条目重新生成。**试听阵亡音乐**只在阵亡音乐包上出现；**运行 RONBANK 转换器**只在条目确实含 `ronbank\ronbank.exe` 时出现。脚本相关操作仅在适用时显示，仅含转换工具时不再显示“卸载”。菜单会在打开前准备好 WPF 模板和主题画刷，并保留 0.8.6 的样式修复。

### Still included / 原有能力

PAK, UE4SS Lua/DLL and mixed packages; conflict inspection and load-order tools; profiles and tags; hard-link/cache storage controls; built-in OGG voice packing with bundled repak 0.2.3 and SHA-256 self-check. 7z and RAR imports require 7-Zip installed. Death-music integration requires its matching pack and keeping Zhijian running during play.

保留 PAK、UE4SS Lua/DLL 与混合包管理、冲突检查、加载顺序、方案与标签、硬链接/缓存存储控制，以及带 SHA-256 自检的内置 repak 0.2.3 语音打包。7z/RAR 导入需安装 7-Zip；阵亡音乐需配套音乐包并在游玩时保持至简运行。

### Verification / 验证范围

The real `ronbank.exe` Converter package was imported as a non-deployed tool in a test library. The official RONBANK loader/bank distribution was not available during this build; native loader and bank deployment paths were verified with isolated test fixtures, not an in-game load test.

真实的 `ronbank.exe` Converter 包已在测试库中作为非部署工具成功导入。构建时没有官方 RONBANK 加载器/音效库发行包，因此原生加载器与音效库部署路径使用隔离测试样本验证，尚未进行游戏内实机加载测试。

## Security / 安全说明

The manager is unsigned. Only deploy trusted mods. The UE4SS core (`dwmapi.dll`, `UE4SS.dll`), UE4SS scripts and RONBANK's `dsound.dll` run native or active code with the game; installing this manager does not certify a mod as safe. The English 0.8.1 ZIP previously had a single Bkav Pro detection (1/68); that report does not cover 0.9.2, and no scanner results are claimed for this release. [SHA256SUMS.txt](https://github.com/13166283252/Zhijian-ReadyOrNot/releases/download/v0.9.2/SHA256SUMS.txt) verifies file integrity only.

管理器未签名，请仅安装可信模组。UE4SS 前置核心（`dwmapi.dll`、`UE4SS.dll`）、UE4SS 脚本及 RONBANK 的 `dsound.dll` 会随游戏运行原生或可执行代码，至简不能替第三方模组的安全背书。旧版英文 0.8.1 压缩包曾有一个 Bkav Pro 检出（1/68），该报告不涵盖 0.9.2，本次也未声称任何扫描结果。校验文件仅用于核对文件完整性。
