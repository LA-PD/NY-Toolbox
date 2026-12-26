# 老闭灯工具箱

老闭灯工具箱（原 NY工具箱 / NY Toolbox）是一个个人专属的 Windows 桌面工具箱：集成 **VODKA / Darner / LarpMoreBetter 更新实时提醒与中文更新日志**、**VODKA / Darner / LarpMoreBetter 历代版本一键安装 / 降级**、**Darner / LarpMoreBetter 运行库一键下载**、**工具箱自身一键更新**、**实用软件下载与检查更新**、**GTA6专区（内置 PortWatch 排行进度、攻略与互动地图、修改器下载与教程、本地存档查找/更换与存档分享）**、**游戏功能**、**实时硬件监控**、**定时关机**、**双模式搜索** 与 **电脑检查优化（13 项）**，支持自动检查新版本、一键安装并重启。

> 自 v1.4.2 起正式更名为「老闭灯工具箱」，GitHub 仓库地址、配置目录与更新资产名保持不变，旧版可直接通过内置更新升级。

## v1.5.13 更新内容

- **新增「LarpMoreBetter 更新提示」板块**（侧边栏 Darner 下方，青色 L 图标，功能与 VODKA / Darner 板块对齐）：
  - **背景**：LarpMoreBetter（简称 LMB）是 GTA6 Xbox Series 版在 Windows 上的原生运行时（官方定位为把自有的主机游戏文件转换为本地 PC 运行时 `larp.exe`），官方发布源为 GTA HUB：`https://git.gtahub.st/larp-more-better/larp-more-better`（GitHub 另有镜像仓）。
  - **实时版本检测**：定时查询官方最新发布（`/api/v1/repos/larp-more-better/larp-more-better/releases/latest`，失败自动回退 `releases?limit=1`，带 ETag 缓存）；按 `release-manifest.json` / `bin\version.json` / 启动器文件版本识别本地版本，对照内置 **10 个官方版本表**（v0.6.0 ～ v0.9.0，全部带官方 SHA-256 与下载地址）并自动获取官方 `SHA256SUMS.txt`（4 分卷 / 3 分卷旧版本也能准确校验）；支持「启动时自动检查」「发现新版本弹窗」「后台定时检查」（每 1 分钟（实时）/ 5 / 15 / 30 分钟 / 1 / 6 小时）、忽略此版本；状态卡显示当前版本 → 最新版本、官方来源与上次检查时间；弹窗附自动翻译为中文的更新日志（可切换中英文原文）。
  - **LarpMoreBetter 目录**：默认自动探测（扫描固定磁盘根目录与一级子目录中名称含 LarpMoreBetter 且包含 `larp-launcher.exe` 的文件夹，多份取版本最高者，回退 `D:\LarpMoreBetter`），「浏览」选择目录后即时检测本地版本。
  - **一键下载最新安装包**：查询最新发布 → 弹窗自选保存位置 → 下载（支持 `.zip` 单包或 `.zip.001 / .002 …` 分卷，分卷依次下载并支持断点续传、失败重试）→ 整包 SHA-256 校验 → 询问是否立即解压安装到当前 LMB 目录的父目录（解压为独立文件夹，如 `D:\LarpMoreBetter-0.9.0`）→ 自动迁移当前 `data\` 存档（只补缺不覆盖已有文件）与 `lmb.toml` 配置 → 询问是否把工具箱的 LMB 目录切换到新目录；右上角「官网下载页」直达官方下载页；卡片底部有「打开发布页」「官网 larp-more-better.com」「下载页」「安装指南」「硬件预设指南」快捷链接。
  - **历史版本 / 降级**：弹窗列出全部 10 个官方版本（发布日期、包大小、分卷数、官方 SHA-256、当前已安装 / 高于当前版本标记、预览版标记），选中即可一键安装 / 降级；新版本解压为独立文件夹与当前版本并存（不覆盖当前版本），自动迁移存档与配置，并询问是否切换工具箱的 LMB 目录；LMB 正在运行时先提示结束进程（`larp-launcher` / `larp` / `larp-znver5`）。
  - **运行库一键下载（可选）**：弹窗列出 5 项组件并自动检测安装状态（✓ 已安装 / 未安装）——NVIDIA DLSS / 帧生成 / Streamline 2.14.16（13 个文件 → `bin\streamline`）、AMD FidelityFX SDK 2.4.0（FSR 超分 / 帧生成，3 个 DLL → `bin\fsr`）、Intel XeSS 3.0.2（3 个 DLL → `bin\xess`）、SDL3 3.4.20 可选手柄支持（`SDL3.dll` → 根目录）、Visual C++ 2015-2022 x64 运行库（微软官方安装包）；全部按官方 / 内置 SHA-256 校验，GitHub 来源自动走加速镜像，支持「全选」「仅选未安装」「全不选」。
  - **搜索索引**新增「LarpMoreBetter 更新提示」「LarpMoreBetter 历史版本 / 降级」「LarpMoreBetter 运行库一键下载」条目；支持 `--page=lmb` 启动参数直达该页；更新弹窗、保存位置弹窗与状态提示均带 LarpMoreBetter 品牌。
- **D 盘 LarpMoreBetter 启动器已更新到最新版 v0.9.0「Moonshot」**（`D:\LarpMoreBetter-0.9.0`，官方安装包 243,009,532 字节，SHA-256 `34c116ac915a5f92837eb8f46fc3e67650c3c96d0df014c5ce8ea36ea7a47516` 校验一致；替换旧的 `D:\LarpMoreBetter-0.7.0-hotfix2`，原 `lmb.toml` 配置与 `data\` 存档共 53 个文件已合并迁移，旧配置另存为 `lmb.toml.0.7.0-hotfix2.bak`、存档备份为 `存档备份-0.7.0-hotfix2.zip`，附中文《使用说明.txt》）。
- 版本号、安装包与说明同步更新至 v1.5.13。

## v1.5.12 更新内容

- **新增「Darner 更新提示」板块**（侧边栏 VODKA 下方，绿色 D 图标，功能与 VODKA 板块对齐）：
  - **背景**：Darner（原 VIctory-NVIDIA）是 GTA6 Xbox Series 构建 v1.0.2.1 的 Windows 兼容启动器；原 GitHub / Codeberg 仓库已被 DMCA 下架，现唯一官方发布源为 GTA HUB：`https://git.gtahub.st/TrustNo1/Darner`。
  - **实时版本检测**：定时查询官方最新发布（`/api/v1/repos/TrustNo1/Darner/releases/latest`，失败自动回退到列表接口 `releases?limit=1`，20 秒超时）；按 `darner.exe` 的 SHA-256 对照内置的 **33 个官方版本表**（v2026.12.03.01 ～ v2026.12.25.01，全部带官方 SHA-256 与下载地址）识别本地版本；支持「启动时自动检查」「发现新版本弹窗」「后台定时检查」（每 1 分钟（实时）/ 5 / 15 / 30 分钟 / 1 / 6 小时）、忽略此版本；状态卡显示当前版本 → 最新版本、官方来源与上次检查时间；「预览更新弹窗」可随时预览中文更新日志。
  - **Darner 目录**：默认 `D:\Darner`（未配置时自动探测），「浏览」选择目录后即时检测本地 `darner.exe` 与版本。
  - **一键下载最新启动器**：自动查询最新发布 → 弹窗自选保存位置（默认 Darner 目录）→ 流式下载（支持断点续传）→ 强制校验官方 SHA-256 → 保存为 `darner.exe`，已存在时询问是否覆盖；完成后可直接打开文件夹。右上角「官网下载地址」直达 GTA HUB 发布页；卡片底部有「打开发布页」「官网 darner.app」「安装指南」「DLSS 5 指南」快捷链接。
  - **历史版本 / 降级**：弹窗列出全部 33 个官方版本（发布日期、大小、官方 SHA-256、当前已安装 / 高于当前版本标记），选中即可一键切换；下载并校验后先把当前 `darner.exe` 备份到 `_backup_darner_<版本>` 再替换，并写入 `.darner-version.txt`（版本 / SHA-256 / 时间）；只替换 `darner.exe`，不修改数据目录、存档与其它文件；Darner 正在运行时先提示结束进程。
  - **运行库一键下载（可选）**：弹窗列出 4 项组件并自动检测安装状态（✓ 已安装 / 未安装）——NVIDIA DLSS / 帧生成 / 光线重建（Streamline 2.14.16，12 个文件，装到 `%LOCALAPPDATA%\darner\nvidia-sdk\Streamline\bin\x64`）、AMD FidelityFX SDK 2.4.0（FSR 3 / 帧生成，装到 `%LOCALAPPDATA%\darner\amd-fidelityfx`）、SDL3 3.4.20 可选手柄支持（`SDL3.dll` 放到 Darner 目录）、Visual C++ 2015-2022 x64 运行库（微软官方安装包）；全部按官方 / 内置 SHA-256 校验，支持「全选」「仅选未安装」「全不选」，VC++ 安装包下载完成后询问是否立即安装。
  - **更新弹窗**：复用 VODKA 更新弹窗（标题 / 大标题 / 来源均显示 Darner），置顶抖一抖提醒，附自动翻译的中文更新日志与中文 / 英文原文切换。
  - **搜索索引**新增「Darner 更新提示」「Darner 运行库一键下载」「Darner 启动器下载」条目；支持 `--page=darner` 启动参数直达该页。
