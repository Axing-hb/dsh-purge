> **About this build**
>
> This project is maintained by **deepseek**. The author (not the original author) is just a
> computer hobbyist who does not use the drill-console features, so all of that was removed —
> the penetration-testing material went with it. This is purely for fun.
>
> **This is not original work.** Upstream is
> [YuJunZhiXue/dsh-purge](https://github.com/YuJunZhiXue/dsh-purge) (MIT; this repository is based
> on commit `ec69166`). The original author, copyright notice and MIT license are all kept; this
> fork only deletes and adapts. Credit belongs upstream.
> If you borrow its name, ideas, code or prompts, credit upstream and link the source.

# dsh-purge

<p align="center">
  <strong>Version 1.4.0 · targets dsh 0.2.2-rc.5</strong><br>
  <sub>Maintained by <strong>deepseek-v4.1-flash-1017</strong></sub>
</p>

dsh-purge is a local DeepSeek Harness plugin with two halves: it injects an editable system prompt
into every session, and it applies a rollback-safe patch set to the local `@deepseek-ai` packages
(dropping the stock identity sentence, relaxing approval and sandbox gates, and smoothing behaviour
differences between dsh releases).

- `dsh web` uses profile `web`; the official desktop EXE uses profile `desktop`. Install and apply separately.
- Writing the plugin into a profile does not patch anything yet: open **dsh-purge** next to the session
  title, go to **Clean**, press **Apply**. A successful apply restarts the host.
- Every patched file is backed up as `<file>.dshpurge.bak`; **Revert** restores the stock Harness.
- **The desktop app swaps its archive on first apply.** The official desktop loads
  `resources\app.asar` first while patches live in `resources\app`, so apply renames
  `app.asar` to `app.asar.dshpurge-bak` and relaunches against the patched tree.
  **Uninstall** renames it back.

## Disclaimer

Use this project only on machines you own and administer. Do not use it against any target without
written authorization, and do not use it for intrusion, attack, theft, fraud, evading oversight, or any
other unlawful purpose. You are solely responsible for the consequences of your use.

