# KISS Translator 手机版 YouTube 字幕改造 — 完整交接文档

> 交接日期：2026-12-22（Asia/Shanghai）
> 用途：Dalton 更换其他 AI / 开发者继续开发时，先读本文，再看包内 PR 描述稿、补丁与源码。
> 当前状态一句话（2026-12-24 23:20 CST 更新）：作者 7 项 P1 已在本包 `kiss-mobile` 快照中修复并补测，`hold2xNoDim` 已按 Dalton 决定改为默认关闭；最终构建包在 `/sdcard/Download/DSH-Go/kiss-translator-mobile-firefox-hold2x-off-p1-fixed.xpi`。**已推送到 Dalton 的 fork（#1584 `a1bd4bec`、#1591 `e0adfd8f`），并已更新两个 PR 正文、回复作者评论**；2026-12-24 手动真机验收核心项通过（见报告第 11 节）；`pnpm check:pr` 仍未通过。最终状态、测试数字与遗留项见 `/sdcard/Download/DSH-Go/KISS交接包-独立复核报告.md` 第 10–11 节。下文第 1–8 节为修复前快照和当时分析，保留作历史记录；其中“尚未改代码/默认开启”等表述已不代表当前快照。

---

## 1. 项目背景与用户

- 用户：Dalton（不要称呼 Junhao），中文沟通，指令常为短句/语音输入。
- 设备：MEIZU 21（主力机，Flyme/Android）；另有备用 ZTE 手机与电脑。
- 浏览器分工（2026-12-19 定）：Via 为默认浏览器（登录态/cookies 在此）；Chrome 查 Google；**Firefox / Firefox Nightly 用于 YouTube 字幕**；Edge 也装着。四者保留，不迁移登录态。Firefox Nightly 164.0a1（org.mozilla.fenix）由手机端 Agent Mika 于 2026-12-19 安装，并关闭了强制扩展签名验证（`xpinstall.signatures.required=false`），这是安装未签名 xpi 的前提。稳定版 Firefox 即使开调试菜单也不能装未签名包；自签名不可能，只能 Mozilla AMO 签名（有 unlisted 自发布路线，但已选择提 PR 路线）。
- 起因：2026-12-19 Dalton 更新 YouTube App 后，自动翻译对繁体中文及任何语言都不再产出译文，旧的「立即暂停再切换」绕法也失效。
- 需求（硬性）：
  1. 字幕**预翻译/预加载**（不要等字幕出现才翻）；
  2. 能接**自己的 AI 模型 / API Key**；
  3. 偏好**开源、非盈利**；
  4. 手机端可用（接受手机浏览器 + 扩展）。
- 选型过程与结论：
  - 沉浸式翻译：不适合字幕场景，排除。
  - CaptionGo：自带语音识别不准、等字幕出来再翻，排除。
  - 欧路：支持预翻译，但字幕固定不可拖、会挡画面，排除。
  - Dual Subtitles for YouTube、Juxta 随心译、AST 等：桌面扩展，不兼容手机 Edge。
  - **选定 KISS Translator**（作者 fishjar，GPL-3.0）：支持 Firefox for Android 120+、自填 Key、约 90 秒预翻译。2026-12-19 在 Dalton 手机上实测：BBC 仅英文视频显示英上中下双语字幕、预翻译可用、有自有 API Key 入口（接口设置 → 添加 → 网络接口；可见 OpenAI/Gemini/Claude/Ollama/OpenRouter/Custom）。注意：DeepSeek 是 KISS 内置服务，先查完整添加列表再考虑 Custom；DeepSeek 当前模型名 `deepseek-v4-flash`（`deepseek-chat` 已于 2026-07-24 弃用）。Dalton 已在 KISS 里配过 OpenCode Go 服务；曾因「是否禁用」开关打开导致失败。
  - 安全审计（2026-12-19，审计克隆已删除）：v2.2.0 远程规则脚本注入通道在当前源码已修复（订阅规则剥离 injectJs/transStartHook/transEndHook），未发现 eval/遥测；残余风险为扩展权限较宽、Key 存浏览器本地存储。
- 上游不支持 `m.youtube.com`（手机版 YouTube），Dalton 不接受桌面模式凑合，明确要求拉源码改造：KISS 按钮放在原生字幕/CC 位置旁、先打包真机测、测好再提 PR。这就是本项目。

### 相关使用设置（已告知 Dalton，避免重复踩坑）