- **D 盘 Darner 启动器（`D:\Darner`）**：已下载官方最新版 v2026.12.25.01（`darner.exe`，38,256,128 字节，官方 SHA-256 `8d4682890b4eab29722c6bb5cee10222394f2304fcde1ff04b975e34741ddc95` 校验一致），并补齐本机运行库（Streamline 2.14.16 含 `nvngx_dlssd.dll`、FidelityFX FSR、SDL3、VC++ 2015-2022），附中文《使用说明.txt》。
- 版本号、安装包与说明同步更新至 v1.5.12。

## v1.5.11 更新内容

- **VODKA 板块新增「历史版本 / 降级」**：
  - 收录 VODKA 历代 **39 个可下载版本**（v0.4.3 ～ v0.9.2，含 v0.9.0-rc.2 / rc.3 / rc.4 三个预览版），来自 GTA HUB 对原 GitHub 仓库、官方 Git 仓库与社区备份仓的只读镜像；每个版本都带官方 `SHA256SUMS.txt` 中的 SHA-256 校验值。
  - 弹窗顶部显示当前已安装版本与目录；列表中标记「当前已安装」「预览版」与「可降级 / 高于当前版本」，选中后显示该版本发布日期、安装包大小与官方 SHA-256 摘要。
  - 点击「一键降级到 vX / 一键升级到 vX」→ 确认后自动下载（支持断点续传）→ 校验 SHA-256 → 解压到临时目录校验关键文件 → 把当前版本文件备份到 `VODKA 目录\_backup_vodka_<当前版本>` → 覆盖替换 → 清理旧版本残留文件 → 写入安装清单并复核版本号；任一步失败自动用备份还原。
  - 替换只涉及程序本体（`vodka.exe`、`vodka-launcher.exe`、`CHANGELOG.md`、`README.md`、`LICENSE`，`licenses` / `linux` / `shader-replace` 目录及运行库脚本）；你的 `mods`、`profiles`、运行库、VISE 与其他文件都不会被修改。若 VODKA 正在运行会先提示结束进程。