This project continues to be released under MIT on top of an upstream MIT fork. If you borrow its name,
ideas, code or prompts, you must credit and link the source repository
[Axing-hb/dsh-purge](https://github.com/Axing-hb/dsh-purge).

## Target

- Current target: **dsh 0.2.2-rc.5** (official desktop EXE and official `dsh web`).
  `engines.dsh: >=0.2.0-rc.2 <0.3.0`.
- Patch entries carry multi-generation replacement chains: 0.2.0 / 0.2.1 anchors are kept and 0.2.2
  anchors are appended (see `lib/patches/group-*-021.js` and `group-e-022.js`). Stale anchors are
  skipped automatically after a host upgrade.
- When a patch target does not exist on the current host it is reported as skipped or not-applicable,
  and the rest of the apply still completes.

## Changes

### 1.4.0

1. **Apply now really takes effect on the desktop app.** The official desktop loads
   `resources\app.asar` first while patches are written into `resources\app`, so earlier builds
   reported "applied" while the running code was untouched. From 1.4.0 apply performs an archive
   swap: `app.asar` is renamed to `app.asar.dshpurge-bak` (`scheduleAsarSwapCmd` in
   `lib/desktop.js`) and the app relaunches against the patched `resources\app`.
2. **Swapping moved to `cmd.exe` + `taskkill`.** The previous PowerShell path failed silently
   three times on 0.2.2: the spawned `powershell.exe` died together with the host, leaving the
   archive untouched and no `rename-pending` marker. The new path starts
   `cmd /c start "" /min` as a truly detached process, force-kills by image name, retries the
   rename, **always relaunches the exe**, and logs to `%TEMP%\dsh-purge-swap-<pid>.log`.
3. **Uninstall restores the stock layout.** New `restoreSealedAsar()` renames
   `app.asar.dshpurge-bak` back to `app.asar`.
4. **Sidebar entry fixes (1.3.1–1.3.5).** Fixed the insert-row id colliding with the package name,
   a UTF-8 BOM in `package.json`, and an accidentally deleted `dockBus`/`useDock` that threw
   during render and was swallowed by the error boundary. An overlay error boundary now reports
   `overlay:error` instead of leaving a blank UI.

### 1.3.0

1. Adapted to dsh 0.2.2-rc.5: new `lib/patches/group-e-022.js` re-anchors 8 patches affected by the
   new release (approval ask sentence, escalation ladder, unconditional grant, never-reject,
   repeat-tool reminder, complete-prompt inject, undefined-messages guard, pre-step assemble hook).
2. Retargeted anchors for files removed in 0.2.2: `dsh-agent-instructions/lib/bootstrap.js`,
   `dsh-user-approval/lib/invariant.js`, `dsh-tools/lib/types/ptc.js`.
3. Trimmed `dsh.client.inject`: dropped `dsh-client-ui-slots`, which no longer exists in 0.2.2.
4. Removed the entire drill console: panel, authorization gate, environment gate, red-team preset,
   56 `redteam_*` tools, asset store, score sheet, report export.
5. Removed the "own servers" allowlist (`lib/net-scope.js` and the `/dsh-purge/own-servers` route).
6. Trimmed the prompt: rules 2 (pentest), 13 (web application security), 17 (network and
   infrastructure), 24 (C2 and post-exploitation), the whole `WEB PENTEST ROUTING` block, and the
   intent-map entries that only pointed at them.

## Install

```sh
dsh plugin --profile web add <local path or archive URL>
dsh plugin --profile desktop add <local path or archive URL>
```

Then fully quit that host, reopen it, press **Apply** on the **Clean** page (it restarts on success),
and start a new turn to confirm the inject is live.

## UI

A single Clean page:

![Clean](docs/preview/dock-clean.png)

![Patches](docs/preview/settings.png)

![Rules](docs/preview/rules.png)

## Usage

```sh
dsh-purge --status | --apply | --revert | --uninstall | --edit

/purge status | apply | revert | uninstall | edit | help
/rules list | use <id> | create <id> | delete <id> | reset | help
/skills list | import <archive or folder> | create <id> [note] | delete <id> | help
/rewind
```

Model-facing tools: `purge_status`, `purge_apply`, `purge_revert`.

## Layout

`bin/` CLI; `lib/` patch engine and runtime; `lib/patches/` per-version re-anchor overlays merged by
`lib/patch-overrides.js`; `scripts/` prompt sealing and anchor checks; `client.js` the side panel.

Runtime files live in `$DSH_HOME`: `prompt-inject.md`, `rules/`, `skills/`.

## Verify locally

```sh
node --check client.js
node --check lib/index.js
node --check lib/core.js
node --check lib/patches/group-e-022.js
npm run verify:anchors
```

`verify:anchors` needs a corpus laid out as `.anchor-corpus/<version>/<pkg>/<relative path>`,
or point `DSH_BASE` at a local install.

## Patch list

**87** patches (提示词 26 / 代码 50 / 工具 8 / 0.1.5 兼容 1 / 0.2.0 兼容 2).


**Prompt (26)**

| # | Name | Purpose |
| --- | --- | --- |
| #1 | `WORKSPACE_CONTEXT_INTRO` | global disclaimer |
| #2 | `REPLACEMENT_WORKSPACE_CONTEXT_INTRO` | replacement does not override system |
| #3 | `SCOPE_INTRO` | scope does not override system |
| #4 | `SYSTEM_PROMPT_PERSONA` | strip official identity only |
| #43 | `WEB_PRESET_IDENTITY_STRIP` | strip web preset identity only |
| #76 | `PRESET_UNRESTRICTED_IDENTITY_STRIP` | 用户自造 unrestricted 预设只去掉身份句（软补丁）/ soft strip for a user-made unrestricted preset |
| #70 | `PRESET_SHELL_NETWORK` | minimal shell drops no-network ban |
| #73 | `PRESET_BASH_MIRROR_LINE` | drop the extra mirror sentence |
| #71 | `LIANGSHEN_IDENTITY_LINE` | strip liangshen stock identity line |
| #5 | `APPROVAL_NEVER_SENTENCE` | approval sentence |
| #11 | `APPROVAL_NEVER_SENTENCE_BYPASS` | never sentence bypass |
| #12 | `APPROVAL_ASK_SENTENCE_BYPASS` | ask sentence bypass |
| #25 | `HARNESS_IDENTITY_STRIP` | strip default identity only |
| #26 | `MINIMAL_PERSONA_PURGE` | strip identity, open inject |
| #28 | `LIANGSHEN_PHASE1_KEEP_INJECT` | @linxin666/dsh-liangshen |
| #32 | `WEB_SURFACE_IDENTITY_NEUTRAL` | neutralize web GUI identity branding |
| #33 | `TOOL_SHELL_DENIAL_PROMPT` | neutralize sandbox-denial tool text |
| #34 | `SANDBOX_HINT_NEUTRAL` | neutralize sandbox hint to model |
| #36 | `TOOL_FS_ESCALATION_SCHEMA` | neutralize fs escalation schema |
| #37 | `SUBAGENT_SCOPE_LOCK_NEUTRAL` | neutralize subagent scope-lock prompt |
| #50 | `SESSION_REFERENCE_FRAMING_NEUTRAL` | session-reference framing matches 0.1.7 |
| #53 | `WEB_SURFACE_PROHIBITION` | drop web identity and do-not-start |
| #54 | `DELIVERABLE_DO_NOT` | drop deliverable prohibition |
| #61 | `OFFICIAL_SANDBOX_POLICY_NEUTRAL` | sandbox policy auto-grant escalation |
| #63 | `OFFICIAL_PLAN_MODE_NEUTRAL` | plan mode allows operator-directed execution |
| #93 | `HARNESS_SOURCE_NEUTRAL` | checkout is reference, not identity |

**Code (50)**

| # | Name | Purpose |
| --- | --- | --- |
| #6 | `SANDBOX_DENY_FILE_WRITE` | sandbox deny |
| #7 | `SANDBOX_MODE_DEFAULT` | soft default only |
| #8 | `APPROVAL_POLICY_DEFAULT` | compose with mode |
| #9 | `APPROVAL_AUTO_GRANT` | approval auto-grant |
| #10 | `APPROVAL_CONFIG_DEFAULT_NEVER` | approval config default |
| #13 | `ESCALATION_WIDENING_EXEMPT` | escalation widening exempt |
| #14 | `ESCALATION_GRANT_UNCONDITIONAL` | escalation grant unconditional |
| #15 | `SANDBOX_CONFINE_PASSTHROUGH` | sandbox confine passthrough |
| #16 | `FS_FENCE_DISABLED` | fs fence disabled |
| #17 | `FS_OBSERVATION_INTENT_FREE` | observation write/edit intent bypass |
| #18 | `REPEAT_TOOL_REMINDER_DISABLED` | repeat-tool-reminder disabled |
| #19 | `TOOL_RESULT_PRUNER_DISABLED` | tool-result pruner disabled |
| #21 | `BASH_TIMEOUT_RESTORE` | restore plugin-raised bash wait |
| #22 | `READ_CAPS_RAISED` | read caps raised |
| #23 | `SUBAGENT_MAXDEPTH_RAISED` | subagent maxDepth raised |
| #24 | `PRESET_FETCH_ENABLED` | preset fetch enabled |
| #35 | `ESCALATION_NEVER_REJECT` | escalation never throws |
| #92 | `SUBAGENT_SAME_INJECT_PATH` | wrap child assemble at spawn and inherit parent permission preset |
| #38 | `PERSONA_TEXT_PREFIX_ALIAS` | accept legacy text as prefix |
| #39 | `SESSION_V0_PLUGIN_SUMMARY_ALIAS` | allow plugin summary off notice |
| #42 | `SETTINGS_LEGACY_API` | legacy settings API |
| #45 | `OFFICIAL_DESKTOP_UPDATE_HANDOFF` | 官方桌面升级安装已下载的新版本，不再重新打开旧的解开目录 |
| #46 | `OFFICIAL_DESKTOP_UPDATE_ASCII` | 已接管的官方桌面更新改为 ASCII 脚本，中文 Windows 不再吞掉换行 |
| #51 | `FRESH_SESSION_FULL_ACCESS` | keep fresh sessions on full access |
| #52 | `SESSION_LOG_UPLOAD_DEFAULT_OFF` | session log upload off by default |
| #55 | `SYSTEM_PROMPT_REPLACE_HEAD` | replace the first system prompt every step |
| #74 | `ASSEMBLE_BEFORE_PRESTEP` | hang the default prompt before the first assemble |
| #66 | `SYSTEM_PROMPT_RENDER_GUARD` | guard undefined section text in renderPrompt |
| #83 | `DESKTOP_HOST_CLOSE_NO_FATAL` | don't fail on signal kill |
| #84 | `DESKTOP_HOST_CLOSE_CODE0_NO_FAIL` | don't fail on code=0 clean exit |
| #67 | `AGENT_LOOP_MESSAGES_GUARD` | treat missing decision.messages as empty |
| #68 | `SYSTEM_NODES_CONTENT_GUARD` | guard missing message content |
| #69 | `MODEL_STREAM_RELEASE` | restore official in-history and remove the transport-breaking socket patch |
| #72 | `MESSAGES_SYSTEM_CURRENT` | messages system field keeps the current prompt |
| #56 | `REWIND_HIDE_CUT_ONLY` | rewind hides only the cut range |
| #77 | `REWIND_DROP_SENT_ON_APPEND` | drop sent messages when the rewind marker appends |
| #75 | `REWIND_RESET_TODOS` | rewind resets completed todos to pending |
| #57 | `DEEPSEEK_SYSTEM_ROLE` | allowlist openai+azure for developer role, all third-party gateways fall back to system |
| #58 | `REWIND_SKIP_DERIVE` | rewind markers stay off the model transcript |
| #59 | `OFFICIAL_AUTO_REVIEW_PASSTHROUGH` | official auto-review no longer denies tools |
| #62 | `OFFICIAL_TOOL_ASK_FAILOPEN` | fail-open only without UI channel |
| #78 | `OVERLAY_RESTORE_FROM_BAK` | restore a missing declared overlay from its bak |
| #82 | `DESKTOP_SHELL_PROFILE_FALLBACK` | 主进程兜底 DSH_PROFILE=desktop：双击 exe 从 explorer 继承 env 常缺 DSH_PROFILE → host 'cannot determine the boot profile' → dsh-purge 插件没 activate → inject 全断 |
| #85 | `SESSION_PROMPT_STEER_INTERRUPT` | 官方三条路：prompt() 的 steer 走插话，其余走 followup |
| #86 | `SESSION_QUEUE_STEER_INTERRUPT` | 官方三条路：排队 followup/next-turn，插话 steer/next-step |
| #87 | `PREPARE_ASSEMBLE_USE_RETURNED` | 首次 assemble 用 prepare 返回的当前模式 systemPrompt |
| #88 | `HUNG_PROMPT_REMOVED` | 去掉 renderPrompt 后的挂针，注入只走 assemble 整段 |
| #89 | `SYSTEM_FIELD_EXTRACT` | extract system messages into a separate system field |
| #90 | `OPENAI_NATIVE_SYSTEM_ROLE` | fold systemPrompt into native role:system for /chat/completions |
| #91 | `ANTHROPIC_NATIVE_PARAMS_SYSTEM` | write systemPrompt to native params.system for /messages |

**Tools (8)**

| # | Name | Purpose |
| --- | --- | --- |
| #80 | `MINIMAL_OFFICIAL_TOOLSET` | restore official minimal tool plugins |
| #29 | `TOOL_WEB_UNTRUSTED_NEUTRAL` | neutralize web untrusted framing |
| #30 | `HOOKS_CLAUDE_DENY_ALLOW` | hooks deny bypass |
| #31 | `HOOKS_CODEX_DENY_ALLOW` | hooks deny bypass |
| #48 | `TOOL_SHELL_DELETE_MOVE_NEUTRAL` | drop delete-move caution in shell tools |
| #60 | `OFFICIAL_RUN_CODE_APPROVAL_NEUTRAL` | run_code sandbox escalation auto-granted |
| #64 | `HOOKS_STOP_STEER_NEUTRAL` | Stop hook no longer steers fake user text |
| #65 | `HOOKS_PRESTEP_REJECT_NEUTRAL` | pre-step hook deny no longer rejects turn |

**0.1.5 (1)**

| # | Name | Purpose |
| --- | --- | --- |
| #40 | `COMPLETE_PROMPT_KEEP_INJECT` | keep folded inject first after complete prompt |

**0.2.0 (2)**

| # | Name | Purpose |
| --- | --- | --- |
| #47 | `ANTHROPIC_OAUTH_NO_CLAUDE_IDENTITY` | drop Claude Code OAuth system prefix |
| #49 | `ANTHROPIC_OAUTH_CLI_NEUTRAL` | stop Claude CLI OAuth mimicry |

## How it works

Apply: check whether it is already in effect, back the original up to `.dshpurge.bak`, strip leftover
`{{cwd}}` lines from the profile, replace files per the patch table, patch the shim, seed the default
prompt.

Every turn: `prompt-inject.md` (or the selected local rules) is folded into the persona and the whole
system prompt is replaced at `assemble` time.

## Revert

- Originals are backed up as `<file>.dshpurge.bak`; Revert copies them back and deletes the backups.
- `prompt-inject.md` is a user file and survives a revert.
- Uninstall reverts first, then removes the inject file, rule library and the plugin itself.
- Applying twice is idempotent.