- 网页整页翻译：Dalton 要**仅手动快捷键触发**（不是完全关掉），他已自行解决，不要再给不存在的设置项。
- 输入框翻译关闭路径：设置 → 输入框翻译 → 「启用输入框翻译」。
- 播放器菜单里的「智能上下文翻译」是运行时覆盖，刷新/换视频重置；持久等价项在字幕设置 → 「增强智能上下文」下拉（两处名称不一致）。
- 字幕/网页翻译建议关 thinking；长文智能上下文 10→20；Max Tokens 8192 足够。
- Firefox Android 扩展自动更新、无关闭开关；手动安装只认签名包，未签名需 Nightly 调试菜单/关签名验证。
- Edge→Firefox 迁移需电脑（Edge Android 不能导出密码，cookies 永不迁移）。

---

## 2. 两个 PR 现状（截至 2026-12-22 18:31 CST 实查）

上游仓库：`fishjar/kiss-translator`；Fork：`DaltonChen6/kiss-translator`（Dalton 于 2026-12-20 约 01:36 CST 创建并授权；此前 Muse 的 GitHub App 无 fork 权限、不能对未安装 App 的上游建 PR，PR 创建是经 Dalton 已登录浏览器完成的）。

### PR #1584 — 手机版 YouTube 字幕

- 链接：https://github.com/fishjar/kiss-translator/pull/1584
- 标题：`feat(subtitle): support m.youtube.com mobile player`
- 分支：`feat/mobile-youtube-subtitles` → 目标 `dev`；Refs #424（移动端适配 issue，2025-11-29 开，作者曾建议桌面模式、对具体方案开放）
- 规模：+1,153 / −64；head sha `44c6e220087618f0b51dccb1fba0e15d831555d3`
- 创建：2026-12-20 01:51 CST
- 状态：open、未合并、非 draft、`mergeable_state: clean`
- 评论 1 条（fishjar，2026-12-22 15:00:26 CST，comment id 7940549669）；正式 review 0
- CI：作者批准后 typecheck 通过（2026-12-22 15:51 CST，check id 157464482850）
- 作者结论：感谢移动端适配与真机验证；修完 4 项 P1 并跑通 `pnpm check:pr` 与字幕单测即可合入。

### PR #1591 — 长按 2x 不压暗

- 链接：https://github.com/fishjar/kiss-translator/pull/1591
- 标题：`feat(subtitle): add no-dim hold-to-2x on mobile player`
- 分支：`feat/mobile-hold-2x-no-dim` → 目标 `dev`；**叠在 #1584 之上（stacked）**，包含 #1584 提交，描述已明说建议 #1584 合并后再合并本 PR、届时只剩一个提交
- 规模：创建时 +1,829 / −63（两提交合计）；长按功能本身 5 文件只加不删 +677/−0；head sha `5e77c3046ea7720ab633912090a2884985316a1e`（远程提交，基于 #1584 分支 44c6e220；本地 amend 记录曾为 6fe4e08d）
- 创建：2026-12-20 12:58–12:59 CST，提的是**最新常驻去压暗版**（Dalton 真机确认可用后明确要求提最新版、别提旧版）
- 状态：open、未合并、非 draft、`mergeable_state: dirty`（等 #1584 合并后 rebase，属预期）
- 评论 1 条（fishjar，2026-12-22 15:00:31 CST，comment id 7940551928）；正式 review 0
- CI：typecheck 通过（2026-12-22 15:50–15:51 CST，check id 157464293821）
- 作者结论：等 #1584 修复合并后基于最新 dev rebase，rebase 时一并调整 3 项 P1。

### 作者评论性质说明

两条评论间隔仅 5 秒、结构完整、带文件行号但行号有小偏差（如 CC 写 L540 实为 L544、#1591 挂载写 L722-727 实为 L826-830），**疑似 AI 辅助 review 后由作者确认发出**；但内容经逐条核实准确（见第 3 节），应按有效 review 处理。该仓库本身明确欢迎 AI 辅助贡献。

### 盯守

原有每小时盯守任务 `kiss-pr-1584-watch` 检查两个 PR，仅在新评论/review、CI 结果、合并/关闭时在侧聊天「KISS 手机版字幕改造」通知 Dalton；两 PR 都合并/关闭后才停。换 AI 后如需继续盯守，请重新建立等价机制。水位记录见包内 `kiss-pr-1584-state.md`。

---

## 3. 作者 7 项 P1 与核实结论（2026-12-22 逐条对照代码验证）

**总览：7 项全部属实或机制属实，没有一条是作者看错代码。** 其中 #1591 a、b 实际危害被略微放大（设计取舍/低影响），其余 5 项是真 bug。作者 review 靠谱，甚至指出 PR 自己注释已写明但实现没跟上的矛盾（CC 兄弟节点）。无需反驳任何条目；仅 #1591 a 可协商折中。

### PR #1584 四项

#### a. 桌面版 Shorts UI 回归 —— ✅ 属实，必须改