- **「下载运行库」改为可选下载**：点击后先弹出「选择要下载的 VODKA 运行库」弹窗，列出全部 10 项组件并自动检测当前 VODKA 目录的安装状态（✓ 已安装 / 未安装），可逐项勾选，也可用「全选」「仅选未安装」「全不选」快捷选择；只下载勾选的组件，已安装且校验通过的文件仍会自动跳过。
- **按钮布局调整**：VODKA 板块首排按钮重排为「下载运行库（可选）」「历史版本 / 降级」「一键下载最新启动器」「预览更新弹窗」。
- 版本号、安装包与说明同步更新至 v1.5.11。

## v1.5.10 更新内容

- **背景**：VODKA 原 GitHub 仓库 `skuza-oss/vodka` 于 2026-12-22 被 DMCA 下架（451），原作者迁至自建 Git `git.vodka.build`；2026-12-24 原作者宣布停止维护，原官网 `vodka.build` 返回 410 下线。最后一个正式版为 **v0.9.2**（2026-12-23 发布）。
- **VODKA 板块更新官网下载地址与国内下载镜像**：
  - **官网下载地址**：`https://git.vodka.build/skuza/vodka/releases/latest`（官方 Git 发布页）；「最近发布」卡片右上角按钮由「打开发布页」改为「官网下载地址」，直接打开该地址。
  - **国内下载镜像**：`https://git.gtahub.st/github/git.vodka.build--skuza--vodka/releases/latest`（GTA HUB 对官方 Git 的只读镜像，约 5 分钟同步一次）；卡片底部新增「国内下载镜像」快捷链接。
  - **备份下载（GTA HUB）**：`https://git.gtahub.st/AlphaJack/vodka_backup/releases/latest`（官方下线后保留的 v0.9.2 完整安装包，SHA-256 与官方 `SHA256SUMS.txt` 一致）；卡片底部新增「备份下载（GTA HUB）」快捷链接。
- **更新检查切换新源**：按「官网 `git.vodka.build` → 国内镜像 GTA HUB → 社区备份」顺序自动回退，状态栏显示本次实际使用的来源（官网 / 国内镜像 / GTA HUB 备份），不再请求已下架的 GitHub 仓库。
- **一键下载最新启动器**：优先读取官网接口，失败自动改走 GTA HUB 备份接口，接口都不可用时回退到内置的 v0.9.2 官方校验值（`8661734d…`）固定下载地址，下载完成仍强制校验 SHA-256。
- 版本号、安装包与说明同步更新至 v1.5.10。

## v1.5.9 更新内容

- **VODKA 板块新增「一键下载运行库」**：一键补齐 VODKA `System → Runtimes / Get Runtimes` 所需的全部 10 项官方运行库组件——D3D12（Direct3D 12 Agility SDK 1.620.2）、DLSS 310.9.16、DLSS Ray Reconstruction、Reflex 2 Frame Warp、DLSS INT8 Accelerator、Streamline 2.14.16、MFG-Unlocker 1.7.3、AMD FidelityFX FSR 2.4.0、Intel XeSS SDK 3.0.2 与 SDL3 3.4.20，解决在 VODKA 内置下载运行库太慢的问题。
- **下载加速**：GitHub 来源自动优先使用 `gh-proxy.com`、`ghfast.top` 加速镜像，失败后回退原始直连；NuGet 的 D3D12 直接下载；4 个组件并发下载并实时显示进度。
- **严格校验与断点补全**：所有组件安装包与文件均按 VODKA 官方清单内置的 SHA-256 校验，不通过会自动丢弃并换源重试；目标目录中已存在且校验通过的文件自动跳过，中途取消或失败后再次点击可继续补全，也可用于修复损坏的运行库文件。
- **保存位置自选**：下载前弹窗让你选择磁盘与保存文件夹，默认定位到当前 VODKA 安装目录（优先使用已配置的 VODKA 目录，其次自动识别正在运行或桌面上的 VODKA 目录）；安装到 VODKA 目录且检测到 VODKA 正在运行时，会先提示退出以避免文件占用。
- **完成提示**：结束后汇总新下载、跳过与失败数量，并可一键打开所在文件夹；若选择了非 VODKA 目录，会提示将 `D3D12`、`dlss`、`dlss-int8`、`streamline`、`mfg`、`fsr`、`xess` 文件夹与 `SDL3.dll` 合并到 VODKA 安装目录。
- **搜索索引**新增「VODKA 运行库一键下载」条目；版本号、安装包与说明同步更新至 v1.5.9。
## v1.5.8 更新内容

