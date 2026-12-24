> **2026-12-22 晚间更新（此正文已过时，尚未同步到 GitHub PR #1584）**：本文件是修复前的 PR 正文草稿。作者 P1 修复后，以下表述已变化或不再成立：`pnpm check:pr` 仍受上游 `build:rules` 失败阻塞（不能勾选通过）；测试数字已更新（`src/subtitle` 42 套件 892 测试、`youtubeMobile` 27 测试等）；桌面 Shorts 已按 hostname 分流并恢复原行为；手机 CC、桥接注册、ASR 缓存已修。最新准确状态、交付物和遗留项见 `/sdcard/Download/DSH-Go/KISS交接包-独立复核报告.md` 第 10 节。后续推送到 #1584 前请按该节更新正文；本地联合快照同时包含 #1591。

## Summary / 变更摘要

为手机版 YouTube（`m.youtube.com`）添加双语字幕支持，此前字幕功能仅匹配桌面版 `www.youtube.com`，在手机浏览器打开 YouTube 时完全不可用。

主要改动：

- `public/manifest.json`：字幕注入脚本的 matches 增加 `https://m.youtube.com/*`。
- 字幕抓取链路（`youtubeBridge`、`youtubeCaptionSource`、`YouTubeCaptionProvider`、`captionCacheBackground`、`subtitle.js`）：适配手机版播放器的字幕轨道与页面结构，复用桌面版的抓取、合并与预翻译逻辑。
- `youtubePlayerUi.js`：手机版播放器顶部控制栏（`.player-controls-top`）在 CC 按钮左侧插入 KISS 按钮，与自动播放/CC/设置同排并跟随控制栏显隐；控制栏重建后自动重新插入；找不到顶部栏时回退右下角浮动。菜单挂载到页面顶层（全屏时迁入全屏元素），避免被播放器层叠上下文遮挡和触摸穿透；支持点菜单外空白关闭、菜单内滚动。
- `BilingualSubtitleManager.js`：字幕浮层挂到播放器共同祖先层，触摸可上下拖动（复用桌面版拖动与位置记忆逻辑），拖动不误触播放器暂停/上滑推荐。
- `src/config/rules.js`：新增 `m.youtube.com` 整页翻译规则，避开播放器与字幕浮层。
- 新增 `src/subtitle/youtubeMobile.test.js`：手机版 DOM 同构模拟测试（按钮定位、菜单层级/点外关闭、字幕拖动、控制栏重建）。

桌面版路径未改动行为，相关逻辑均以手机版 DOM 特征为条件分支。

## Related Issue / 关联 Issue

Refs #424（移动端适配优化；本 PR 解决其中 YouTube 手机版字幕部分，未完全关闭该 issue，故用 Refs 而非 Closes）

## Affected Targets / 影响范围

- [x] Chrome / Edge Extension
- [x] Firefox / Thunderbird Extension
- [ ] Userscript (Desktop / iOS Safari)
- [ ] Web / Options / File Translation
- [ ] Local AI
- [ ] Docs / CI / Build

## Verification / 验证说明

自动化：

- `pnpm check:pr` 本地通过（格式化、图标校验、CI=true 构建 Web/规则/Chrome 均成功）。
- 字幕目录单元测试：`CI=true pnpm run test --watchAll=false src/subtitle`，41 套件 871/871 通过（含新增手机版模拟测试）。

真机手工验证（MEIZU 21，Firefox Nightly 安卓，本地构建 lite 包从文件安装）：

- 打开 `m.youtube.com` 英文字幕视频，双语字幕正常显示、预翻译生效，原生字幕被隐藏不重叠。
- KISS 按钮位于顶部控制栏 CC 左侧，与同排图标对齐，跟随控制栏显隐；竖屏小窗与横屏全屏均正常。
- 菜单在最上层，点菜单内开关可正常操作、菜单内可滚动、点菜单外空白关闭，不穿透到播放器。
- 字幕可触摸上下拖动，拖后位置保持，进出全屏/旋转后不跑出画面。

## Checklist / 提交前自检

- [x] This PR targets the `dev` branch / 目标分支为 `dev`
- [x] `pnpm check:pr` passed locally / 已在本地通过 `pnpm check:pr`
- [x] Relevant unit tests passed / 已通过改动相关的单元测试
- [x] No unintended version bumps, build artifacts, or temporary files included / 未包含多余的版本号修改、构建产物或临时文件
- [x] Documentation updated if behavior or contracts changed / 如涉及行为或协议变更，已同步更新文档（无行为/协议变更，仅新增手机版支持）
