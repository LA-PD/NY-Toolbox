# NY工具箱

NY工具箱（NY Toolbox）是一个个人专属的 Windows 桌面工具箱：深色 + 紫色视觉风格，集成 **VODKA 更新实时提醒 / 中文更新日志**、**扩展应用下载**、**定时关机**、**一键搜索**、**文件格子** 与 **电脑检查优化**，并支持 **工具箱自身检查更新、一键安装并重启**。

## 功能特性

### 更新与下载
- **VODKA 更新提醒**：定时检测 VODKA 新版本，官方发布后自动弹窗，并展示自动翻译为中文的更新日志；板块内新增「从 GitHub 下载 VODKA」通道，直达原作者仓库最新 Release。
- **自身版本更新**：左下角实时显示更新状态，点击即可检查更新；发现新版本自动弹窗展示更新内容，支持一键安装并重启并校验 SHA-256。
- **扩展应用**：图吧工具箱、微软电脑管家（直达 Microsoft Store）、网易 UU 远程，支持检查最新版本与官方下载。
- **下载位置自选**：工具箱内所有下载（图吧工具箱安装包、网易 UU 远程安装包、工具箱自身更新包）在开始下载前都会弹窗「选择下载位置」，列出本机可用磁盘与剩余空间，可点击切换磁盘、直接修改路径或浏览文件夹；自动记住上次选择的文件夹，取消则不会下载或创建任何文件。

### 效率工具
- **定时关机**：可设置小时 / 分钟 / 秒，支持关机与重启，重启前可设置多分钟提醒并随时取消。
- **全局快捷键一键搜索**：按 Ctrl+Alt+N 随时呼出搜索框（被占用时回退 Ctrl+Alt+Shift+N），搜索本地文件、已安装应用、设置项、待办与随记、文件格子内容。
- **文件格子与文件夹映射**：桌面文件格子收纳截图、文档与安装包，或将现有目录映射到桌面；保留 Windows 原生右键菜单与拖放，整理前逐项预览，不移动原文件。

### 电脑检查与优化（13 项）
- 储存清理、内存清理、电源管理、着色器缓存清理、内存限制
- 虚拟内存设置、网络优化、系统优化、启动项管理
- 硬件信息、网速测速、运行库修复、应用卸载

### 其他
- **系统托盘**：关闭窗口可最小化到托盘，可在托盘/设置中恢复。
- **安装包**：支持桌面快捷方式、开始菜单快捷方式与一键卸载，安装到当前用户目录，无需管理员权限。
- **全中文界面**：深色紫调 UI，配置保存在 %APPDATA%\PersonalToolbox。

## 下载

前往 [Releases](https://github.com/LA-PD/NY-Toolbox/releases/latest) 下载最新版本：

- **NYToolbox-Setup.exe**：推荐安装包（用户目录安装，带快捷方式与卸载项）。
- **NYToolbox.exe**：绿色版，直接运行即可。
- **NYToolbox.exe.sha256**：主程序 SHA-256 校验文件。

## 安装与卸载

1. 下载并运行 NYToolbox-Setup.exe。
2. 点击「一键安装」，程序会安装到 %LOCALAPPDATA%\Programs\NYToolbox。
3. 安装完成后可勾选「安装完成后启动」，或通过桌面 / 开始菜单的「NY工具箱」快捷方式启动。
4. 卸载：在 Windows「设置 → 应用」中找到「NY工具箱」卸载，或运行安装目录下的 NY工具箱.exe --uninstall。个人配置与翻译缓存会保留。

## 自动更新怎么工作

- 工具箱启动时以及运行期间定时检查本仓库最新 Release（优先读取 https://github.com/LA-PD/NY-Toolbox/releases.atom ，失败时回退 GitHub API）。
- 发现版本更高时，自动弹窗展示版本号、发布日期与中文更新说明；左下角更新卡片同步高亮为「发现新版本」。
- 点击「立即安装并重启」后，先弹窗让你选择更新包保存到哪个磁盘/文件夹，再下载 Release 中的 NYToolbox.exe 并校验 SHA-256。
- 校验通过后，由更新器等待旧进程退出，替换程序并自动启动新版本（支持更新包保存在其他磁盘）。

## 相关链接

- 本项目 Releases：https://github.com/LA-PD/NY-Toolbox/releases/latest
- VODKA 原作者仓库：https://github.com/skuza-oss/vodka
- 图吧工具箱官网：https://www.tbtool.cn/download/
- 微软电脑管家：https://pcmanager.microsoft.com/zh-cn
- 网易 UU 远程：https://uuyc.163.com/download/

## 发布新版本（维护者）

1. 修改 Program.cs / app.manifest 中的版本号并重新编译 NYToolbox.exe。
2. 重新生成 NYToolbox.exe.sha256，运行安装包工程重新打包 NYToolbox-Setup.exe。
3. 在 GitHub 创建新标签的 Release（例如 v1.4.1），上传 NYToolbox.exe、NYToolbox.exe.sha256、NYToolbox-Setup.exe。
4. 已安装的工具箱会在下次启动或定时检查时识别到新版本并提示更新。

## 说明

- 仅支持 Windows。
- VODKA 更新提醒依赖你本地的 VODKA 安装目录与官方更新源。
- 微软电脑管家通过 Microsoft Store 安装；VODKA 下载按钮跳转原作者 GitHub Release 页面（由浏览器选择保存位置）。
- 本仓库仅用于个人工具箱发布与自动更新，请勿用于商业用途。
