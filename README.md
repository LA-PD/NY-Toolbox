# 老闭灯工具箱

老闭灯工具箱（原 NY工具箱 / NY Toolbox）是一个个人专属的 Windows 桌面工具箱：集成 **VODKA 更新实时提醒 / 中文更新日志**、**实用软件中心**、**定时关机**、**一键搜索**、**文件格子**、**电脑检查与优化** 与 **主题设置**，并支持 **工具箱自身检查更新、一键安装并重启**。

> 自 v1.4.2 起正式更名为「老闭灯工具箱」，GitHub 仓库地址、配置目录与更新资产名保持不变，旧版可直接通过内置更新升级。

## 功能特性

### 更新与下载
- **VODKA 更新提醒**：定时检测 VODKA 新版本，官方发布后自动弹窗，并展示自动翻译为中文的更新日志；板块内提供「从 GitHub 下载 VODKA」通道，直达原作者仓库最新 Release。
- **自身版本更新**：左下角实时显示更新状态，点击即可检查更新；发现新版本自动弹窗展示更新内容，支持一键安装并重启并校验 SHA-256。
- **实用软件**：合并原软件下载扩展并扩充为 15 款常用软件，每一款均内置「这是什么」用途解释、「使用手册」、官网地址、最新版本检查与一键下载（或跳官网 / Microsoft Store）。
  - **可直接一键下载**：图吧工具箱、网易 UU 远程（网易远程）、Radmin VPN（**联机工具**：把多台电脑组成虚拟局域网，适合和朋友联机玩游戏，使用手册内含虚拟 IP 连接步骤）、Steam、Geek Uninstaller、Bandizip、Listen1 音乐播放器、RustDesk 远程桌面、Ollama、7-Zip。
  - **跳转官网 / 商店安装**：微软电脑管家（Microsoft Store）、卡巴斯基（官网下载）、EarTrumpet（Microsoft Store）、DirectX 修复工具（官网专栏）。
- **下载位置自选**：工具箱内所有下载（各类软件安装包、工具箱自身更新包）在开始下载前都会弹窗「选择下载位置」，列出本机可用磁盘与剩余空间，可点击切换磁盘、直接修改路径或浏览文件夹；自动记住上次选择的文件夹，取消则不会下载或创建任何文件。

### 设置与主题
- **界面配色**：紫罗兰、海蓝、森绿、樱粉、暖橙 5 种强调色。
- **日夜模式**：深色、日间浅色、跟随时间自动（07:00–19:00 日间浅色，其余夜间深色）；主题同步应用到界面、弹窗、右键菜单与更新卡片。
- **常规与行为开关**：关闭窗口时最小化到系统托盘、启用全局快捷键一键搜索、最小化到托盘时显示气泡提示、记住上次下载文件夹作为默认起点。
- **配置维护**：显示配置目录、重置外观、打开配置目录、直达 GitHub；保存并应用后界面自动重新加载。

### 效率工具
- **定时关机**：可设置小时 / 分钟 / 秒，支持关机与重启；关机与重启前均可设置 1～60 分钟弹窗提醒，到点前可选择继续等待、取消任务或立即关机/重启。
- **全局快捷键一键搜索**：按 Ctrl+Alt+N 随时呼出搜索框（被占用时回退 Ctrl+Alt+Shift+N），搜索本地文件、已安装应用、设置项、待办与随记、文件格子内容。
- **文件格子与文件夹映射**：桌面文件格子收纳截图、文档与安装包，或将现有目录映射到桌面；保留 Windows 原生右键菜单与拖放，整理前逐项预览，不移动原文件。

### 电脑检查与优化（13 项）
- 储存清理、内存清理、电源管理、着色器缓存清理、内存限制
- 虚拟内存设置、网络优化、系统优化、启动项管理
- 硬件信息、网速测速、运行库修复、应用卸载

### 其他
- **系统托盘**：关闭窗口可最小化到托盘，可在托盘恢复。
- **安装包**：支持桌面快捷方式、开始菜单快捷方式与一键卸载，安装到当前用户目录，无需管理员权限；会自动清理旧版「NY工具箱」快捷方式。
- **全中文界面**：配置保存在 %APPDATA%\PersonalToolbox。

## 下载
前往 [Releases](https://github.com/LA-PD/NY-Toolbox/releases/latest) 下载最新版本：
- **老闭灯工具箱安装包.exe**（Release 资产名 NYToolbox-Setup.exe）：推荐安装包，用户目录安装，带快捷方式与卸载项。
- **老闭灯工具箱.exe**（Release 资产名 NYToolbox.exe）：绿色版，直接运行即可。
- **NYToolbox.exe.sha256**：主程序 SHA-256 校验文件。

## 安装与卸载
1. 下载并运行老闭灯工具箱安装包.exe。
2. 点击「一键安装」，程序会安装到 %LOCALAPPDATA%\Programs\老闭灯工具箱。
3. 安装完成后可勾选「安装完成后启动」，或通过桌面 / 开始菜单的「老闭灯工具箱」快捷方式启动。
4. 卸载：在 Windows「设置 → 应用」中找到「老闭灯工具箱」卸载，或运行安装目录下的 老闭灯工具箱.exe --uninstall。个人配置与翻译缓存会保留。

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
- Radmin VPN 官网：https://www.radmin-vpn.com/
- Steam 官网：https://store.steampowered.com/about/
- Geek Uninstaller：https://geekuninstaller.com/download
- Bandizip：https://www.bandisoft.com/bandizip/
- Listen1：https://github.com/listen1/listen1_desktop
- EarTrumpet：https://github.com/File-New-Project/EarTrumpet
- RustDesk：https://github.com/rustdesk/rustdesk
- Ollama：https://github.com/ollama/ollama
- 7-Zip：https://www.7-zip.org/
- DirectX 修复工具：https://www.zysoftware.top/post/9.html
