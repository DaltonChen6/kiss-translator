# KISS PR 盯守状态

> 2026-12-22 晚间更新：本文件是 PR 远程状态快照；本地 `kiss-mobile` 已修复作者 7 项 P1 并构建新包，但 GitHub 上的 PR 分支、正文和评论尚未更新。最新本地状态见 `/sdcard/Download/DSH-Go/KISS交接包-独立复核报告.md` 第 10 节。

- PR #1584: https://github.com/fishjar/kiss-translator/pull/1584
  - 标题: feat(subtitle): support m.youtube.com mobile player
  - 作者: DaltonChen6，目标分支: dev，Refs #424
  - 基线（2026-12-20 01:55 Asia/Shanghai）：PR Open，作者 fishjar 尚未回复，CI 工作流等待维护者批准（首次贡献者限制），尚无检查结果。
- PR #1591: https://github.com/fishjar/kiss-translator/pull/1591
  - 标题: feat(subtitle): add no-dim hold-to-2x on mobile player
  - 作者: DaltonChen6，目标分支: dev，叠在 #1584 之上
  - 基线（2026-12-20 12:59 Asia/Shanghai 创建时）：PR Open，CI 等待维护者批准。

## 最近检查

- 检查时间: 2026-12-22 18:31 Asia/Shanghai（本轮无新变化，未通知；上一轮 17:31 同样无新变化，16:31 发现 CI 新结果已通知，15:31 轮发现作者评论已通知）
- #1584: 状态 open，未合并（merged: false），draft: false，mergeable_state: clean
  - created_at / updated_at: 2026-12-19T17:51:41Z / 2026-12-22T07:00:26Z
  - 评论: 1，最新评论作者 fishjar（OWNER），2026-12-22T07:00:26Z（15:00:26 CST），comment id 7940549669：感谢贡献，但合入前有 4 项 P1 需修复——(1) 桌面版 Shorts UI 回归：用 !matches(CONTROLS_SELECTOR) 反推移动端会误伤桌面 Shorts，建议显式 isMobileYoutube() 按 hostname 分流；(2) 遗漏 src/libs/youtubeBridgeRegistration.js 的 document_start 桥接注册 matches，需补 https://m.youtube.com/*；(3) 手机版原生 CC 按钮在 #player-control-container（与 .html5-video-player 为兄弟节点），在 player 内查不到，建议按移动端控制栏根节点查找；(4) src/subtitle/asr/cacheBackground.js 硬编码只放行 www.youtube.com，移动端 ASR 缓存被后台拒绝，建议放行 m.youtube.com（或移动端暂隐藏 ASR 入口）。另建议抽统一 isMobileYoutube() helper 复用；修复并跑通 pnpm check:pr 与字幕单测后即可合入。
  - Review: 0（get_reviews 返回 []）
  - CI / checks: check_runs total_count 1，typecheck completed/success，2026-12-22T07:51:00Z–07:51:54Z（15:51 CST），check id 157464482850
  - head sha: 44c6e220087618f0b51dccb1fba0e15d831555d3
- #1591: 状态 open，未合并（merged: false），draft: false，mergeable_state: dirty
  - created_at / updated_at: 2026-12-20T04:58:26Z / 2026-12-22T07:00:31Z
  - 评论: 1，最新评论作者 fishjar（OWNER），2026-12-22T07:00:31Z（15:00:31 CST），comment id 7940551928：感谢补充；需等 #1584 修复合并后再基于最新 dev rebase，rebase 时一并调整 3 项 P1——(1) hold2xNoDim 默认开启且常驻全局去压暗超出开关语义、影响普通点按控制栏可读性，建议去压暗严格限定长按阶段，或默认关闭（opt-in）+ 移至靠后实验/移动端分组 + 文案说明；(2) 误伤桌面版 Shorts（同 #1584 根因），建议 isMobileYoutube() 守卫 #watchHold2x()；(3) 与字幕拖拽/查词及多指手势冲突且与按钮显示强耦合：pointerdown 未排除字幕浮层、未校验 pointerId、#watchHold2x() 挂在 hideSubtitleButton 提前返回之后，建议排除字幕浮层、按 pointerId 追踪、与字幕按钮显示解耦。折中最稳妥方案：默认关闭 + 明确文案标注，#1584 合并后用 isMobileYoutube() 独立挂载。
  - Review: 0（get_reviews 返回 []）
  - CI / checks: check_runs total_count 1，typecheck completed/success，2026-12-22T07:50:40Z–07:51:35Z（15:50–15:51 CST），check id 157464293821
  - head sha: 5e77c3046ea7720ab633912090a2884985316a1e
- 与上一轮相比: 无新变化。#1584/#1591 均仍 open、未合并（mergeable_state clean / dirty），updated_at 未变（2026-12-22T07:00:26Z / 07:00:31Z），head sha 未变，各仍 1 条 fishjar 评论（id 7940549669 / 7940551928）、0 review、0 review threads，CI 各 1 条 typecheck completed/success（check id 157464482850 / 157464293821，与上一轮相同）。未通知 Dalton。作者要求的代码修改仍等 Dalton 决定，未擅自改代码或回复作者。两个 PR 仍 open，继续盯守。
