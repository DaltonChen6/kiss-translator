> **2026-12-22 晚间更新（此正文已过时，尚未同步到 GitHub PR #1591）**：本文件是修复前的 PR 正文草稿。作者 P1 修复后，以下表述已变化：`hold2xNoDim` 已按 Dalton 决定改为**默认关闭**，标签补了 ru/ar，开关下方不写说明（按 Dalton 要求）；桌面 Shorts 已由 hostname 分流守卫；已排除字幕浮层、按 pointerId/touch identifier 追踪、隐藏按钮不再关闭长按；`pnpm check:pr` 仍未通过（上游 `build:rules` 阻塞，不能勾选通过）；测试数字已更新。最终状态见 `/sdcard/Download/DSH-Go/KISS交接包-独立复核报告.md` 第 10 节。后续推送到 #1591 前请按该节更新正文；该分支仍需按作者要求基于最新 dev rebase。

## Summary / 变更摘要

> ⚠️ Stacked PR：本 PR 叠在 #1584（手机版 YouTube 字幕支持）之上，包含其提交。建议 #1584 合并后再合并本 PR；届时本分支只剩长按不压暗一个提交。
> Stacked on #1584; please merge after #1584.

为手机版 YouTube（`m.youtube.com`）长按临时 2 倍速添加「不压暗」模式。手机版长按倍速时，YouTube 会把整个控制层（压暗背景、进度条、底部操作）一起调出，遮挡画面与双语字幕；开启本开关后，长按期间只在顶部中央显示 2x 标志，字幕保持显示，松手恢复。

按用户需求做成持久化开关、放在字幕设置靠前位置方便找到、默认开启（用户明确要求默认开）；已手动关闭的用户存档为 `false`、保持关闭，旧存档缺少该键时视为开启。关闭时行为与现在完全一致：

- `src/config/setting.js`：字幕设置新增 `hold2xNoDim: true`（默认开，用户要求）。
- `src/views/Options/Subtitle.js` + `src/config/i18n.js`：字幕设置页首个设置区（双语显示上方）新增「长按倍速不压暗（手机版）」开关（含 7 种语言文案），靠前方便找到。
- `src/subtitle/youtubePlayerUi.js`：仅手机版播放器、开关开启时生效。手指按住画面静止满 320ms 先预隐藏控制层（早于 YouTube 长按倍速识别时机），倍速跳到 2x 后正式隐藏并显示自绘 2x 胶囊标志；隐藏样式带 `transition: none`，避免控制层 fadein 先闪一帧再被藏掉。只改视觉（opacity/背景透明）不拆节点、不改 `display`/`visibility`，保留手势层触摸目标。正常点按（阈值前松手）、拖动/滑动（移动超 12px 取消预隐藏）、按下点在按钮/进度条/顶部栏、以及设置里常设 2x 时点按调控制栏，均不受影响。开关开启期间常驻把控制层各层背景/渐变永久透明化（控件本身保留显隐），控制层何时显示都不压暗，正常点按调控制栏时视频也不压暗；松手后固定保持隐藏 800ms 覆盖重新显示窗口，保持期间新点按立即恢复。桌面版路径不装监听。
- `src/subtitle/youtubeMobile.test.js`：新增 4 个用例（长按隐藏+标志+松手恢复、320ms 预隐藏防闪与点按/移动/按钮取消、常驻去压暗类/松手固定保持隐藏/倍速先恢复后 pointerup 不误撤/新点按立即恢复、开关手动关与常设 2x 时不生效；缺省值默认开）。

## Related Issue / 关联 Issue

Depends on #1584（本 PR 叠在其分支之上，建议 #1584 合并后再合并本 PR）
Refs #424（移动端适配优化）

## Affected Targets / 影响范围

- [x] Chrome / Edge Extension
- [x] Firefox / Thunderbird Extension
- [ ] Userscript (Desktop / iOS Safari)
- [x] Web / Options / File Translation（仅字幕设置页新增一个开关）
- [ ] Local AI
- [ ] Docs / CI / Build

## Verification / 验证说明

自动化：

- 字幕目录单元测试：`CI=true pnpm run test --watchAll=false src/subtitle`，41 套件 875/875 通过（含新增 4 个长按用例；`youtubeMobile.test.js` 单独 18/18）。
- 改动文件 Prettier `--check` 与 ESLint 均通过。
- `pnpm check:pr` 尚未在提交环境完整跑过（本地无 pnpm；其子步骤 `test:file-translation-imports` 3/3、`test:icons-gen` 25/25 已单独通过）。提交前需补跑完整 `pnpm check:pr`。

真机手工验证（MEIZU 21，Firefox Nightly 安卓，本地构建包从文件安装）：

- 第一版（无预隐藏）已真机确认：开关开启后长按 2x 不再压暗、只留顶部 2x 标志、字幕正常；唯一问题是控制层会先闪一下。
- 防闪修复版（320ms 预隐藏 + `transition: none`）真机确认进入 2x 已不闪；松手压暗闪经两轮修复（等 `fadein` 移除再恢复仍闪 → 改常驻去压暗 + 松手固定保持隐藏 800ms）后，**2026-12-20 用户真机确认最新版可用：长按进 2x、松手均无压暗闪烁**。

## Checklist / 提交前自检

- [x] This PR targets the `dev` branch / 目标分支为 `dev`（stacked on #1584，建议其合并后再合并本 PR）
- [ ] `pnpm check:pr` passed locally / 已在本地通过 `pnpm check:pr`（提交前补跑）
- [x] Relevant unit tests passed / 已通过改动相关的单元测试（字幕 875/875）
- [x] No unintended version bumps, build artifacts, or temporary files included / 未包含多余的版本号修改、构建产物或临时文件
- [x] Documentation updated if behavior or contracts changed / 如涉及行为或协议变更，已同步更新文档（新增默认开的开关（用户要求），手动关闭后无行为变化、已手动关的用户保持关）