- 作者要点：现在用「非桌面控制栏」反推移动端会误伤桌面 Shorts，建议显式用 `isMobileYoutube()` 按 hostname 分流，并抽统一 helper 复用。
- 证据：`YouTubeCaptionProvider.js:539-543` 桌面 Shorts 无 `.ytp-right-controls`，传入 `player`（`.html5-video-player`）；`youtubePlayerUi.js:462` 用 `desktop = ytControls.matches(CONTROLS_SELECTOR)` 反推，Shorts 被判「非桌面」走移动端分支。dev 原行为（约 L156）对 `.html5-video-player` 给 36px 右下角悬浮按钮；PR 版改 40px 圆形按钮（L518-544），且先经 `#mobileSearchRoot`（L321-337）在桌面 Shorts 找不到移动端顶部栏、回退整个 `document`，再由 `#mobileTopBarAnchor`（L354-413）在全文档找 CC/齿轮或按几何找右上角按钮簇做锚点。
- 影响：所有桌面版（www.youtube.com）Shorts 用户。按钮落位不可预测（可能插到页面别处 CC/设置旁或右上角按钮簇前）；找不到锚点才回退右下角，但尺寸/样式已变。字幕功能本身不受影响，是 UI 回归。
- 修法：按 hostname 显式分流（作者方案），`isMobileYoutube()` helper 已存在（见下）。

#### b. 桥接注册漏 m.youtube.com —— ✅ 属实，一行修复，必须改（影响有兜底）

- 作者要点：遗漏 `src/libs/youtubeBridgeRegistration.js` 的 document_start 桥接注册，matches 要补 `https://m.youtube.com/*`。
- 证据：`src/libs/youtubeBridgeRegistration.js:33` `matches: ["https://www.youtube.com/*"]`，PR 未动此文件；PR 对 `public/manifest.json` 只在 `web_accessible_resources` 加了 m 域名（L39-40），不是 content script 注册。
- 影响：m.youtube.com 无法 document_start 预注册主世界桥接，首屏 `timedtext` 请求可能赶在注入前漏拦截。但该文件 L8 注释写明有前台注入兜底（`injectJs`），字幕还有主动抓取链路，真机字幕照常——所以一直没被发现。影响是「首屏拦截时机不可靠」，非功能全坏。

#### c. 手机版原生 CC 按钮查不到 —— ✅ 属实，必须改

- 作者要点：手机版原生 CC 按钮查不到（控制栏与播放器是兄弟节点），要按移动端控制栏根节点找。
- 证据：`YouTubeCaptionProvider.js:544` `player.querySelector(YT_SUBTITLE_BUTTON_SELECTOR)`，而手机版 `player` 是 `.html5-video-player`（`youtubeCaptionSource.js:23-26` 候选首位），CC 在兄弟节点 `#player-control-container` 里。PR 自己注释已写明（`youtubePlayerUi.js:27-34`），按钮注入那边也做了 `#mobileSearchRoot` 上溯查找，唯独 provider 没跟上。同类问题 L816（`enableCc` 点 CC）、L1018-1020（`#isYtSubtitleEnabled`）。
- 影响：所有 m.youtube.com 用户。原生 CC 开关联动失效：CC 关着双语字幕照样显示（找不到按钮返回 true）、「首次 CC 关闭则停抓取」（L551-556）永不触发、需程序化开 CC 时点不到。反过来说这也是 Dalton 真机没觉得有问题的原因——字幕一直显示，只是与原生开关脱钩。
- 修法：复用已有移动端控制栏根节点查找。

#### d. ASR 缓存后台拒绝移动端 —— ✅ 属实，二选一必须做

- 作者要点：ASR 缓存后台校验只放行 www.youtube.com，移动端被拒绝，要放行 m.youtube.com（或移动端暂隐藏 ASR 入口）。
- 证据：`src/subtitle/asr/cacheBackground.js:10-17` `youtube()` 硬编码 `url.origin === "https://www.youtube.com"`；L83-91 sender 非 www 直接 `port.disconnect()`，L108 授权校验同样过不了。佐证是疏漏：普通字幕缓存 `captionCacheBackground.js` 本 PR 已放行 www+m 两 origin，唯独 ASR 漏了。移动端也无隐藏 ASR 入口逻辑（asr/ 目录无 `isMobileYoutube` 判断）。
- 影响：仅 m.youtube.com 上用 ASR（语音识别字幕）者，缓存读写被后台断开、ASR 缓存完全不可用；不用 ASR 不受影响。作者写 Chrome/Edge 移动端，代码层面 Firefox 安卓同样中招。
- 修法：放行 m 域名（一行）或隐藏入口，二选一。建议放行。

#### 附：统一 `isMobileYoutube()` helper —— 合理，且已有一半