- **GTA6专区新增「存档」分区**：
  - **本地存档**：一键扫描本机 GTA6 存档目录，自动识别 VIctory / Darner / VODKA / LARP 等分支（覆盖 LocalAppData、Roaming、Rockstar Games、游戏目录与固定磁盘常见位置），显示存档槽位数量、路径与槽位修改时间，也支持手动添加目录。
  - **更换存档**：选择解压后的存档文件夹后一键替换，自动备份原存档为同目录的 `.backup_日期时间` 文件夹，按 SARC 槽位匹配替换并保留未涉及的槽位，自动跳过根目录 `manifest` 和说明文件；来源与目标相同、游戏/启动器正在运行时会被拦截，替换失败自动还原并提示。
  - **存档分享**：收录 8 条公开社区/论坛存档资源页（LibertyCity 100% / 37% / 62% / 第二章合集 / 序章与第一章合集 / 月榜、3DM 100% 与第三章存档），附中文简介、安装/更换步骤与来源安全提示，支持一键打开资源页与复制链接。
  - **搜索索引**同步加入「GTA6 本地存档查找与更换」与 8 条存档分享资源。
- 版本号、安装包与说明同步更新至 v1.5.8。

## v1.5.7 更新内容

- **修复「一键更新工具箱」点击后退出却仍是旧版本的问题**：
  - 根因：托盘常驻/重复启动会留下多个同路径旧进程，旧更新脚本只等待当前进程退出，替换 exe 时被其他旧进程锁住而失败，失败后脚本静默结束，所以看起来像“点更新直接退出，再打开还是要更新”。
  - **单实例保护**：新版本只允许运行一个主实例，再次打开会直接唤起托盘里已有的窗口，不再堆积多个旧进程。
  - **更新器增强**：替换前自动识别并结束同路径残留实例；支持目录含中文/空格；替换后对目标 exe 做 SHA-256 复核；失败自动还原原版本并带提示重启旧版，不再无声失败。
  - **更新日志**：每次自更新都会写入 `%LOCALAPPDATA%\NYToolbox\update\update.log`，方便定位问题。
- 版本号、安装包与说明同步更新至 v1.5.7。

## v1.5.6 更新内容

- **VODKA 更新弹窗最高优先级提醒**：只要检测到 VODKA 发布新版本，更新弹窗会立刻置顶并强制切换到前台——无论你正在全屏游戏、看视频还是使用其他软件，都会第一时间出现在眼前；同时窗口会像 QQ「抖一抖」一样左右抖动，并闪烁任务栏按钮，弹窗保持在最前直到你处理（前往更新、稍后提醒或忽略此版本）。
- **侧栏布局调整**：「GTA6专区」从侧栏末尾移动到第二排（「VODKA 更新提示」正下方），其余功能入口依次下移；界面更顺手，默认窗口尺寸下不重叠、不遮挡。
- **VODKA 更新日志自动翻译**：发现新版本时同时展示自动翻译的中文更新日志，可一键切换中文译文 / 英文原文。
- **VODKA 一键下载最新启动器**：实时查询原作者最新 Release（GitHub API 不可用时自动改走镜像站接口，仍失败才回退到 v0.7.7 固定版本并校验官方 SHA-256）；下载前弹窗自选保存位置，下载完成后校验 `vodka-win64.zip` 的 SHA-256。
- 版本号、安装包与说明同步更新至 v1.5.6。

## v1.5.5 更新内容

- **新增功能扩展「GTA6专区」**，含三个分区：
  - **排行进度**：内置网页直接打开 `https://portwatch-vi.xyz/#effort-omonkey`，自动定位到「移植竞赛」排行榜查看各启动器适配进度；离开分区、切换到其他分区、最小化或离开页面时立即释放内置浏览器进程，不常驻后台。
  - **GTA6攻略**：整合 11 个中文 / 英文攻略、彩蛋与互动地图资源（游民星空全任务图文、VGTimes 中文全流程、第六颗星 18 彩蛋、第六颗星收集品大全、GTA6 Wiki 进度数据库、VI Mapper、VI Atlas、GTA6 Map、GTA Base、Leonida Interactive Map 游戏内地图 Mod、手机攻略 App 合集），每项附简介、使用说明、来源与安全提示，支持打开页面、复制网址与在线地图。
  - **修改器**：提供 VISE Runner Bundle、Menyoo DX12、Kerosene larp 分支的 GitHub 一键下载（自动匹配最新 Release，失败回退固定版本），以及 3DM 论坛第三方 GTA6 修改器 v1.1.0 的网页入口与安全提示；每项均附安装教程与使用教程。下载前一律弹窗让你选择保存磁盘与文件夹，完成后校验 SHA-256（未提供校验值时会明确提醒自行查毒）并询问是否打开所在文件夹。
