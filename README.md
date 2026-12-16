# NY工具箱

NY工具箱（NY Toolbox）是一个个人专属的 Windows 桌面工具箱：深色 + 紫色视觉风格，支持 **VODKA 更新实时提醒 / 中文更新日志**，以及 **工具箱自身检查更新、一键安装并重启**。

## 功能特性

- **VODKA 更新提醒**：定时检测 VODKA 新版本，官方发布后自动弹窗，并展示自动翻译为中文的更新日志。
- **自身版本更新**：左下角实时显示更新状态，点击即可检查更新；发现新版本自动弹窗展示更新内容。
- **一键安装并重启**：自动下载新版程序，校验 SHA-256 后替换旧版本并重启。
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
- 点击「立即安装并重启」后，下载 Release 中的 NYToolbox.exe，并校验 SHA-256（NYToolbox.exe.sha256 或 GitHub 摘要）。
- 校验通过后，由更新器等待旧进程退出，替换程序并自动启动新版本。

## 发布新版本（维护者）

1. 修改 Program.cs / app.manifest 中的版本号并重新编译 NYToolbox.exe。
2. 重新生成 NYToolbox.exe.sha256，运行安装包工程重新打包 NYToolbox-Setup.exe。
3. 在 GitHub 创建新标签的 Release（例如 v1.4.0），上传 NYToolbox.exe、NYToolbox.exe.sha256、NYToolbox-Setup.exe。
4. 已安装的工具箱会在下次启动或定时检查时识别到新版本并提示更新。

## 说明

- 仅支持 Windows。
- VODKA 更新提醒依赖你本地的 VODKA 安装目录与官方更新源。
- 本仓库仅用于个人工具箱发布与自动更新，请勿用于商业用途。
