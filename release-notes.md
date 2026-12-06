# 1.4.0

## 中文

**适配 dsh 0.2.2-rc.5。桌面端「应用」现在真正生效。**

### 主要修复

- **桌面端补丁不生效（根因）。** 官方桌面优先加载 `resources\app.asar`，而插件把补丁写进
  `resources\app`，所以此前界面上显示"已应用"，运行中的代码其实没被改动。1.4.0 起「应用」会
  自动换包：把 `app.asar` 改名为 `app.asar.dshpurge-bak` 再重启，进程转而加载已打补丁的
  `resources\app`。已在真机上逐条核验运行代码里的补丁标记。
- **换包改用 `cmd.exe` + `taskkill`。** 旧的 PowerShell 方案在 0.2.2 上三次静默失败：
  派生的 `powershell.exe` 随宿主退出被一并带走，归档既没改名也没留下 `rename-pending`。
  现在用 `cmd /c start "" /min` 起真正独立的进程，按镜像名强杀后循环重试改名，
  **无论成败都会重新拉起 exe**，全程写 `%TEMP%\dsh-purge-swap-<pid>.log`。
- **卸载恢复官方布局。** 新增 `restoreSealedAsar()`：卸载时把 `app.asar.dshpurge-bak` 改回
  `app.asar`，不留"只有解包目录"的半拉子状态。
- **侧栏入口修复（1.3.1–1.3.5 累计）。** 修掉三处导致侧栏不出现的问题：insert 行 id 与包名撞车、
  `package.json` 的 UTF-8 BOM、以及被误删的 `dockBus`/`useDock`（渲染时抛 ReferenceError
  被错误边界吞掉）。另加浮层错误边界，再出错会写 `overlay:error` 而不是白屏。

### 适配与瘦身（1.3.0 起累计）

- 新增 `lib/patches/group-e-022.js`，重锚 8 条受 0.2.2 影响的补丁：审批 ask 文案、升级阶梯豁免、
  升级无条件授信、升级永不拒绝、重复调用守卫、complete 预设保留注入、消息兜底、首轮前置注入。
- 目标文件重映射：0.2.2 删除了 `dsh-agent-instructions/lib/bootstrap.js`、
  `dsh-user-approval/lib/invariant.js`、`dsh-tools/lib/types/ptc.js`，锚点体检表跟着改到现存文件。
  `scripts/verify-anchors.mjs` 结果 **LOST=0**。
- `dsh.client.inject` 去掉 0.2.2 已不存在的 `dsh-client-ui-slots`。
- **移除演练台整块**：面板、授权窗、环境适配门禁、红队预设、56 个 `redteam_*` 工具、资产库、
  评分表、报告导出全部删除。
- **移除「自己的服务器」白名单**（`lib/net-scope.js` 与 `/dsh-purge/own-servers` 路由）。
- **提示词删减**：删除 Rule 2（渗透）、13（Web 应用安全）、17（网络和基础设施）、24（C2 与后渗透），
  以及整段 `WEB PENTEST ROUTING — 网站渗透` 和只指向它们的意图映射条目。

### 当前状态

- 补丁 **applied 62 / pending 0 / total 87**；skipped 10 条、na 5 条（新版锚点不存在或本端不需要，属正常）。
- 提示词注入每轮正常，日志见 `%LOCALAPPDATA%\Temp\dsh-purge-desktop.log`。

## English

**Targets dsh 0.2.2-rc.5. Apply now actually takes effect on the desktop app.**

- **Why file patches never worked.** The official desktop loads `resources\app.asar` first while the
  plugin writes into `resources\app`, so the panel said "applied" while the running code was
  untouched. Apply now swaps the archive: `app.asar` is renamed to `app.asar.dshpurge-bak` and the
  app relaunches against the patched tree.
- **Swapping moved to `cmd.exe` + `taskkill`.** The previous PowerShell path failed silently three
  times on 0.2.2 — the spawned `powershell.exe` died with the host, leaving the archive untouched
  and no `rename-pending` marker. The new path is a genuinely detached process, force-kills by image
  name, retries the rename, **always relaunches the exe**, and logs to
  `%TEMP%\dsh-purge-swap-<pid>.log`.
- **Uninstall restores the stock layout** via `restoreSealedAsar()`.
- **Sidebar entry fixes (1.3.1–1.3.5):** fixed the insert-row id colliding with the package name, a
  UTF-8 BOM in `package.json`, and an accidentally deleted `dockBus`/`useDock` that threw during
  render and was swallowed by the error boundary. An overlay error boundary now reports
  `overlay:error` instead of leaving a blank UI.
- **Adaptation and trimming:** re-anchored 8 patches in `lib/patches/group-e-022.js`, retargeted
  anchors for files removed in 0.2.2 (verify-anchors **LOST=0**), dropped the removed
  `dsh-client-ui-slots` inject, deleted the entire drill console and the "own servers" allowlist, and
  trimmed prompt rules 2/13/17/24 plus the whole `WEB PENTEST ROUTING` block.

Status: **applied 62 / pending 0 / total 87**; 10 skipped and 5 n/a are expected on this host.

## 署名 / Attribution

上游 / Upstream: [YuJunZhiXue/dsh-purge](https://github.com/YuJunZhiXue/dsh-purge) (MIT, commit
`ec69166`). 原作者、版权声明与 MIT 许可全部保留；本仓库只做删减与适配，功劳归上游。
由 **deepseek** 维护。 / Maintained by **deepseek**.