- **VODKA 板块新增「一键下载最新启动器」**：自动查询原作者 GitHub 最新 Release 并识别 `vodka-win64.zip`（接口不可用时自动回退到带官方校验值的固定版本），先弹窗自选保存位置，下载完成后进行 SHA-256 校验并提示打开文件夹；原按钮改为「打开发布页」，可随时直达原作者仓库。
- **内置网页按需加载**：WebView2 组件只在首次进入「排行进度」分区时加载，主程序仍为单文件 exe；离开 GTA6 专区后相关 `msedgewebview2` 进程数归零，主界面空闲工作集保持约 1–5MB。
- **搜索索引扩展**：工具箱内容搜索新增「GTA6专区」、11 条攻略与 4 条修改器条目；版本号、安装包与说明同步更新至 v1.5.5。

## v1.5.4 更新内容

- **修复快速缩放/最大化时的界面闪烁与撕裂**：启用整窗离屏合成，缩放布局按约 100Hz 节流并在离屏缓冲内同步提交整帧；拖动缩放期间不再逐像素重建圆角 Region，松手静止 120ms 后恢复圆角。
- **降低内存占用**：启动时只加载当前首页，其余功能页首次点击时再按需创建；全局搜索窗口与本地索引改为首次呼出放大镜时再加载。
- **空闲内存回收**：启动完成、切换页面、关闭搜索、窗口隐藏/最小化以及缩放结束后自动回收临时对象并归还空闲工作集；空闲时任务管理器「内存」约 1.3–1.4MB（工作集约 3.8MB，最低依赖 .NET 运行时基线），待机 CPU 接近 0%。

## v1.5.3 更新内容

- **修复弹窗关闭后边框 bug**：点击区块内选项弹窗（如更新预览弹窗、待办与随记弹窗、下载位置选择、系统提示框等）并关闭后，主窗口不会再退回系统经典标题栏和方形边框，始终保持自定义标题栏与圆角外观。
- **修复原理**：窗口在弹窗关闭或重新激活时会再次收到系统非客户区计算消息，现已统一拦截非客户区重绘，并在恢复焦点时重新应用圆角区域；最大化与还原状态下均可保持正常。

## v1.5.2 更新内容

- **修复窗口最大化 / 还原界面异常**：最大化后功能页面会真正横向铺满整个窗口，不再缩在左上角、右侧留出大片空白；还原后恢复原来的位置与大小，界面比例正常。
- **修复鼠标拖拽缩放拖影**：拖动四边或四角调整窗口大小时，侧栏与内容区会整窗重绘，不再出现旧边框线、竖向条纹或残影；标题栏按钮、卡片、字体与图标同步自适应。
- **去掉多余边框**：移除窗口最外圈的 1px 描边和侧栏右侧分隔线，最大化时干净贴合屏幕工作区，普通窗口仅保留圆角边缘。
- **修复定时关机按钮缺角**：调整状态文字宽度，不再遮挡「开始计时」按钮左边缘。
- **缩放性能优化**：字体按 0.25pt 量化复用，拖动窗口时不再反复创建字体、减少闪烁与占用；保持原有所有功能与窗口状态记忆。

## v1.5.1 更新内容

- **窗口最大化与还原**：标题栏新增最大化 / 还原按钮，双击标题栏空白区域也可切换最大化与还原；最大化时铺满当前屏幕工作区，并记住还原前的位置与大小。
- **鼠标拖动缩放窗口**：把鼠标移到窗口任意边缘或四个角，指针变为缩放箭头后按住拖动即可自由调整窗口大小（最小 1000×700）；也支持从最大化状态直接拖拽边缘还原并调整。
- **界面等比自适应**：标题栏、侧栏与各功能页面会随窗口尺寸等比缩放，文字、按钮、卡片与图标保持清晰对齐；在设置页保存并重载界面后，当前窗口大小与最大化状态保持不变。

## 功能特性

### 更新与下载