`youtubeCaptionSource.js:12-18` 已有此 helper（按 hostname 判断、接受 href 参数），provider 也在用；没用上的是 `youtubePlayerUi.js`（靠反推）与 `cacheBackground.js`（硬编码 origin，后台可传 sender.url 给 helper）。把已有 helper 用全即可根治 a 与 #1591 b，成本低。

### PR #1591 三项

#### a. 默认开启 + 常驻全局去压暗超出开关语义 —— ✅ 属实，但属设计取舍（待 Dalton 决策）

- 作者要点：`hold2xNoDim` 默认开启 + 常驻全局去压暗超出开关语义，普通点按控制栏也没压暗、浅色画面下图标难辨认；建议去压暗只在长按阶段生效，或默认关闭（opt-in）、移到靠后实验/移动端分组并在文案说明。作者折中最稳妥方案：默认关闭 + 明确文案，#1584 合并后用 `isMobileYoutube()` 独立挂载。
- 证据：`src/config/setting.js:236` `hold2xNoDim: true`；`youtubePlayerUi.js:639-643` `#syncNoDim` 常驻给 `html` 挂 `kiss-yt-no-dim` 类，L660-685 对 9 个控制层及伪元素 `!important` 清空背景/渐变/阴影，不限长按阶段。文案只有「长按倍速不压暗（手机版）」（`i18n.js:5856`），未说明普通点按也不压暗。代码注释自承「亮画面下控件……可读性一般足够」。
- 影响：所有 m.youtube.com 用户（默认开），普通点按唤出控制栏无压暗遮罩，浅色画面白色图标/进度条辨认度下降。这是为修「松手闪烁」采用常驻去压暗的直接代价；Dalton 真机确认无闪，代价即此条。
- 冲突点：**默认开 + 开关靠前是 Dalton 明确要求**（见第 5 节），与作者默认关建议冲突，须 Dalton 拍板。
- 建议折中（已向 Dalton 提出，待确认）：**保留默认开与开关位置，改成去压暗只在长按阶段生效**（含预隐藏/松手保持窗口），普通点按恢复原生压暗。风险：松手闪烁可能复发，必须真机复测；若复发，再与作者协商文案说明 + 保留常驻，或接受默认关。

#### b. 误伤桌面版 Shorts —— ⚠️ 机制属实，实际危害小

- 作者要点：同样误伤桌面 Shorts，建议 `isMobileYoutube()` 守卫 `#watchHold2x()`。
- 证据：`youtubePlayerUi.js:829-830` `desktop` 反推 false 时调用 `#watchHold2x()`，会给桌面 Shorts 挂 `kiss-yt-no-dim` 类并装 8 个 document capture 监听（pointerdown/touchstart/pointermove/touchmove/pointerup/pointercancel/touchend/touchcancel，L749-778）。
- 但去压暗/预隐藏样式选择器全是移动端专属 ID/class（`#player-control-container`、`.player-controls-*` 等，L660-699），桌面 Shorts DOM 无这些元素，样式空转、无可见效果。残余风险仅桌面 Shorts 按住鼠标且倍速恰跳 1.9–2.1 时多出自绘「2x »」胶囊，属边缘场景。
- 判定：部分属实，「误伤」言过其实。修 #1584 a 时顺带加守卫即可，不必单独当 P1。

#### c. 字幕拖拽/查词、多指手势冲突 + 与按钮显示耦合 —— ✅ 属实（三小项全中），建议改

1. **未排除字幕浮层**：`#onHoldPointerDown`（约 L496-515）只排除 `.kiss-subtitle-controls, #kiss-subtitle-menus` 与按钮/进度条/顶部栏，未排除字幕浮层 `.kiss-caption-container/.kiss-caption-window`（`BilingualSubtitleManager.js:256,288`，浮层在播放器容器内、pointerEvents auto）。按住字幕静止满 320ms 触发预隐藏控制层；拖拽移动超 12px 会取消预隐藏，所以「先按住停顿再拖」或长按查词选词时会先藏控制层、松手恢复。
2. **无 pointerId 追踪**：`#holdPointer` 是布尔值，`#onHoldPointerUp` 不校验来源。多指时第二根手指抬起即结束状态，第一根还按着也退出预隐藏/2x 标志，且之后 ratechange 因 `holdPointer=false` 不再补触发。
3. **与按钮显示强耦合**：`youtubePlayerUi.js:826-830` `hideSubtitleButton === true` 时在 `#watchHold2x()` 前提前返回；`removeToggleButton` 还调 `#unwatchHold2x()`（L984）。用户隐藏字幕按钮后长按不压暗彻底失效，与开关设置无关。
- 影响：体验级——控制层误藏一瞬、多指标志提前消失、隐藏按钮用户功能全失；不影响字幕翻译本身。
- 修法明确：排除浮层选择器、记 pointerId、挂载与按钮显示解耦。

