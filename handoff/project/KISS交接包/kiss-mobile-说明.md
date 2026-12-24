# KISS Translator 手机版 YouTube 双语字幕（本地改版）

> 2026-12-22 晚间更新：本快照已修复作者 7 项 P1（`hold2xNoDim` 默认关闭、桌面 Shorts 分流、手机 CC/桥接/ASR 缓存、长按多指/字幕浮层/隐藏按钮解耦），并重新构建最终包。以下为原说明，旧“默认开启”等表述以 `/sdcard/Download/DSH-Go/KISS交接包-独立复核报告.md` 第 10 节为准。

基于 fishjar/kiss-translator v2.2.10（commit fe84184a）本地修改；对应上游 PR #1584（手机版字幕）和 #1591（长按不压暗），作者 7 项 P1 修复后尚未推送。
目标：在 m.youtube.com 手机版网页上也能用双语字幕（预翻译、自填 API Key、AI 断句等原有管线不变）。

## 改了哪些文件

- `src/subtitle/subtitle.js`：字幕 provider 增加 `https://m.youtube.com` 匹配。
- `src/subtitle/youtubeCaptionSource.js`：新增 `isMobileYoutube()`；`activeYoutubePlayer()` 增加手机版播放器容器兜底（ytm-watch/#player/ytm-player 等，要求内含 video）。
- `src/injectors/youtubeBridge.js`：页面桥 `player()` 同样增加手机版容器兜底，字幕轨快照/timedtext 抓取在手机版可用。
- `src/subtitle/YouTubeCaptionProvider.js`：手机版无桌面控制栏时，KISS 标志按钮直接浮在播放器上（同 Shorts 做法）。
- `src/subtitle/youtubePlayerUi.js`：手机版按钮优先插到顶部控制栏 CC 按钮左侧同排（40px、半透明底衬，跟随控制栏显隐），找不到控制栏才回退右下角浮动；控制栏后出现时自动迁移，控制栏被播放器重建冲掉按钮时自动重新插入。菜单改为从顶部按钮向下弹出、靠右对齐，层级拉满并阻止触摸冒泡到播放器点击区，修复菜单「看得见点不动」。隐藏原生字幕时一并隐藏手机版 `.caption-window`。
  - 2026-12-20 修复真机按钮仍回退右下角：实测 m.youtube.com DOM 中控制栏 `#player-control-container` 与 `.html5-video-player` 互为兄弟（不在播放器内部），且 CC 按钮 aria-label 为 `Subtitles/CC turned off`（不含「字幕/Captions」），旧定位两处都没命中。现按真实结构定位：上溯到 `#player-container-id` 后找 `player-top-controls .player-controls-top`，插到 `yt-closed-captions-toggle-button` 包装左侧；兜底依次为设置齿轮 `button.player-settings-icon`、自动播放开关、CC/齿轮按钮本身、右上角按钮簇几何位置，最后才浮动。
  - 2026-12-20 修复顶部栏图标偏上：按钮声明 40px 但未设 `box-sizing: border-box`，加上两侧 padding 实际圆圈约 52px，比同排 CC/齿轮大一圈、顶部更高；容器固定 40px 高且未 `align-self: center`，顶栏更高时顶对齐使图标中心偏上。现按钮 border-box 真 40px（触控区不变）、容器与按钮 alignSelf/verticalAlign 居中、logo 固定 24px `display:block` 不按文字基线排版，与 CC 图标同中心线、大小协调。
  - 2026-12-20 修复菜单层级：菜单宿主原挂在顶部栏按钮容器内，被控制栏层叠上下文困住，z-index 拉满仍被播放器中央暂停/下一个图标盖住，点击与滑动穿透到播放器手势层。现打开菜单时把宿主移到顶层（非全屏挂 `document.body`，全屏挂进全屏元素内部，进出全屏自动迁移），`fixed` 定位贴按钮下方；菜单内点击/滑动阻止冒泡，`overscroll-behavior: contain` + 自身纵向滚动，菜单内上滑不再误推推荐视频。桌面版菜单挂载不变。