- **VODKA 更新提醒**：定时检测 VODKA 新版本，官方更新后自动弹窗——最高优先级置顶并强制前台，像 QQ 抖一抖一样抖动窗口，展示自动翻译为中文的更新日志。
- **VODKA 一键下载最新启动器**：板块内「一键下载最新启动器」自动查询新官方源 `git.vodka.build` 的最新发布（优先匹配 `vodka-win64.zip`）；官网不可达时自动回退 GTA HUB 国内镜像 / 社区备份接口，仍失败则回退内置 v0.9.2 固定地址并校验官方 SHA-256。弹窗自选保存位置后下载并校验 SHA-256；右上角「官网下载地址」直达官网发布页，「国内下载镜像」「备份下载（GTA HUB）」直达镜像与备份。
- **VODKA 运行库可选下载**：弹窗列出 VODKA 官方 10 项运行库组件（D3D12 / DLSS / DLSS RR / LateWarp / DLSS INT8 / Streamline / MFG / FSR / XeSS / SDL3）并自动检测安装状态（✓ 已安装 / 未安装），可逐项勾选（支持「全选」「仅选未安装」「全不选」）；只下载勾选的组件，GitHub 来源自动走加速镜像，全部文件按官方 SHA-256 校验，已存在且校验通过的文件自动跳过，弹窗自选保存位置，默认指向当前 VODKA 目录。
- **VODKA 历史版本 / 降级**：收录 39 个可下载的历代版本（v0.4.3 ～ v0.9.2 及 rc 预览版），标注发布日期、包大小、官方 SHA-256 与当前安装状态；选中后一键降级 / 升级并直接替换原版本，替换前自动把当前版本备份到 `_backup_vodka_<版本>`，失败自动还原，不影响 `mods`、`profiles`、运行库与 VISE。
- **Darner 更新提醒**：定时检测 Darner 新版本（官方源 GTA HUB `git.gtahub.st/TrustNo1/Darner`，接口失败自动回退），官方发布后自动弹窗——置顶并强制前台、抖动窗口、展示自动翻译为中文的更新日志；按 `darner.exe` 的 SHA-256 对照内置 33 个官方版本表识别本地版本。
- **Darner 一键下载最新启动器**：自动查询官方最新发布，弹窗自选保存位置（默认 Darner 目录），下载并强制校验官方 SHA-256 后保存为 `darner.exe`；右上角「官网下载地址」直达发布页，另有官网、安装指南、DLSS 5 指南快捷链接。
- **Darner 运行库可选下载**：4 项组件（DLSS / Streamline 2.14.16、AMD FidelityFX FSR、SDL3 手柄支持、VC++ 2015-2022 x64）自动检测安装状态，可逐项勾选（全选 / 仅选未安装 / 全不选），按官方 SHA-256 校验，DLSS / FSR 装入 `%LOCALAPPDATA%\darner`，SDL3 装入 Darner 目录。
- **Darner 历史版本 / 降级**：收录 33 个官方版本（v2026.12.03.01 ～ v2026.12.25.01），选中后一键切换，替换前自动把当前 `darner.exe` 备份到 `_backup_darner_<版本>` 并写入 `.darner-version.txt`，只替换 `darner.exe`，不动数据目录与存档。
- **LarpMoreBetter 更新提醒**：定时检测 LarpMoreBetter（GTA6 Xbox Series 版 Windows 原生运行时，官方源 GTA HUB `git.gtahub.st/larp-more-better/larp-more-better`）新版本，官方发布后自动弹窗——置顶并强制前台、抖动窗口、展示自动翻译为中文的更新日志；按 `release-manifest.json` / `bin\version.json` / 启动器版本识别本地版本，对照内置 10 个官方版本表。
- **LarpMoreBetter 一键下载最新安装包**：自动查询官方最新发布，下载支持 `.zip` 单包与 `.zip.001…` 分卷（断点续传），整包强制校验官方 SHA-256，可选择立即解压安装并自动迁移存档与 `lmb.toml`；右上角「官网下载页」直达官方下载页，另有发布页、官网、安装指南、硬件预设指南快捷链接。
- **LarpMoreBetter 运行库可选下载**：5 项组件（DLSS / Streamline 2.14.16、AMD FidelityFX SDK 2.4.0、Intel XeSS 3.0.2、SDL3 手柄支持、VC++ 2015-2022 x64）自动检测安装状态，逐项勾选下载并严格校验 SHA-256。
- **LarpMoreBetter 历史版本 / 降级**：收录 10 个官方版本（v0.6.0 ～ v0.9.0），选中后一键安装 / 降级为独立文件夹与当前版本并存，自动迁移存档与配置并可一键切换工具箱 LMB 目录。- **自身版本更新**：左下角实时显示更新状态，点击即可检查更新；发现新版本自动弹窗展示更新内容，支持一键安装并重启并校验 SHA-256。
- **下载位置自选**：工具箱内所有下载都会先弹窗让你选择保存到哪个磁盘与文件夹，并显示剩余空间；自动记住上次位置，取消则不会下载或创建文件。

### GTA6专区

- **排行进度**：内置网页打开 PortWatch（`https://portwatch-vi.xyz/#effort-omonkey`），进入后自动滚动到「移植竞赛」排行榜；可点「刷新」重新加载，或点「浏览器打开」用系统浏览器打开。内置网页仅在当前分区可见时运行。
- **GTA6攻略**：11 条攻略 / 彩蛋 / 互动地图 / 工具资源，全部附中文简介、使用说明与来源安全提示，可一键「打开页面」「复制网址」「在线地图」。
- **修改器**：
  - `VISE Runner Bundle`：GitHub 开源，自动获取最新 Release，一键下载；
  - `Menyoo DX12`：GitHub 开源，自动获取最新 Release，一键下载；
  - `Kerosene`（ACDevkit 开源 Mod 框架 larp 分支）：自动获取最新 Release，一键下载；
  - `GTA6 修改器 v1.1.0`（3DM 论坛第三方测试版）：仅提供帖子入口、安装/使用教程与安全提示，不代下网盘文件。
- **存档**：
  - **本地存档**：一键扫描并识别本机存档目录，显示路径、槽位数量与修改时间，支持手动添加、打开目录与复制路径。
  - **更换存档**：自动备份原存档后按 SARC 槽位替换，保留未涉及槽位并跳过根目录 manifest / 说明文件；失败自动还原。
  - **存档分享**：8 条公开社区/论坛存档资源页（含中文 3DM 页面），每项附简介、安装/更换步骤与安全提示，可一键打开资源页或复制链接。
- 所有修改器均标注来源与版权提醒，仅建议用于单机模式；第三方文件请自行查毒并备份存档。

### 实用软件

集中提供 15 款软件的用途说明、使用手册、检查更新与一键下载：图吧工具箱、微软电脑管家、网易 UU 远程、卡巴斯基、Radmin VPN（联机专用）、Steam、Geek Uninstaller、Bandizip、Listen1、EarTrumpet、RustDesk、Ollama、7-Zip、DirectX 修复工具、VODKA。能直接部署的提供一键下载，其余跳转官方网站。