### 必须改 / 可商量汇总

- **必须改**：#1584 a、b、c、d；#1591 c。b、d 一行级；a 与 #1591 b 同一 `isMobileYoutube()` 守卫一并解决。
- **可商量**：#1591 a 产品取舍（需 Dalton 决定）；#1591 b 危害小顺手修。
- 无需反驳作者任何条目。

---

## 4. 代码结构与关键实现

本地代码：`kiss-mobile/`（包内源码快照，基于上游 v2.2.10，commit `fe84184a`；注意包内工作树为 dev 基线 + 未提交的合并改动状态，两个功能分支另以 patch 形式保存，完整历史在 fork 远程，见第 9 节）。上游基线版本 v2.2.10（2026-12-19 发布）。

### 4.1 手机版字幕（#1584）

- `src/subtitle/subtitle.js`：字幕 provider 增加 `https://m.youtube.com` 匹配。
- `src/subtitle/youtubeCaptionSource.js`：新增 `isMobileYoutube()`（L12-18，按 hostname）；`activeYoutubePlayer()` 增加手机版播放器容器兜底（ytm-watch/#player/ytm-player 等，要求内含 video）。
- `src/injectors/youtubeBridge.js`：页面桥 `player()` 同样增加手机版容器兜底，字幕轨快照/timedtext 抓取在手机版可用。
- `public/manifest.json` 等：`web_accessible_resources` 加 m 域名（注意：桥接注册 matches 漏加，即 P1 b）。
- `src/subtitle/captionCacheBackground.js`：普通字幕缓存后台已放行 www+m 两 origin（ASR 那份漏了，即 P1 d）。
- `src/subtitle/YouTubeCaptionProvider.js`：provider 主逻辑；手机版按钮注入、原生字幕隐藏等。已知问题：CC 查找在 player 内（P1 c）、Shorts 反推入口（P1 a）。
- `src/subtitle/youtubePlayerUi.js`：播放器 UI 核心（KT 按钮、菜单、长按不压暗都在此）。关键真机结论：
  - **真实 DOM**：m.youtube.com 控制栏 `#player-control-container` 与 `.html5-video-player` 互为**兄弟节点**（不在播放器内部）；顶部栏为 `#player-container-id` 下 `player-top-controls .player-controls-top`；CC 为 `yt-closed-captions-toggle-button` 包装，aria-label 是 `Subtitles/CC turned off` 一类（不含「字幕/Captions」，早期按 aria-label 查 CC 必然失败）。
  - **KT 按钮位置**：顶部控制栏内、原生 CC 左侧同排，40px、半透明底衬、跟随控制栏显隐；找不到控制栏才回退右下角浮动；控制栏后出现自动迁移，被播放器重建冲掉自动重新插入。兜底顺序：设置齿轮 `button.player-settings-icon`、自动播放开关、CC/齿轮按钮本身等。图标对齐已修（40px border-box、垂直居中、24px logo），Dalton 2026-12-20 约 01:22 CST 确认 fine。
  - **菜单**：从顶部按钮向下弹出、靠右对齐；菜单 host 移到顶层/全屏元素解决层级与触摸穿透（早期「看得见点不动」）；阻止触摸冒泡到播放器点击区；**点空白关闭**已实现。
  - **字幕可拖**：双语浮层移到手势层之上，触摸拖动可用。
  - **隐藏原生字幕**：双语 overlay 显示时隐藏原生 captions，含手机版 `.caption-window`。⚠️ **全屏隐藏原生字幕逻辑没有坏**（Dalton 2026-12-20 00:11 CST 明确纠正： apparent overlap 是截图假象），**不要改这段逻辑**。
- 新增测试：`src/subtitle/youtubeMobile.test.js`（手机模拟用例；#1584 时 7/7，后随长按用例增至 18/18）。

### 4.2 长按 2x 不压暗（#1591）

需求来源：Dalton 2026-12-20 11:21 CST 要求长按临时 2 倍速时不要压暗/调出整个控制层（像 App 那样只留 2x 标志），并**反复强调必须有开关让用户自由选择**；11:56 CST 定开关放字幕设置靠前处、默认开启。YouTube 本身无此设置，故在插件实现。