- `src/subtitle/BilingualSubtitleManager.js`：双语字幕浮层挂载容器增加手机版兜底；默认底部定位 48px（原字幕位置）；无桌面控制栏时按 48px 控制栏高度估算定位。
  - 2026-12-20 修复字幕不能拖动：真机控制栏 `#player-control-container` 是播放器的兄弟层，整层透明手势区盖在播放器内部的字幕浮层之上，触摸落不到字幕上。现浮层挂到共同祖先 `#player-container-id` 并拉满层级（低于菜单）；拖动复用桌面版原有逻辑并补 pointer 事件统一鼠标/触摸、4px 移动阈值（轻点查词不误伤）、拖动时阻止冒泡到播放器、拖完吞掉随后的 click；`touch-action:none` 防浏览器接管手势。记住位置沿用桌面版设置（`rememberPosition`/`positionRatio` 持久化）；旋转/进出全屏时按比例还原或钳制回画面内。
  - 2026-12-20 菜单点外关闭：菜单打开时监听 document 的 pointerdown/touchstart（capture），点菜单和开关按钮之外直接关闭，点开关按钮本身仍是开关切换不打架；关闭/销毁时移除监听。沉浸式翻译为闭源商业插件，仅参考其公开可见的交互效果（字幕可上下拖、点外关闭），实现为本项目自有代码，未下载/反编译其代码。
  - 2026-12-20 新功能（PR #1591）：长按倍速不压暗。手机版长按 2 倍速时 YouTube 调出整个控制层（`#player-control-overlay.fadein`，含压暗背景、进度条、底部操作）遮挡画面。现监听「手指按住期间倍速跳到 2x」（区分常设 2x），触发后注入 CSS 把控制层背景设透明、内容 opacity 0（只改视觉不拆节点，保留手势层避免长按被取消），并自绘顶部居中「2x »」胶囊标志（同 App）；松手或倍速恢复即还原。开关在字幕大设置靠前位置「长按倍速不压暗（手机版）」（首个设置区、双语显示上方，`hold2xNoDim` 持久化），默认关闭（2026-12-22 按作者 P1 意见并由 Dalton 同意改为 opt-in）；已手动开启的用户存档为 true、保持开，旧存档缺键视为关；开关下方不写说明（按 Dalton 要求）；播放器菜单不加开关（菜单设置是运行时临时覆盖、不持久化，避免记不住）。桌面 Shorts 不启用。
  - 2026-12-20 修复长按闪烁：原先等 `ratechange` 才隐藏控制层，YouTube 已先 `fadein` 显示且带 opacity 过渡，整个 UI 会先闪一下。现改为预隐藏：手指在视频画面区按住静止满 320ms（早于 YouTube 长按识别、晚于正常点按）即先藏控制层，隐藏 CSS 加 `transition: none` 关掉淡出动画，样式提前注入只切 class；进 2x 后正式隐藏无缝接管并显示标志。点按（阈值前松手）、按住移动超 12px（拖动/滑动）、按下点在按钮/进度条/顶部栏/底部操作区、常设 2x 均不预隐藏，正常调控制栏与拖进度不受影响；松手/倍速恢复即还原。
  - 2026-12-20 修复松手闪烁（真机复测仍闪后改方案）：旧版松手后等 `fadein` 移除再恢复，真机仍闪，说明 fadein 时序/压暗层位置与假设不一致。现改为常驻去压暗：开关开启期间一直把控制层各层（`#player-control-container`/`#player-control-overlay`/`.player-controls-content`/顶栏/底栏/进度条区及其伪元素）背景永久透明化，控件本身保留显隐，控制层何时显示都不压暗（同 App 式体验，正常点按调控制栏时视频也不压暗）；长按隐藏控件逻辑保留，松手后固定保持隐藏 800ms 覆盖重新显示窗口，保持期间新点按立即恢复。开关关时撤类完全恢复原生。