### 游戏功能

- **GTA6 Mod 网站**（免费、免登录、英文站点已翻译中文简介）：LibertyCity GTA 6 专区、GTA 6 Mods World、GTA 6 Modify、Mods-GTA6 社区。
- **单机游戏下载站**：机地游戏、3DM 游戏网、游侠网下载站、Steam、GOG、itch.io、Game Jolt。
- 第三方站点均标注广告、捆绑与版权安全提示，Mod 请先查毒并仅用于单机模式。

### 硬件监控

- CPU 使用率、CPU 温度、内存占用、GPU 型号、GPU 使用率、GPU 温度、显存占用与显存总量。
- 0.4 秒低延迟采样，只在打开该页面时运行，离开页面或最小化即释放 `nvidia-smi` 子进程与 WMI 查询线程。

### 效率工具

- **定时关机**：可设置小时 / 分钟 / 秒，支持关机、重启与锁定；支持关机前多分钟提醒与关机瞬间弹窗提示，可随时取消。
- **搜索**：标题栏放大镜或 `Ctrl+Alt+N` 呼出，可选「本电脑文件」与「工具箱内容」两种模式（工具箱内容已覆盖 GTA6专区及其攻略、修改器、存档与存档分享条目，以及 Darner / LarpMoreBetter 更新提示、历史版本、运行库与启动器下载）；待办与随记在「设置 → 待办随记」中管理。
- **设置**：主题配色（紫色、海蓝、翠绿、橙色、玫红等）、日夜模式（深色 / 浅色 / 跟随系统）、托盘行为、全局快捷键、下载目录记忆、记忆守护等，保存后即时应用并自动重载界面。

### 电脑检查与优化（13 项）

储存清理、内存清理、电源管理、着色器缓存清理、内存限制、虚拟内存设置、网络优化、系统优化、启动项管理、硬件信息、网速测速、运行库修复、应用卸载。

### 其他

- **系统托盘**：关闭窗口可最小化到托盘，可在托盘或设置中恢复。
- **安装包**：支持桌面快捷方式、开始菜单快捷方式与一键卸载，安装到当前用户目录，无需管理员权限；会自动清理旧版「NY工具箱」快捷方式。
- **全中文界面**：配置保存在 `%APPDATA%\PersonalToolbox`。

## 下载

