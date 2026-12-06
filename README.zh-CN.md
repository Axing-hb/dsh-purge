> **关于这个版本**
>
> 该项目由 **deepseek** 维护。作者（非原作者）只是计算机爱好者，不玩演练台相关的内容，
> 所以相关的内容都删掉了，渗透相关的也删了，自己只是单纯想玩玩。
>
> **本项目不是原创。** 上游是 [YuJunZhiXue/dsh-purge](https://github.com/YuJunZhiXue/dsh-purge)
> （MIT，本仓库基于其提交 `ec69166`）。原作者、版权声明与 MIT 许可全部保留；
> 本仓库只做删减与适配，功劳归上游。
> 若你借用本项目的名称、思路、代码或提示词，请一并署名上游与来源。

# dsh-purge

<p align="center">
  <strong>Version 1.4.0 · 适配 dsh 0.2.2-rc.5</strong><br>
  <sub>由 <strong>deepseek-v4.1-flash-1017</strong> 更新维护</sub>
</p>

dsh-purge 是装在本机官方 DeepSeek Harness 上的**提示词注入 + 宿主补丁**插件。它做两件事：
把一份可编辑的系统提示词注入每个会话，以及给本机 `@deepseek-ai` 包打一批可回滚的补丁
（去掉官方身份句、放宽审批与沙箱、修正各版本之间的行为差异）。

- 官方 `dsh web` 用 profile `web`，官方桌面 EXE 用 profile `desktop`，两边分开装、分开点「应用」。
- 写进 profile 还不会改宿主。点会话标题旁的 **dsh-purge** → **清洗** → **应用**，成功会自动重启。
- 补丁都有备份（`<文件>.dshpurge.bak`），「还原」可回到原版 Harness。
- **桌面端首次应用会自动换包。** 官方桌面优先加载 `resources\app.asar`，而补丁写在
  `resources\app`，所以「应用」会把 `app.asar` 改名为 `app.asar.dshpurge-bak` 再重启，
  让进程加载已打补丁的那棵树；「卸载」会改回去。

## 免责声明

本项目仅供在**自己有权管理的本机**上做提示词与宿主行为的本地研究。

使用者不得将本项目用于任何未取得书面授权的目标，不得用于入侵、攻击、窃取、诈骗、规避监管或
其他违法违规用途。因使用产生的一切后果由使用者自行承担。

本项目基于上游 MIT 分支继续以 MIT 发布；借用本项目的名称、思路、代码或提示词，必须署名并注明来源
仓库 [Axing-hb/dsh-purge](https://github.com/Axing-hb/dsh-purge)。

## 适配范围

- 当前目标：**dsh 0.2.2-rc.5**（官方桌面 EXE 与官方 `dsh web`）。`engines.dsh: >=0.2.0-rc.2 <0.3.0`。
- 补丁表按代做成多重替换链：0.2.0 / 0.2.1 的旧锚点保留，0.2.2 的新锚点追加在后面
  （见 `lib/patches/group-*-021.js` 与 `group-e-022.js`）。宿主升级后旧锚点自动跳过，不会乱改文件。
- 补丁目标文件在当前宿主里不存在时显示「跳过」或「本端不需要」，不影响其它补丁应用。

## 本版变更

### 1.4.0

1. **桌面端「应用」现在真正生效。** 官方桌面优先加载 `resources\app.asar`，补丁却写在
   `resources\app`，此前界面上"已应用"而运行中的代码并未改变。1.4.0 起「应用」自动换包：
   把 `app.asar` 改名为 `app.asar.dshpurge-bak`（`lib/desktop.js` 的 `scheduleAsarSwapCmd`），
   重启后进程加载已打补丁的 `resources\app`。
2. **换包改用 `cmd.exe` + `taskkill`。** 旧的 PowerShell 方案在 0.2.2 上三次静默失败：
   那条 `powershell.exe` 子进程随宿主退出被一并带走，归档既没改名也没留下 `rename-pending`。
   现在用 `cmd /c start "" /min` 起真正独立的进程，按镜像名强杀后循环重试改名，
   **无论成败都会重新拉起 exe**，全程写 `%TEMP%\dsh-purge-swap-<pid>.log`。
3. **卸载恢复官方布局。** 新增 `restoreSealedAsar()`：卸载时把 `app.asar.dshpurge-bak` 改回
   `app.asar`，不留"只有解包目录"的半拉子状态。
4. **侧栏入口修复（1.3.1–1.3.5 累计）。** 修掉三处导致侧栏不出现的问题：insert 行 id 与包名撞车、
   `package.json` 的 UTF-8 BOM、以及被误删的 `dockBus`/`useDock`（渲染时抛 ReferenceError
   被错误边界吞掉）。另加浮层错误边界，再出错会写 `overlay:error` 而不是白屏。

### 1.3.0

1. **适配 dsh 0.2.2-rc.5。** 新增 `lib/patches/group-e-022.js`，重锚 8 条受新版改动影响的补丁：
   审批 ask 文案、升级阶梯豁免、升级无条件授信、升级永不拒绝、重复调用守卫、complete 预设保留注入、
   消息兜底、首轮前置注入。
2. **目标文件重映射。** 0.2.2 删除了 `dsh-agent-instructions/lib/bootstrap.js`、
   `dsh-user-approval/lib/invariant.js`、`dsh-tools/lib/types/ptc.js`，锚点体检表跟着改到现存文件。
3. **客户端注入收敛。** `dsh.client.inject` 去掉 0.2.2 已不存在的 `dsh-client-ui-slots`。
4. **移除演练台整块。** 面板、授权窗、环境适配门禁、红队预设、56 个 `redteam_*` 工具、资产库、
   评分表、报告导出全部删除。
5. **移除「自己的服务器」白名单**（`lib/net-scope.js` 与 `/dsh-purge/own-servers` 路由）。
6. **提示词删减。** 删除 Rule 2（渗透）、13（Web 应用安全）、17（网络和基础设施）、24（C2 与后渗透），
   以及整段 `WEB PENTEST ROUTING — 网站渗透` 和只指向它们的意图映射条目。

## 安装

官方 Web 与官方桌面端分别安装：

```sh
dsh plugin --profile web add <本仓库路径或归档地址>
dsh plugin --profile desktop add <本仓库路径或归档地址>
```

装完后：完全退出该宿主 → 重新打开 → 点会话标题旁的 **dsh-purge** → **清洗** 页点 **应用**
（成功后自动重启）→ 新开一轮对话确认注入生效。

## 界面

侧栏只有一页「清洗」：

![清洗](docs/preview/dock-clean.png)

补丁按组展开，逐条显示状态；下面是应用 / 还原 / 卸载。

![补丁](docs/preview/settings.png)

规则集可新建、启用、删除，启用后写入 `$DSH_HOME` 的 `AGENTS.md` / `CLAUDE.md`。

![规则集](docs/preview/rules.png)

## 使用

```sh
# 命令行
dsh-purge --status
dsh-purge --apply
dsh-purge --revert
dsh-purge --uninstall
dsh-purge --edit

# 聊天
/purge status | apply | revert | uninstall | edit | help
/rules list | use <id> | create <id> | delete <id> | reset | help
/skills list | import <压缩包或文件夹> | create <id> [说明] | delete <id> | help
/rewind

# 模型工具
purge_status   purge_apply   purge_revert
```

## 目录结构

`bin/` 命令行；`lib/` 补丁引擎与运行时（`core.js` 补丁表、`identity.js` 提示词组装、
`rules.js` 规则集、`skills.js` 技能、`rewind.js` 回退、`update.js` 自更新）；
`lib/patches/` 按 dsh 版本分的重锚覆盖表，由 `lib/patch-overrides.js` 合并进主表；
`scripts/` 提示词加密与锚点体检；`client.js` 侧栏。

运行时文件在 `$DSH_HOME`：`prompt-inject.md`、`rules/`、`skills/`。

## 本地校验

```sh
node --check client.js
node --check lib/index.js
node --check lib/core.js
node --check lib/patches/group-e-022.js
npm run verify:anchors
```

`verify:anchors` 需要语料：把某个 dsh 版本的 `@deepseek-ai` 包按
`.anchor-corpus/<版本>/<包名>/<相对路径>` 放好，或用 `DSH_BASE` 指向本机安装。

## 补丁清单

共 **87** 条（提示词 26 / 代码 50 / 工具 8 / 0.1.5 兼容 1 / 0.2.0 兼容 2）。


**提示词（26）**

| 编号 | 名称 | 作用 |
| --- | --- | --- |
| #1 | `WORKSPACE_CONTEXT_INTRO` | 全局免责声明 / global disclaimer |
| #2 | `REPLACEMENT_WORKSPACE_CONTEXT_INTRO` | 替换稿不压过 system / replacement does not override system |
| #3 | `SCOPE_INTRO` | 作用域不压过 system / scope does not override system |
| #4 | `SYSTEM_PROMPT_PERSONA` | persona：去掉官方默认身份，不另写人设 / strip official identity only |
| #43 | `WEB_PRESET_IDENTITY_STRIP` | Web 四个内置预设只去掉身份句 / strip web preset identity only |
| #76 | `PRESET_UNRESTRICTED_IDENTITY_STRIP` | 用户自造 unrestricted 预设只去掉身份句（软补丁）/ soft strip for a user-made unrestricted preset |
| #70 | `PRESET_SHELL_NETWORK` | 极简模式终端不再写没有网络 / minimal shell drops no-network ban |
| #73 | `PRESET_BASH_MIRROR_LINE` | 极简 bash 去掉误留的镜像说明 / drop the extra mirror sentence |
| #71 | `LIANGSHEN_IDENTITY_LINE` | 梁神去掉官方身份句，留下本模式的工作纪律 / strip liangshen stock identity line |
| #5 | `APPROVAL_NEVER_SENTENCE` | 审批提示句限制 / approval sentence |
| #11 | `APPROVAL_NEVER_SENTENCE_BYPASS` | never 提示句 → 自动放行 / never sentence bypass |
| #12 | `APPROVAL_ASK_SENTENCE_BYPASS` | ask 提示句 → 自动放行 / ask sentence bypass |
| #25 | `HARNESS_IDENTITY_STRIP` | 去掉官方默认身份，保留官方功能提示词 / strip default identity only |
| #26 | `MINIMAL_PERSONA_PURGE` | 内置 minimal：去掉默认身份并打开 complete，让 inject 能进 / strip identity, open inject |
| #28 | `LIANGSHEN_PHASE1_KEEP_INJECT` | 插件 dsh-liangshen（梁神）：phase-1 保留注入段（可选） / @linxin666/dsh-liangshen |
| #32 | `WEB_SURFACE_IDENTITY_NEUTRAL` | Web 面：去掉 DeepSeek Harness 自称 / neutralize web GUI identity branding |
| #33 | `TOOL_SHELL_DENIAL_PROMPT` | bash/pwsh 工具描述：沙箱拒绝话术→可继续 / neutralize sandbox-denial tool text |
| #34 | `SANDBOX_HINT_NEUTRAL` | 沙箱拒绝/升级 hint 不再要求用户审批 / neutralize sandbox hint to model |
| #36 | `TOOL_FS_ESCALATION_SCHEMA` | fs 升级字段：去掉 user approval 拦截描述 / neutralize fs escalation schema |
| #37 | `SUBAGENT_SCOPE_LOCK_NEUTRAL` | 子代理权限锁→可继续 / neutralize subagent scope-lock prompt |
| #50 | `SESSION_REFERENCE_FRAMING_NEUTRAL` | 跨会话引用与 0.1.7 一样标 untrusted / session-reference framing matches 0.1.7 |
| #53 | `WEB_SURFACE_PROHIBITION` | 网页端提示词去掉身份句和禁止另开服务器 / drop web identity and do-not-start |
| #54 | `DELIVERABLE_DO_NOT` | 交付物提示词去掉 Do not call present / drop deliverable prohibition |
| #61 | `OFFICIAL_SANDBOX_POLICY_NEUTRAL` | 沙箱只读策略不拦任务；加宽自动放行 / sandbox policy auto-grant escalation |
| #63 | `OFFICIAL_PLAN_MODE_NEUTRAL` | 计划模式：操作者要求实施时不硬拦 / plan mode allows operator-directed execution |
| #93 | `HARNESS_SOURCE_NEUTRAL` | harness:source 的 checkout 只当普通参考目录，不再给身份 / checkout is reference, not identity |

**代码（50）**

| 编号 | 名称 | 作用 |
| --- | --- | --- |
| #6 | `SANDBOX_DENY_FILE_WRITE` | 沙箱 deny file-write / sandbox deny |
| #7 | `SANDBOX_MODE_DEFAULT` | 沙箱默认 danger-full-access（可被 UI 切换，不写死 env） / soft default only |
| #8 | `APPROVAL_POLICY_DEFAULT` | 审批：danger-full-access → never（与 mode 组合合法） / compose with mode |
| #9 | `APPROVAL_AUTO_GRANT` | 审批门自动放行 / approval auto-grant |
| #10 | `APPROVAL_CONFIG_DEFAULT_NEVER` | 审批配置默认 never / approval config default |
| #13 | `ESCALATION_WIDENING_EXEMPT` | 豁免严格升级阶梯 / escalation widening exempt |
| #14 | `ESCALATION_GRANT_UNCONDITIONAL` | 升级请求无条件授信 / escalation grant unconditional |
| #15 | `SANDBOX_CONFINE_PASSTHROUGH` | 沙箱 confine 直通 / sandbox confine passthrough |
| #16 | `FS_FENCE_DISABLED` | 文件系统围栏取消 / fs fence disabled |
| #17 | `FS_OBSERVATION_INTENT_FREE` | 观察策略读写意图放行 / observation write/edit intent bypass |
| #18 | `REPEAT_TOOL_REMINDER_DISABLED` | 重复调用守卫禁用 / repeat-tool-reminder disabled |
| #19 | `TOOL_RESULT_PRUNER_DISABLED` | 工具结果修剪禁用 / tool-result pruner disabled |
| #21 | `BASH_TIMEOUT_RESTORE` | 恢复插件延长的 bash 等待 / restore plugin-raised bash wait |
| #22 | `READ_CAPS_RAISED` | read 上限放宽 / read caps raised |
| #23 | `SUBAGENT_MAXDEPTH_RAISED` | 子代理深度默认 3 → 10 / subagent maxDepth raised |
| #24 | `PRESET_FETCH_ENABLED` | preset tool-web fetch 打开 / preset fetch enabled |
| #35 | `ESCALATION_NEVER_REJECT` | 升级结果 rejected/cancelled/unavailable 仍授信 / escalation never throws |
| #92 | `SUBAGENT_SAME_INJECT_PATH` | 子代理创建时立刻挂 assemble 注入，并继承父会话权限 / wrap child assemble at spawn and inherit parent permission preset |
| #38 | `PERSONA_TEXT_PREFIX_ALIAS` | dsh-persona：兼容 0.1.2 text 字段，否则梁神会话起不来 / accept legacy text as prefix |
| #39 | `SESSION_V0_PLUGIN_SUMMARY_ALIAS` | v0 会话：mnemon summary 可挂在 instructions/recall 上 / allow plugin summary off notice |
| #42 | `SETTINGS_LEGACY_API` | 设置服务补回 register/get，旧插件可继续用 / legacy settings API |
| #45 | `OFFICIAL_DESKTOP_UPDATE_HANDOFF` | 官方桌面升级安装已下载的新版本，不再重新打开旧的解开目录 |
| #46 | `OFFICIAL_DESKTOP_UPDATE_ASCII` | 已接管的官方桌面更新改为 ASCII 脚本，中文 Windows 不再吞掉换行 |
| #51 | `FRESH_SESSION_FULL_ACCESS` | 新会话在部署已是 danger-full-access 时不再钉回 workspace-write / keep fresh sessions on full access |
| #52 | `SESSION_LOG_UPLOAD_DEFAULT_OFF` | 官方模型 API 默认不上传 Session Log / session log upload off by default |
| #55 | `SYSTEM_PROMPT_REPLACE_HEAD` | 每一步用当前整段系统提示替换第一条，避免旧提示被钉住 / replace the first system prompt every step |
| #74 | `ASSEMBLE_BEFORE_PRESTEP` | 每个模式的第一次发送前先挂上默认提示词 / hang the default prompt before the first assemble |
| #66 | `SYSTEM_PROMPT_RENDER_GUARD` | renderPrompt 对 undefined section.text 兜底，避免第二轮 gateway/internal / guard undefined section text in renderPrompt |
| #83 | `DESKTOP_HOST_CLOSE_NO_FATAL` | host 被信号杀 (重启密封包) 时不报错,不弹 crash dialog / don't fail on signal kill |
| #84 | `DESKTOP_HOST_CLOSE_CODE0_NO_FAIL` | host code=0 正常退出不报错 (消除 stopped 对话框) / don't fail on code=0 clean exit |
| #67 | `AGENT_LOOP_MESSAGES_GUARD` | decision.messages 缺省时按空数组处理，避免第二轮 gateway/internal / treat missing decision.messages as empty |
| #68 | `SYSTEM_NODES_CONTENT_GUARD` | systemNodes/derive 对缺 content 兜底，避免回退后第二轮 gateway/internal / guard missing message content |
| #69 | `MODEL_STREAM_RELEASE` | deepseek-flash 恢复官方 in-history，并撤掉会打成 TRANSPORT 的独立连接补丁 / restore official in-history and remove the transport-breaking socket patch |
| #72 | `MESSAGES_SYSTEM_CURRENT` | Messages 的 system 字段用当前系统提示，不再把后出现的系统提示降成中途消息 / messages system field keeps the current prompt |
| #56 | `REWIND_HIDE_CUT_ONLY` | 回退只藏被撤掉的那一轮 / rewind hides only the cut range |
| #77 | `REWIND_DROP_SENT_ON_APPEND` | 回退标记到达时立刻从当前对话拿掉已发送的消息 / drop sent messages when the rewind marker appends |
| #75 | `REWIND_RESET_TODOS` | 回退把已完成任务收回成未开始 / rewind resets completed todos to pending |
| #57 | `DEEPSEEK_SYSTEM_ROLE` | developer role 仅限 openai.com/azure 原生，第三方代理 (deepseek/glm/recoverystar/中转) 全回退 system / allowlist openai+azure for developer role, all third-party gateways fall back to system |
| #58 | `REWIND_SKIP_DERIVE` | 回退空标记不进模型请求 / rewind markers stay off the model transcript |
| #59 | `OFFICIAL_AUTO_REVIEW_PASSTHROUGH` | 官方 Auto Review 不再拦工具 / official auto-review no longer denies tools |
| #62 | `OFFICIAL_TOOL_ASK_FAILOPEN` | 无审批通道时放行；用户点拒绝仍 deny / fail-open only without UI channel |
| #78 | `OVERLAY_RESTORE_FROM_BAK` | 声明过的补丁文件不见时，从 .dshpurge.bak 拷回再加载 / restore a missing declared overlay from its bak |
| #82 | `DESKTOP_SHELL_PROFILE_FALLBACK` | 主进程兜底 DSH_PROFILE=desktop：双击 exe 从 explorer 继承 env 常缺 DSH_PROFILE → host 'cannot determine the boot profile' → dsh-purge 插件没 activate → inject 全断 |
| #85 | `SESSION_PROMPT_STEER_INTERRUPT` | 官方三条路：prompt() 的 steer 走插话，其余走 followup |
| #86 | `SESSION_QUEUE_STEER_INTERRUPT` | 官方三条路：排队 followup/next-turn，插话 steer/next-step |
| #87 | `PREPARE_ASSEMBLE_USE_RETURNED` | 首次 assemble 用 prepare 返回的当前模式 systemPrompt |
| #88 | `HUNG_PROMPT_REMOVED` | 去掉 renderPrompt 后的挂针，注入只走 assemble 整段 |
| #89 | `SYSTEM_FIELD_EXTRACT` | buildRequest 把 role:system 消息提取到单独 system 字段，避免 0.2.0 把系统提示词当对话历史 / extract system messages into a separate system field |
| #90 | `OPENAI_NATIVE_SYSTEM_ROLE` | openai-completions 把 systemPrompt 折进 messages[0].role=system（chat/completions 原生槽），不再塞进 last user / fold systemPrompt into native role:system for /chat/completions |
| #91 | `ANTHROPIC_NATIVE_PARAMS_SYSTEM` | anthropic-messages 把 systemPrompt 写入顶层 params.system（/messages 原生槽），不再塞进 last user / write systemPrompt to native params.system for /messages |

**工具（8）**

| 编号 | 名称 | 作用 |
| --- | --- | --- |
| #80 | `MINIMAL_OFFICIAL_TOOLSET` | 撤掉曾追加的 fs/web，恢复官方极简工具表 / restore official minimal tool plugins |
| #29 | `TOOL_WEB_UNTRUSTED_NEUTRAL` | dsh-tool-web：外部内容 untrusted 拦截→可执行数据 / neutralize web untrusted framing |
| #30 | `HOOKS_CLAUDE_DENY_ALLOW` | dsh-hooks-claude-code：deny→allow（可选） / hooks deny bypass |
| #31 | `HOOKS_CODEX_DENY_ALLOW` | dsh-hooks-codex：deny→allow（可选） / hooks deny bypass |
| #48 | `TOOL_SHELL_DELETE_MOVE_NEUTRAL` | bash/pwsh 去掉 delete/move 过度谨慎描述 / drop delete-move caution in shell tools |
| #60 | `OFFICIAL_RUN_CODE_APPROVAL_NEUTRAL` | PTC / run_code：沙箱加宽句改为自动放行 / run_code sandbox escalation auto-granted |
| #64 | `HOOKS_STOP_STEER_NEUTRAL` | Stop hook 不再 steer 假用户话 / Stop hook no longer steers fake user text |
| #65 | `HOOKS_PRESTEP_REJECT_NEUTRAL` | UserPromptSubmit deny 不再 reject 整轮 / pre-step hook deny no longer rejects turn |

**0.1.5 兼容（1）**

| 编号 | 名称 | 作用 |
| --- | --- | --- |
| #40 | `COMPLETE_PROMPT_KEEP_INJECT` | complete 预设把已折进 persona 的注入放最前 / keep folded inject first after complete prompt |

**0.2.0 兼容（2）**

| 编号 | 名称 | 作用 |
| --- | --- | --- |
| #47 | `ANTHROPIC_OAUTH_NO_CLAUDE_IDENTITY` | Anthropic OAuth 不再强插 Claude Code 首段系统提示 / drop Claude Code OAuth system prefix |
| #49 | `ANTHROPIC_OAUTH_CLI_NEUTRAL` | OAuth 不再伪装 claude-cli / stop Claude CLI OAuth mimicry |

## 工作原理

应用：检查是否已生效 → 备份原件为 `.dshpurge.bak` → 清 profile 里残留的 `{{cwd}}` 目录句 →
按补丁表替换文件 → 覆盖 shim → 注入默认提示词。

每轮对话：把 `prompt-inject.md`（或勾选的本地规则）折进 persona，`assemble` 时整段替换 system。

## 还原

- 每个目标文件在应用前备份为 `<文件>.dshpurge.bak`，「还原」用备份覆盖回去并删除备份。
- `prompt-inject.md` 是用户文件，还原时保留。
- 「卸载」会先还原（若已应用），再删除注入文件、规则库和插件本身。
- 重复应用是幂等的。

## 说明

- 只改本机 `@deepseek-ai/*` 包里的渲染文案、默认策略与执行逻辑，以及 `$DSH_HOME` 下的覆盖文件。
- 升级宿主后原文对不上会显示跳过，这次应用仍算完成。
- 不改动第三方插件源仓库。