- 开关：`hold2xNoDim`，`src/config/setting.js:236` 默认 `true`；旧存档缺键视为开，已手动关（存 `false`）保持关。设置 UI 在 `src/views/Options/Subtitle.js` 字幕设置页首个设置区（双语显示上方），文案「长按倍速不压暗（手机版）」含 7 种语言（`src/config/i18n.js`）。关闭时行为与原版完全一致。
- 检测：pointer 按住 + ratechange 跳到 1.9–2.1（从下方跳入）；常设 2x 时点按调控制栏不受影响。
- 防进入闪：手指静止按住满 **320ms 预隐藏**控制层（早于 YouTube 长按倍速识别），隐藏样式带 `transition: none`，避免 fadein 先闪一帧。正常点按（阈值前松手）、拖动/滑动（移动超 12px 取消）、按下点在按钮/进度条/顶部栏均不受影响。
- 标志：长按期间顶部中央自绘「2x »」胶囊，字幕保持显示。
- 只改视觉（opacity/背景透明），不拆节点、不改 `display`/`visibility`，保留手势层触摸目标。
- 迭代史（重要，勿回退）：
  1. 第一版无预隐藏：功能可用，控制层先闪一下。
  2. 320ms 预隐藏版：Dalton 视频确认**进入不闪，松手闪**。
  3. 等 fadein 移除再恢复版：松手仍闪（Dalton 12:27 CST「没有用啊，还是会这样」）。
  4. **当前版（已提 PR）**：开关开启期间**常驻去压暗**（`kiss-yt-no-dim` 类永久透明化控制层各层背景/渐变，控件本身保留显隐）+ 松手后**固定保持隐藏 800ms** 覆盖重新显示窗口，保持期间新点按立即恢复。Dalton 2026-12-20 约 12:53 CST 真机确认可用（进/松手均无闪）。
- 已知问题即 P1 #1591 a/b/c（常驻去压暗语义、Shorts 守卫、手势冲突/耦合），见第 3 节。

---

## 5. 用户硬性要求（接手者必须遵守）

1. **全屏隐藏原生字幕逻辑没坏，不要改**（截图假象，Dalton 明确纠正过）。
2. **长按不压暗开关必须有、放字幕设置靠前、默认开启**（Dalton 三次强调开关、明确默认开）。与作者建议冲突时先问 Dalton，不要擅自改默认关。
3. **提最新版，别提旧版**；提交前确认分支为真机验证过的版本。
4. **符合作者要求**（见第 7 节）：目标 `dev`、单主题、中文注释优先、Conventional Commits、跑 `pnpm check:pr` 与相关单测、填 PR 模板。
5. **真机验证后再提/再声称修好**；交付可安装包前把安装路径也测完（曾因 xpi 缺扩展 ID 真机报损坏被 Dalton 指出「能做的测试全部做完」）。声称行为修复须有真机确认，不能只靠单测。
6. 作者要求改代码时**先报 Dalton 决定，不要擅自回复作者或改代码**（本次 7 项即如此处理；Dalton 已要求先核实真伪，核实结论见第 3 节，改法待他拍板）。
7. 注释要做好：非显而易见逻辑写中文注释说明意图（上游 AGENTS.md 要求）。
8. 沟通：中文、直接、给实查证据；Dalton 说「详细调查」就深挖并明说查不到的部分；不要长篇讲原理；语音碎片忽略、按上下文还原。搜索永不用百度（Google/Bing）。
9. 密码/Secret 只走安全填写，不经聊天传递；不要把任何 token/Key 写进代码、文档或 PR。

---

## 6. 构建 / 打包 / 安装

- 构建形态：**lite 构建**（上游 lite 变体，显示名「简约翻译 Lite」，去掉本地 AI 模型文件，xpi 约 2.9MB）。完整源码 zip 约 9.4MB（`kiss-translator-mobile.zip`，早期交付版，注意可能不是含长按最新版，以分支/patch 为准）。
- Firefox xpi 必须带扩展 ID 才能从文件安装：自用 ID `kiss-translator-mobile@fishjar.github.io`（2026-12-19 晚真机安装报 MISSING_ADDON_ID 后补加）。**该 ID 仅自用打包，PR 里已排除，不要带进上游提交。**
- 安装：Firefox Nightly 安卓，关强制签名验证（`xpinstall.signatures.required=false`），从文件安装 xpi。稳定版 Firefox 不能装未签名包。
- 打包前过官方 lint/清单完整性检查；manifest 改动注意区分 `web_accessible_resources` 与 content script 注册 matches（P1 b 教训）。
- 本地环境注意：原开发机**无 pnpm**，完整 `pnpm check:pr` 未能整跑（PR 描述已如实注明）；接手者应装 pnpm 后补跑。包管理器版本见源码 `.pnpm-version` / `package.json`。

## 7. 测试状态