- `src/subtitle/captionCacheBackground.js`：字幕缓存来源校验放行 m.youtube.com（与桌面版共用缓存）。
- `src/config/rules.js`：整页翻译规则增加 m.youtube.com，避开播放器与字幕浮层。
- `public/manifest.json`：Chrome 版 web_accessible_resources 增加 m.youtube.com。
- `public/manifest.firefox.json`：补 `browser_specific_settings.gecko.id` = `kiss-translator-mobile@fishjar.github.io`（自用 ID，与官方版区分，避免覆盖/自动更新冲突；strict_min_version 120.0）。此前缺 ID，Nightly 从文件安装报「此扩展似乎已损坏」（Lint: MISSING_ADDON_ID），已修复并经 web-ext lint 验证无此错误。
- `src/subtitle/youtubeMobile.test.js`：新增手机版模拟测试（匹配、播放器定位、按钮浮层、原生字幕隐藏、双语浮层挂载）。

## 手机测试步骤（重要）

正式版 Firefox 安卓只能安装 Mozilla 签名的扩展，这个本地改版没有签名，正式版装不了。必须用 Firefox Nightly：

1. 手机安装 Firefox Nightly（与正式版可共存，数据互不影响）。
2. 把 `kiss-translator-mobile-firefox.xpi` 传到手机（下载目录即可）。
3. Nightly 里打开 设置 → 关于 Firefox Nightly，连点 Firefox logo 五次，出现「调试菜单已启用」。
4. 关闭签名验证（本地包未签名，不关会报「此扩展似乎已损坏」）：Nightly 地址栏打开 `about:config`，搜索 `xpinstall.signatures.required`，改成 `false`。（Mika 在手机上已经改过这一步的话不用重复。）
5. 回到 设置，点「从文件安装扩展」（Install add-on from file），选择该 xpi 文件，确认添加。
6. 在 Nightly 里打开 m.youtube.com，随便开一个带字幕的视频：播放器顶部控制栏 CC 按钮左侧应出现 KISS 标志按钮（找不到控制栏时回退右下角浮动）；双语字幕应自动出现在视频底部（需先在扩展设置里配好翻译服务/API Key，并在场景设置的字幕翻译里勾选该服务；字幕功能默认开启）。
7. 点 KISS 按钮可打开字幕菜单（从顶部向下弹出，开关翻译、切换服务等，开关应可正常触控）。
8. 全屏播放时浮层和按钮应跟随显示。

注意：Nightly 里未签名扩展在浏览器重启后可能被禁用/移除，需要重新从文件安装；这是 Nightly 的限制，不是改版的问题。测试期间建议不要卸载正式版 Firefox 里的官方 KISS，两边互不影响。

构建说明：xpi 是 `--lite` 构建（不含端侧本地 AI 大文件，字幕/网页翻译功能完整），版本号保持 2.2.10 未改。

## 已知限制

- 按钮定位已按实测 m.youtube.com DOM 结构（2025-08 前端，英文界面）重写并用同构 fixture 测试；中文界面 aria-label 文案未实测，但定位优先靠 class/标签名（`.player-controls-top`、`yt-closed-captions-toggle-button`、`.player-settings-icon`），不依赖语言。真机复测待确认按钮进顶部栏及与 CC 的间距对齐。
- 手机版原生 CC 开关状态：CC 按钮带 aria-pressed 且选择器已覆盖其 class，理论上可读；真机未验证，关原生字幕若不能关掉双语浮层，用 KISS 菜单里的开关控制。
- 字幕列表侧边栏在手机版没有挂载位（无桌面版右侧栏），会自动隐藏，不影响浮层字幕。
- ASR（无字幕视频语音转字幕）在手机版未专门适配。
- Shorts 手机版未专门测试。

## 测试情况

见交付报告（新测试、字幕相关套件、全量套件、构建产物检查逐项列出）。