前往 [Releases](https://github.com/LA-PD/NY-Toolbox/releases/latest) 下载最新版本：

- **老闭灯工具箱安装包.exe**（Release 资产名 `NYToolbox-Setup.exe`）：推荐安装包，用户目录安装，带快捷方式与卸载项。
- **老闭灯工具箱.exe**（Release 资产名 `NYToolbox.exe`）：绿色版，直接运行即可。
- **NYToolbox.exe.sha256**：主程序 SHA-256 校验文件。

## 安装与卸载

1. 下载并运行 `老闭灯工具箱安装包.exe`。
2. 点击「一键安装」，程序会安装到 `%LOCALAPPDATA%\Programs\老闭灯工具箱`。
3. 安装完成后可勾选「安装完成后启动」，或通过桌面 / 开始菜单的「老闭灯工具箱」快捷方式启动。
4. 卸载：在 Windows「设置 → 应用」中找到「老闭灯工具箱」卸载，或运行安装目录下的 `老闭灯工具箱.exe --uninstall`。个人配置与翻译缓存会保留。

## 自动更新怎么工作

- 工具箱启动时以及运行期间定时检查本仓库最新 Release（优先读取 https://github.com/LA-PD/NY-Toolbox/releases.atom ，失败时回退 GitHub API）。
- 发现版本更高时，自动弹窗展示版本号、发布日期与中文更新说明；左下角更新卡片同步高亮为「发现新版本」。
- 点击「立即安装并重启」后，先弹窗让你选择更新包保存到哪个磁盘/文件夹，再下载 Release 中的 `NYToolbox.exe` 并校验 SHA-256。
- 校验通过后，由更新器等待当前进程退出并自动结束同路径残留实例，替换程序、复核新文件 SHA-256 并自动启动新版本（支持更新包保存在其他磁盘）；替换失败会还原旧版本并弹窗提示原因，同时记录到 `%LOCALAPPDATA%\NYToolbox\update\update.log`。
- 程序采用单实例运行：关闭窗口到托盘后再次双击快捷方式只会唤起已有窗口，不会在多开状态下把 exe 锁住。

## 相关链接

- 本项目 Releases：https://github.com/LA-PD/NY-Toolbox/releases/latest
- VODKA 官网下载地址：https://git.vodka.build/skuza/vodka/releases/latest
- VODKA 国内下载镜像（GTA HUB）：https://git.gtahub.st/github/git.vodka.build--skuza--vodka/releases/latest
- VODKA 备份下载（GTA HUB，最后正式版 v0.9.2）：https://git.gtahub.st/AlphaJack/vodka_backup/releases/latest
- Darner 官方发布页（GTA HUB，唯一官方源）：https://git.gtahub.st/TrustNo1/Darner/releases
- Darner 官网：https://darner.app/zh/
- Darner 安装指南：https://darner.app/zh/install/
- Darner DLSS 5 指南：https://darner.app/zh/dlss-5/
- LarpMoreBetter 官方发布页（GTA HUB）：https://git.gtahub.st/larp-more-better/larp-more-better/releases
- LarpMoreBetter 官网：https://larp-more-better.com/
- LarpMoreBetter 下载页：https://larp-more-better.com/downloads.html
- LarpMoreBetter 安装指南：https://larp-more-better.com/guides/larp-more-better-download/
- LarpMoreBetter 硬件预设指南：https://larp-more-better.com/guides/f10-settings-and-hardware-presets/
- PortWatch 启动器排行：https://portwatch-vi.xyz/#effort-omonkey
- VISE：https://github.com/letilav0/VISE
- Menyoo DX12：https://github.com/joeplenty/menyoo-dx12
- Kerosene：https://github.com/ACDevkit/Kerosene
- 图吧工具箱官网：https://www.tbtool.cn/download/
- 微软电脑管家：https://pcmanager.microsoft.com/zh-cn
- 网易 UU 远程：https://uuyc.163.com/download/
- 卡巴斯基：https://www.kaspersky.com.cn/
- Radmin VPN：https://www.radmin-vpn.com/
- 机地游戏：https://www.jidiyouxi.com/

## 发布新版本（维护者）

1. 修改 `Program.cs` / `app.manifest` / `Installer.cs` 中的版本号并重新编译 `老闭灯工具箱.exe` 与 `老闭灯工具箱安装包.exe`。
2. 重新生成 `NYToolbox.exe.sha256`（Release 资产）。
3. 在 GitHub 创建新标签的 Release（例如 `v1.5.8`），上传 `NYToolbox.exe`、`NYToolbox.exe.sha256`、`NYToolbox-Setup.exe`。
4. 已安装的工具箱会在下次启动或定时检查时识别到新版本并提示更新。

## 说明

- 仅支持 Windows。
- VODKA 更新提醒依赖你本地的 VODKA 安装目录与官方更新源（官网 `git.vodka.build`，国内镜像为 GTA HUB）；「一键下载最新启动器」下载的是官方压缩包，解压覆盖或按官方说明使用。VODKA 已于 2026-12-24 停止维护，最后正式版为 v0.9.2，GTA HUB 社区备份包 SHA-256 与官方 `SHA256SUMS.txt` 一致。「历史版本 / 降级」的 39 个可下载版本同样来自 GTA HUB 镜像（对原 GitHub 仓库、官方 Git 与社区备份仓的只读镜像），下载后强制按官方 SHA-256 校验。
- Darner 更新提醒依赖官方发布源 GTA HUB（`git.gtahub.st/TrustNo1/Darner`，原 GitHub / Codeberg 仓库已被 DMCA 下架）；「历史版本 / 降级」的 33 个版本与「一键下载最新启动器」都按内置的官方 SHA-256 强制校验。Darner 不是独立游戏，只针对你自有的 GTA VI Xbox Series 零售构建 v1.0.2.1（`game_scarlett_master.exe`、`data\ttdb\graphics\ttdb_graphics.ttpf`）运行：把 `darner.exe` 复制到 `game_scarlett_master.exe` 所在目录双击，或设置环境变量 `DARNER_GAME_DIR`；首次启动会弹 UAC 把 NVIDIA 着色器堆提到 2048 MiB。DLSS 5 的 `nvngx_dlssnr.dll` 自 v2026.12.17.01 起不再内置，需从官方 Fluxer 频道（https://fluxer.gg/tvbi7U5D）手动下载后放到游戏目录的 `darner.exe` 旁。
- LarpMoreBetter（LMB）是 GTA6 Xbox Series 版在 Windows 上的原生运行时，官方发布源为 GTA HUB（`git.gtahub.st/larp-more-better/larp-more-better`，同时有 GitHub 镜像 `github.com/larp-more-better/larp-more-better`）；需自备正版 Xbox Series 版 GTA6 的游戏文件（在启动器「Source folder」选择游戏目录后点「Prepare to Play」完成 Native Setup）。「历史版本 / 降级」的 10 个版本与「一键下载最新安装包」都按官方 SHA-256 强制校验，分卷包校验的是拼接后的整包哈希。运行期缓存位于 `%LOCALAPPDATA%\larp-more-better\` 下（旧版 `cache-v07` 缓存约 8.6GB，升级后确认新版可正常运行即可手动删除旧缓存）。
- GTA6专区「排行进度」内置网页依赖系统 WebView2 Runtime（Windows 11 通常自带；Windows 10 如缺少请先安装微软 Edge WebView2 Runtime）。该组件只在进入排行进度分区时加载，不常驻后台。
- GTA6 攻略、修改器、存档分享与 PortWatch 均为第三方资源，本站不托管任何文件；修改器仅建议用于单机模式，请自行查毒、备份存档并遵守原作者许可协议；更换存档前工具箱会自动备份原存档。
- 微软电脑管家通过 Microsoft Store 安装。
- 硬件监控中的 CPU 温度与 GPU 数据受硬件和驱动影响：非 NVIDIA 显卡会显示 GPU 监控不可用，部分主板可能无法读取 CPU 温度。
- 游戏功能中的 Mod 网站与单机游戏下载站均为第三方站点，本站不托管任何文件，请注意广告、捆绑软件与版权风险。
- 本仓库仅用于个人工具箱发布与自动更新，请勿用于商业用途。
