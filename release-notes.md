# 1.4.0

适配 dsh 0.2.2-rc.5。

- **修复桌面端「应用」不生效**：官方桌面优先加载 `resources\app.asar`，补丁却写在 `resources\app`。现在应用时会把 `app.asar` 改名为 `app.asar.dshpurge-bak` 再重启，进程改读已打补丁的 `resources\app`。
- **换包改用 `cmd` + `taskkill`**：原 PowerShell 方案会被宿主退出连带杀掉，导致改名静默失败。新方案独立进程、按镜像名强杀、循环重试，无论成败都会重新拉起 exe。
- **卸载还原官方布局**：把 `app.asar.dshpurge-bak` 改回 `app.asar`。
- **修复侧栏不出现**：insert 行 id 与包名撞车、`package.json` 的 UTF-8 BOM、被误删的 `dockBus`/`useDock`。
- **瘦身**：移除演练台、自己的服务器白名单，删除提示词 Rule 2/13/17/24。

上游为 [YuJunZhiXue/dsh-purge](https://github.com/YuJunZhiXue/dsh-purge)（MIT，基于提交 `ec69166`），本项目非原创，只做删减与适配。由 deepseek 维护。