- 字幕目录单测：41 套件 **875/875 通过**（含长按新增 4 用例；`youtubeMobile.test.js` 单独 18/18）。#1584 提交时字幕单测 871/871。
- 改动文件 Prettier `--check` 与 ESLint 通过；`test:file-translation-imports` 3/3、`test:icons-gen` 25/25 单独通过。
- 完整 `pnpm check:pr`：**未整跑**（无 pnpm），子步骤已单独通过——这是作者要求补跑的项。
- CI：两 PR typecheck 均已通过（2026-12-22 15:51 CST）。
- 真机：MEIZU 21 + Firefox Nightly，#1584 各项与 #1591 当前版均 Dalton 确认可用（时间见时间线）。改 P1 后须重新真机验证，尤其 #1591 a 若改长按阶段去压暗，松手闪烁须复测。

## 8. 上游贡献规则摘要（2026-12-20 约 01:34 CST 核查）

- CONTRIBUTING 英文；注释说明意图、**中文注释优先**（AGENTS.md）；PR 模板双语；无 CLA；Contributor Covenant。
- AI 辅助贡献明确欢迎，但提交者须理解每一行并本地验证。
- PR 必须目标 **`dev`**（永不 master），分支 `feat/<desc>`，**单主题**（长按不压暗因此单独成 #1591、未塞进 #1584），不手动 bump 版本/不带 build/tmp 产物，跑 `pnpm check:pr` + 相关测试，Conventional Commits，填模板。
- CI `pr-typecheck.yml` 对目标 dev 的 PR 跑 tsc + 翻译回归；首次贡献者 workflow 需维护者批准（两 PR 已获批并通过）。
- 格式：Prettier printWidth 80、双引号、分号、2 空格、trailingComma es5；ESLint 零警告。
- 作者合并外部 PR 快（中位 <1 天，50/57 在 3 天内，首回通常当天；约 6 天一版，v2.2.10 于 2026-12-19）。本次因作者 12-20 凌晨下线积压，12-22 才批量回复。

## 9. 完整时间线

- **2026-12-19 白天**：YouTube App 自动翻译失效；选型排查（沉浸式/CaptionGo/欧路/桌面扩展排除）；Mika 在 Dalton 手机装 Firefox + KISS 并验证双语+预翻译+自有 Key；KISS 源码安全审计。
- **2026-12-19 下午**：上游不支持 m.youtube.com，Dalton 要求自改。本地建 `kiss-mobile/`（v2.2.10 基线）：m 域名匹配、ytm-* 回退、浮动按钮、双语 overlay 隐藏原生字幕；约 16:11 CST 交付 zip/xpi/说明。
- **2026-12-19 晚**：真机迭代——字幕首测可用；浮动按钮菜单不可用，要求按钮到顶部栏 CC 旁；aria-label 查 CC 失败，查明真实 DOM（兄弟节点 + `Subtitles/CC…`）；依次修按钮位置（CC 左侧）、菜单层级/触摸穿透、点空白关闭、字幕可拖、图标对齐。xpi 缺扩展 ID 安装失败，补自用 ID。Dalton 纠正全屏隐藏原生字幕未失效（截图假象）。
- **2026-12-20 约 01:22 CST**：Dalton 确认图标对齐 fine（「Okay, I think you did a really great job」）。
- **2026-12-20 约 01:34–01:52 CST**：核上游贡献规则；Dalton fork 并授权；提交 **PR #1584**（dev，Refs #424，+1,153/−64），CI 待批准。Dalton 把盯守频率由 3 小时改为每小时。
- **2026-12-20 上午**：网页翻译手动触发（Dalton 自行解决）、输入框翻译、智能上下文设置答疑。
- **2026-12-20 11:21–12:53 CST**：长按 2x 不压暗需求（开关必备、靠前、默认开）；三版迭代（进入闪→预隐藏修进入、松手闪→等 fadeout 仍闪→常驻去压暗+800ms 保持）；Dalton 确认最新版可用，要求立刻按作者要求提最新版。
- **2026-12-20 约 12:59 CST**：提交 **PR #1591**（stacked on #1584），CI 待批准。
- **2026-12-21 晚**：Dalton 问作者为何不回；实查作者自 12-20 约 01:53 CST 后约 43 小时无公开活动（自己 #1585 未合、十余 PR 排队），系整体暂停非针对 Dalton；已向 Dalton 说明。
- **2026-12-22 15:00 CST**：fishjar 两 PR 各评论一条（7 项 P1，疑似 AI 辅助）；**15:51 CST** 两 PR CI typecheck 通过。Dalton 已获通知，未改代码、未回复作者。
- **2026-12-22 18:38 CST**：Dalton 要求先核实 bug 真伪；逐条核实结论：全部属实/机制属实（第 3 节）。
- **2026-12-22 18:44 CST**：Dalton 决定更换 AI 开发，要求完整交接包（本文档）。

## 10. 交接包文件清单

包名：`KISS交接包.zip`。内容：

| 文件 | 说明 |
|---|---|
| `KISS交接文档.md` | 本文档 |
| `调查结论-作者7项P1核实.md` | 7 项 P1 逐条核实原文（与本文第 3 节一致，独立成文便于转发） |
| `kiss-mobile/` | 源码快照（排除 `node_modules/`、`build/`、`.local-ai-build/`、`tmp/`、`.env`；含未提交工作树改动，即 dev 基线 + 两功能合并状态，`git status` 可见 13 个修改文件 + 新增 `youtubeMobile.test.js`） |
| `kiss-mobile-youtube-pr.patch` | #1584 补丁备份（约 69KB） |
| `kiss-hold2x.patch` | #1591 补丁备份（约 32KB） |
| `kiss-pr-body.md` | #1584 PR 描述稿 |
| `kiss-hold2x-pr-body.md` | #1591 PR 描述稿（已更新真机确认与 stacked 说明） |
| `kiss-mobile-说明.md` | 早期本地改版说明（文件级改动记录，注意部分状态已被 PR 取代） |
| `kiss-translator-mobile-firefox.xpi` | lite 构建 xpi（约 2.8MB，含自用扩展 ID，可在关签名验证的 Firefox Nightly 从文件安装；为 2026-12-20 交付版） |
| `kiss-pr-1584-state.md` | PR 盯守水位记录（状态/评论/CI 实查流水） |

未打包：`kiss-translator-mobile.zip`（9.4MB 早期源码包，与 `kiss-mobile/` 快照重复）；`node_modules`（重装即可）；`.env`（可能含敏感配置，刻意排除）；Dalton 的 API Key/token（从未写入文件）。

恢复开发建议：从 fork `DaltonChen6/kiss-translator` 克隆并切到对应 feat 分支（完整 .git 约 52MB、bundle 约 50MB，体积过大未打包）；或直接用快照 + patch 对照。注意快照工作树与分支提交可能不完全一致，**以 fork 远程分支（PR head sha 见第 2 节）为提交真相**，本地快照为参考。

## 11. 下一步建议清单（按优先级）

1. **等 Dalton 拍板 #1591 a**：推荐折中「保留默认开+开关靠前，去压暗只在长按阶段（含预隐藏与松手保持窗口）生效」，普通点按恢复压暗；真机复测松手闪。若 Dalton 坚持常驻去压暗，则回复作者说明默认开由来与文案补充方案；若接受默认关，按作者方案移分组+文案。
2. **修 #1584 四项**（作者明说修完可合）：① `isMobileYoutube()` hostname 分流根治 Shorts 回归（顺带 #1591 b 守卫）；② `youtubeBridgeRegistration.js` matches 补 `https://m.youtube.com/*`；③ CC 查找改走移动端控制栏根节点（连同 L816、L1018-1020）；④ ASR `cacheBackground.js` 放行 m origin。补/改单测覆盖桌面 Shorts、移动 CC、ASR origin。
3. **修 #1591 c 三小项**：pointerdown 排除 `.kiss-caption-container/.kiss-caption-window`；pointerId 追踪；`#watchHold2x()` 与 `hideSubtitleButton` 解耦独立挂载。补单测（多指、字幕浮层按下、隐藏按钮仍生效）。
4. **装 pnpm 补跑完整 `pnpm check:pr`** + 字幕单测 + Prettier/ESLint；更新两 PR 描述 checklist（如实勾选）。
5. **真机回归**（MEIZU 21 / Firefox Nightly）：m.youtube.com 双语字幕、KT 按钮位置/菜单/拖拽、原生 CC 联动、长按进/松手无闪、普通点按压暗（按第 1 条决策）、桌面 Shorts 按钮落位（桌面浏览器验证）。打包 xpi 带自用 ID、过 lint 后再发 Dalton 测；**Dalton 确认后再推送**。
6. **推送与回复作者**：先推 #1584 分支更新并简短回复（逐项说明修法，中文或双语，一句式简洁为 Dalton 偏好但 PR 回复需说清）；#1584 合并后 rebase #1591 到最新 dev 再推。不要擅自合并；回复前经 Dalton 确认。
7. **继续盯守**两 PR 至合并/关闭；合并后确认发版版本，提醒 Dalton 可切回官方版并留意开关默认值最终形态。
8. 长期：若上游合并，本地自用 ID/lite 包使命结束；未合并前 Dalton 日常继续用当前 xpi，勿因改 P1 影响他现用版本（新包真机确认前不替换）。

---

*本文由 Muse 于 2026-12-22 根据对话记录、工作文件与实查结果整理。所有 PR 状态以 GitHub 实时页面为准；代码行号以 2026-12-22 本地分支为准，rebase 后可能漂移。*
