# KISS 交接包独立复核报告

- 复核对象：`/sdcard/Download/kt翻译插件开发/KISS交接包.zip`
- 外层压缩包 SHA-256：`6e38a25ead086e9473c9441fe5c6ffb252d9dde97e9b07aa0020908a4b1574ee`
- 解压位置：`/sdcard/Download/kt翻译插件开发/KISS交接包/`
- 复核时间：2026-12-22（Asia/Shanghai）
- 复核环境：Node v24.22.1、pnpm 9.14.4，对外部事实另查 GitHub、DeepSeek 官方文档

## 0. 一句话结论

交接包描述的主体状态真实：源码快照、两个补丁、交付 xpi 以及 GitHub 上的两个 PR 状态基本对得上，作者提出的 7 项 P1 在代码里也全部成立。但包里有几处不能直接采信：PR #1584 描述里的 `pnpm check:pr` 通过勾选不实，#1584 的 `youtubeMobile` 用例数写错，DeepSeek 当前模型名写旧了，两个 PR 描述都仍声称桌面版行为未变，`.env` 的排除理由站不住，安全审计“未发现 eval”的表述也过于绝对。

> **更新（2026-12-22 22:10 CST；2026-12-24 23:20 CST 补记）**：作者 7 项 P1 已在本交接包快照中修复并补测，`hold2xNoDim` 已按 Dalton 决定改为默认关闭；最终构建包、补丁、测试数字和遗留项见第 10 节。**2026-12-24 已推送到 Dalton 的 fork**（#1584 `a1bd4bec`、#1591 `e0adfd8f`），并已更新两个 PR 正文、回复作者评论；手动真机验收结果见第 11 节。

## 1. 覆盖与方法

- 压缩包共 1425 个文件、约 21.5 MB；文本约 46 万行。xpi 另外解包，内部 71 个文件、约 8.9 MB。
- 全部文件都做了全量扫描/对照；核心文档、PR 稿、两个补丁、移动字幕与设置相关源码/测试、清单和 xpi 做了逐行精读。
- 用上游 `fishjar/kiss-translator` 的真实 Git 数据做了三方对照：
  - v2.2.10 标签 `fe84184a` + 两个补丁 = 交接包快照（唯一额外差异是自用扩展 ID）。
  - 上游 `6dd7ef7` + 两个补丁 = 真实 PR #1591 head（逐文件完全一致）。
  - PR 远程状态、head SHA、评论、CI check run 均已实时核对。
- 限制：部分超大测试文件和生成文件（如 `pnpm-lock.yaml`、部分 `views`/`libs` 测试）没有做到逐字语义通读，只做了全量行扫描、断言/用例名核对或实际执行；下文列出的结论都有代码位置或实跑结果。

## 2. 已核实为真的部分

1. 源码快照不是凭空写的：
   - 快照 = `fe84184a` + `kiss-mobile-youtube-pr.patch` + `kiss-hold2x.patch`，逐文件比较只多出 `public/manifest.firefox.json` 的自用 gecko ID `kiss-translator-mobile@fishjar.github.io`，与交接文档第 10 节一致。
2. 两个补丁能精确复原真实 PR：
   - 在 `6dd7ef7` 上套两个补丁后，与 PR #1591 head `5e77c304...` 完全相同。
   - #1584 head 为 `44c6e220...`，#1591 分支包含 #1584 提交，确为 stacked。
3. GitHub 元数据全部对得上：
   - #1584：open、非 draft、`mergeable_state: clean`、+1153/−64、10 个文件；评论 id `7940549669`（2026-12-22T07:00:26Z）；0 个 review；typecheck 检查 `157464482850` 成功。
   - #1591：open、非 draft、`mergeable_state: dirty`、+1829/−63、13 个文件；评论 id `7940551928`（2026-12-22T07:00:31Z）；0 个 review；typecheck 检查 `157464293821` 成功。
   - 两个 PR 的标题、目标分支 `dev`、head SHA、创建时间都与文档一致。
4. 作者提出的 7 项 P1 在代码层面全部成立或机制成立：
   - 桌面 Shorts 被 `!ytControls.matches(".ytp-right-controls")` 误判成移动端（`YouTubeCaptionProvider.js:538-543` + `youtubePlayerUi.js:829-830`）。
   - `youtubeBridgeRegistration.js:33` 的 `matches` 仍只有 `https://www.youtube.com/*`。
   - 手机版 CC 在 `#player-control-container`，provider 的 `player.querySelector`（544、816、1018 行）查不到；`#isYtSubtitleEnabled` 找不到按钮时返回 true，和它自己的 JSDoc 也相反。
   - ASR 缓存后台只允许 `www.youtube.com`（`asr/cacheBackground.js:10-17`），移动端被拒。
   - `hold2xNoDim` 默认 true；`#syncNoDim` 常驻挂 `html.kiss-yt-no-dim` 并永久清 9 层控制层背景；桌面 Shorts 也会进 `#watchHold2x`。
   - `#onHoldPointerDown` 没排除 `.kiss-caption-container/.kiss-caption-window`；`#holdPointer` 是布尔值，未只追踪一个 pointerId；`hideSubtitleButton` 为 true 时 `injectToggleButton` 提前返回，`removeToggleButton` 还会 `#unwatchHold2x()`，隐藏按钮即彻底关闭长按功能。
5. 测试数量中这三个是真的（补齐 `.env` 后实测）：
   - `src/subtitle`：41 个套件、875 个测试全过。
   - PR #1584 的 `src/subtitle`：41 个套件、871 个测试全过。
   - `youtubeMobile.test.js` 在快照：18/18；在 #1584 PR head：14/14。
   - `test:file-translation-imports` 3/3、`test:icons-gen` 25/25；TypeScript `tsc --noEmit` 通过；改动 JS 文件 Prettier/ESLint 通过。
6. xpi 与快照一致：
   - 解包 71 个文件、约 8.9 MB，版本 2.2.10，带自用扩展 ID，包含 `hold2xNoDim`/`kiss-yt-no-dim`/`m.youtube.com`，不含 local-ai、onnx、wasm、模型等大文件，确为 Lite 包。
   - `web-ext lint`：0 errors、30 warnings（有 `DANGEROUS_EVAL` 等，见第 3 节）。
7. 安全结论中“订阅规则剥离 injectJs/transStartHook/transEndHook”属实（抓取、旧缓存、合并三处都有剥离）；没有发现遥测上报、绑定到用户私人的 API Key。

## 3. 不应直接采信/需要更正的结论

### 3.1 PR #1584 的 `pnpm check:pr` 通过声明不实

`kiss-pr-body.md:33,46`（以及 GitHub 上 PR #1584 的实际正文）写了本地 `pnpm check:pr` 通过并勾选；`KISS交接文档.md:206,212` 却说原开发机没有 pnpm、完整检查未跑，`kiss-hold2x-pr-body.md:35` 也写未跑。三处互相矛盾。

我在真实 PR #1584 head 上补跑（pnpm 9.14.4，含 `.env`）：
- `build:web` 成功；
- 随后 `build:rules` 失败：`ERR_MODULE_NOT_FOUND: src/config/rules`（`src/rules.js` 的无扩展名 import）；
- 同样的失败在未改动的上游 `6dd7ef7` 基线上也存在，Node 24、Node 20 都复现。这是上游/工具链已有问题，不是 PR 新增，但足以说明 **“已在本地通过 check:pr” 不可复现**，也支持交接文档“未整跑”的说法。作者要求提交前补跑完整检查，目前直接在快照上跑不了。

另：CI 的 `typecheck` 只跑 `tsc` + 翻译回归（`.github/workflows/pr-typecheck.yml`），并不跑字幕 875 例，绿色 CI 不能证明 `check:pr` 或字幕测试通过。

### 3.2 “#1584 时 youtubeMobile 7/7”错误

`KISS交接文档.md:166` 写“#1584 时 7/7”。实际 #1584 head 的 `youtubeMobile.test.js` 是 **14/14**；在 #1591 加 4 个长按用例后才变成 18/18。已实际运行确认。

### 3.3 DeepSeek 当前模型名写旧了

`KISS交接文档.md:25` 写“DeepSeek 当前模型名 `deepseek-v4-flash`”，但：
- 仓库内置预设 `src/builtin-plugins/presets.js` 的 DeepSeek 模型是 `deepseek-flash`；
- DeepSeek 官方文档现在写“Use `deepseek-flash` as the model name”，并说明旧名 `deepseek-v4-flash` 虽仍被接受，但对应模型已退役。
- 所以应按 `deepseek-flash` 配置（官方链接：https://api-docs.deepseek.com/quick_start/pricing）。`deepseek-chat` 于 2026-07-24 停用这一点是对的。

### 3.4 两份 PR 描述里“桌面版未改行为”的表述不准确

- `kiss-pr-body.md:14` 写“桌面版路径未改动行为，相关逻辑均以手机版 DOM 特征为条件分支”，但代码是按“有没有 `.ytp-right-controls`”反推，不是按 hostname，桌面 Shorts 会被误判；这正是作者 P1 a。
- `kiss-hold2x-pr-body.md:12` 写“仅手机版播放器、桌面版路径不装监听”，但桌面 Shorts 同样会 `#watchHold2x`，装 8 个 document capture 监听。作者 P1 b 指出的就是这点。
交接文档一边承认这些 P1，一边又宣称 PR 描述如实，二者不能同时成立。

### 3.5 `.env` 的排除理由不成立，并影响复现

交接文档说 `.env`“可能含敏感配置，刻意排除”。实测上游仓库 `fe84184a` 和 `6dd7ef7` 的 `.env` 是受版本控制的公开文件，只有 `REACT_APP_*`、`SITE_ORIGIN_*`、`GENERATE_SOURCEMAP` 等 25 项公开构建变量，没有密钥；`.gitignore` 也不忽略它。

交接包没带 `.env`，直接跑 Jest 会报 `REACT_APP_NAME undefined`：字幕目录 15 个套件无法启动、1 个测试失败、477 个通过。我从上游补回同版本 `.env` 后才是 41 套件 875/875。想复现请从上游基线取 `.env`；交接包本身不具备开箱运行测试的完整性。

另外，快照没有 `.git`，而 `check:pr` 里包含 `git diff --exit-code` 对图标文件的检查，所以即使补上依赖和 `.env`，也不能在“解压后的快照”里原样跑完整 `check:pr`，需要克隆 fork 或先初始化 Git。

### 3.6 “未发现 eval”应按字面对待

交接文档说“未发现 eval/遥测”。生产源码里确实没有字面 `eval(`，也没有遥测；但：
- `src/localAi/patchOpencvCsp.ts:103,218` 有运行时 `new Function`；
- 交付 xpi 的 `web-ext lint` 报告多个 `DANGEROUS_EVAL`（Function constructor）警告，位于 `background.js`、`content.js`、`options.js`、`popup.js`；
- 交接文档里“安全审计”的残余风险只列了权限宽、Key 存本地，遗漏了下面这些已有风险。

### 3.7 其他文档问题

- `kiss-mobile-说明.md:3` 仍写“未提 PR、未推送”，`:19` 仍把长按功能说成“未提交上游”，`:47` 还写按钮定位“真机复测待确认”，都是旧状态；交接文档虽提醒部分被 PR 取代，但文件本身会误导。
- `KISS交接文档.md:206` 说“PR 描述已如实注明”未整跑，与 #1584 实际正文相反（#1591 的描述才是未跑）。
- 源码行号与交接文档有少量偏差；例如快照 `setting.js:233` 是 `hold2xNoDim`，PR 分支为 236；`i18n.js` 的 `hold_2x_no_dim` 在快照为 5846、PR 分支为 5855。多数是基准差异或 1–3 行漂移，不影响结论。

## 4. 与手机版字幕直接相关、但在 7 项 P1 之外的问题

1. 字幕设置页顶部仍显示“目前仅支持 YouTube 桌面网站”（`src/config/i18n.js`，PR 分支约 5882–5889 行的 `subtitle_helper_1`，中文/英文/越南文），与新增的 m.youtube.com 支持直接矛盾。PR 没改它。
2. 新开关只有 7 种语言，但当前 `UI_LANGS` 有 9 种（`i18n.js:17-28` 含 ru、ar）；`hold_2x_no_dim` 缺俄语/阿拉伯语，这两个界面会回退英文。交接文档“含 7 种语言”本身是真的，但没有覆盖全部 UI 语言。
3. `m.youtube.com/shorts` 仍未适配：`youtubeCaptionSource.js:36-41` 对 `/shorts/` 直接只找桌面节点并返回，不走 `ytm-*` 兜底，provider 可能提前 return。`kiss-mobile-说明.md:51` 也承认“Shorts 手机版未专门测试”。
4. 作者 7 项 P1 涉及的路径没有有效自动化测试：
   - 桌面 Shorts 注入/按钮落位无测试；
   - 桥接注册只测 www；
   - 手机 CC 状态、ASR m origin 无测试；
   - 长按用例全是 `hideSubtitleButton:false`，没有字幕浮层按下、pointerId、隐藏按钮解耦用例；
   - provider 测试 mock 掉 UI 且夹具选择器与 mock 的 `.controls` 不一致，注入分支实际不跑。
   因此“875 全绿”不代表这些 P1 已修或不会复发。
5. “全屏隐藏原生字幕逻辑没坏”从代码上看没有反证，但现有测试只检查属性/样式文本，不覆盖真实全屏、播放器重建和移动 `.caption-window`；这属于未验证而非已证明。
6. PR #1584 的正文还把 manifest 的改动描述成“字幕注入脚本的 matches 增加”，实际改的是 `web_accessible_resources` 的 matches；这既没补上 `youtubeBridgeRegistration.js`，也是作者 P1 b 漏掉的来源之一。
7. 桥接层本身也还在播放器内找 `.ytp-subtitles-button`（`src/injectors/youtubeBridge.js:307,374`），手机版同样查不到，`refresh` 时无法点击 CC。作者评论和交接文档的“同类问题”清单只列了 provider 的 816、1018 行，修 P1 c 时容易漏掉这一处。

## 5. 复现测试记录

- 安装依赖（在 `/root` 的 ext4 临时副本进行，未改动用户源码）：需 `pnpm@9.14.4`；pnpm 11 会忽略旧 `pnpm.overrides` 并报 lockfile 不一致。
- 补齐上游 `.env` 后：
  - `src/subtitle`：41/41 套件、875/875 测试通过。
  - #1584 PR head：41/41 套件、871/871 通过；`youtubeMobile.test.js` 14/14。
  - 快照：`youtubeMobile.test.js` 18/18。
  - `tsc --noEmit`、3/3 文件翻译导入测试、25/25 图标生成测试、改动 JS 的 Prettier/ESLint 通过。
- `pnpm check:pr` 在 #1584 head：`build:web` 通过，`build:rules` 失败（上游基线同样失败）。
- 全仓测试并非全绿（这些不是 PR 造成，但“全量测试通过”的印象不成立）：
  - `Options/ImageTranslate.test.js` 1 个断言失败（界面文案已变，测试仍期望旧文案）；
  - `libs/customElementsContainer.test.js` 3 个失败：依赖被交接包排除的 `tmp/bgg_full.html`；
  - `views` 审计还发现 `TerminologyPlayground`、`PopupCont`、`ServiceUpgrade` 等既有失败。
- 无 `.env` 时：字幕 15 个套件启动失败（REACT_APP_NAME）。

## 6. 其他上游问题（不是这两个 PR 引入，供后续单独处理）

以下是全仓审计中发现、与移动字幕主线无关的问题，均属既有代码；不建议混进 #1584/#1591，但如果继续长期使用这个 fork，建议另开 issue：

- **同步加密可降级**：`syncCrypto.js` 会把识别不出加密 envelope 的远端 value 当旧明文接受，`sync.js` 随后采用并回写；有同步存储写权限者可注入带更高 `updateAt` 的明文设置。
- **同步凭据串用**：切换同步类型只改 `syncType`，旧服务 URL/用户/密钥仍保留；WebDAV→Gist 等切换后可能把旧密码当新服务 token 发出去（`SyncSetting.js`）。
- **剪贴板导入无校验**：`kt_` 分享口令只校验 `syncType`，直接写入同步端点/口令，无确认与字段类型校验。
- **页面可触发内部动作/取数**：`useTranboxShortcuts` 信任 `kiss_translator_inner` 事件，`TouchTranslateControl` 信任 detail；页面脚本可强制翻译消耗用户 Key、操作 UI。油猴 GM 桥（`gm.js`）也明确没有来源/Token 鉴权，可读写 GM 存储和代发跨域请求。
- **iframe 广播过宽**：`iframe.js` 的 `postMessage(..., "*")` 与接收侧缺少 origin/source 校验，页面含第三方 iframe 时划词数据/控制动作可外泄。
- **诊断详情可能保留 Key**：`diagnostics/privacy.js` 的敏感字段表不含裸 `key`；Gemini 模型列表把 Key 放在 `?key=`，详细模式会保留（另见 `TerminologyPlayground` 的 `SENSITIVE_KEYS` 漏掉 `X-Goog-API-Key` / `Ocp-Apim-Subscription-Key`，原始请求 JSON 会显示）。
- **远程订阅仍有注入面**：说明文档只剥离三个脚本字段，仍保留 `injectCss`、样式字段和 `terms`；订阅可注入任意页面 CSS，术语正则也可能触发 ReDoS。
- **文件导出安全**：Markdown/单章 HTML/独立 HTML 导出存在未净化内容路径（`codeLang`、custom CSS、EPUB `@import` 等），CSV 导出未中和 `= + - @` 公式前缀。
- **Local AI**：内容脚本中的 `local-ai://chat` 走没有 `chrome.offscreen` 的宿主分支，可能无法拉起 offscreen；同时同尺寸模型的 SHA 校验被跳过。
- **测试与依赖**：测试依赖缺失的 `tmp` 文件/`.env`。`pnpm audit`（官方 npm registry）报 1655 个依赖中 8 critical、111 high、93 moderate、30 low；其中生产链的 `dompurify@3.4.0`（<3.5.0）、`parse5@7.3.0`（<8.1.1）、`fast-xml-parser@4.5.4`（<4.5.5）有高危公告，Vite/Vitest/shell-quote/websocket-driver 等 critical 多在构建/开发链。`pnpm.overrides` 仍是 pnpm 11 不读的旧格式。
- **文件翻译桥**：`fileTranslation/backend.js` 以“白名单页面 URL + frame0”放行，翻译桥未限制计数/频率；允许站点的 XSS/第三方脚本可消耗用户翻译额度。
- **构建脚本**：`local-ai-cache.mjs` 用 `wx` 锁且只在 finally 清理，进程被杀后会留下锁；`sync-version.mjs` 写失败仍可能 exit 0。`check:pr` 本身不跑 Jest 字幕测试、不建 Firefox/lite。
- **公开内置 Key**：`presets.js` 和 `custom-api.md` 里有 Google 公共翻译 Key `AIza…`，不是 Dalton 的私有 Key；但“API Key 不出现在文件”按字面不成立。

## 7. 无法从包内独立核实

- MEIZU 21 + Firefox Nightly 真机运行结果、长按进入/松手无闪等现场行为；包内只有文档和单测，无法代替真机。
- Dalton 明确要求“默认开启/开关靠前”的对话本身；代码只能确认默认值和 UI 位置。
- 作者评论是否由 AI 辅助、作者合并速度统计、盯守任务是否存在等外部过程信息。
- 本地提交 `2c7bb955`、`6fe4e08d` 以及本地 `.git`（包内没有）；只能验证远程 head 和补丁内容。
- 9.4 MB 的早期源码 zip（包内没有这份文件）。

## 8. 建议

1. 先修正文档：去掉“PR 描述已如实注明”的表述，改正 7/7 测试数、DeepSeek 模型名；`.env` 改为“可带公开基线 .env”，别以涉密为由排除。
2. 若继续改 PR：按作者清单修 #1584 四项与 #1591 c，并补上对应回归测试；同步更新“仅桌面 YouTube”文案、ru/ar 文案；补测或在文档明确 m.youtube.com/shorts 不在支持范围。
3. 先解决 `build:rules` 的 Node/Babel 兼容问题，再声称 `pnpm check:pr` 通过；不要让作者以为已通过。
4. #1591 默认开启/是否改成长按阶段去压暗仍是产品决策，代码层面不能替 Dalton 拍板。
5. 如果还要长期用这个 fork，建议把第 6 节的上游安全问题单独排期处理，不要和字幕 PR 混在一起。

---

复核方式：文档/PR/补丁/源码/测试/清单/xpi 全量核对；关键结论用上游真实 Git 分支对照、实跑测试、实时 GitHub API、官方文档交叉验证。复核阶段未修改源码；后续按 Dalton 要求的默认关闭变更见第 9 节。

## 9. 后续变更（2026-12-22 21:20 左右）

按 Dalton 决定，已将 `hold2xNoDim` 默认值改为关闭：

- `src/config/setting.js`：默认值 `false`。
- `src/views/Options/Subtitle.js`：UI 缺省值改为 `false`。
- `src/subtitle/youtubePlayerUi.js`：只有显式 `hold2xNoDim === true` 才进入常驻去压暗/长按检测；旧存档缺键按关闭处理。
- `src/subtitle/youtubeMobile.test.js`：原常驻用例改为显式开启，新增“缺键默认关闭”用例。

验证结果：`youtubeMobile.test.js` 19/19 通过；`src/subtitle` 41 个套件、876 个测试通过。已重新生成 Firefox Lite 包 `kiss-translator-mobile-firefox-hold2x-off-by-default.xpi`（2.9 MB，版本 2.2.10，带自用扩展 ID）。该包只改了默认开关，未改长按实现，也未改 PR 分支/PR 描述/交接文档里的旧“默认开启”表述。

注意：如果旧版已把 `hold2xNoDim: true` 存进用户设置，升级后仍会保持开启；需要用户手动关一次。只有缺省/新安装用户默认关闭。

补充事实确认（2026-12-24 真机复测后更正）：打开开关时，普通点按唤出控制栏仍会保留 YouTube 原生控制区的**轻微渐变压暗**（这不是长按逻辑的去压暗）；Dalton 实际测试后认为这属于正常、可接受。关闭开关时普通点按同样保留原生压暗。此前“开启后普通点按也不会压暗”的表述过强，已按真机观察更正。长按进入 2x 时，控制层/压暗消失且字幕不被遮挡才是本功能的验收点。作者 #1591 a 的“开启后普通点按也受影响”在“仍保留原生轻微压暗”意义上成立；默认关闭消除了默认影响；开关下不写说明文案是 Dalton 的最终产品决定。

---

## 10. 最终修复与验证（2026-12-22 22:10 CST）

Dalton 授权后，作者 7 项 P1 已在交接包 `kiss-mobile/` 快照中全部修复并补测；`hold2xNoDim` 按 Dalton 决定改为默认关闭。另用子代理做了独立只读复核：复核未发现新的高置信功能 bug，但指出桌面 Shorts 改走 desktop 分支后，断连按钮若重建会覆盖旧 `#menuManager`、可能泄漏旧菜单/React 根；该问题已采纳修复并补测试（`reuses the detached floating button instead of leaking the old menu`）。同时顺手修正了 `subtitle_helper_1` 仍写“仅支持 Youtube 桌面网站”的过期文案，以及桥接层 CC 查找。

**截至 2026-12-22 复核时，GitHub 上的 PR #1584/#1591 分支、PR 正文和作者评论均未动**（后续已于 2026-12-24 推送、更新正文并回复作者，见第 10.4 与第 11 节）。最终可审阅的补丁和构建包见 10.3。

### 10.1 逐项修复

- **#1584 a + #1591 b（桌面 Shorts）**
  - `src/subtitle/youtubePlayerUi.js`：用 `isMobileYoutube()` 按 hostname 显式分流；桌面 Shorts 走 `desktopShorts` 分支，恢复原 36px 右下悬浮（absolute / bottom 48px / right 12px / height 36px / zIndex 60），不调用 `#watchHold2x()`，不挂 `kiss-yt-no-dim`，不装长按监听。手机版仍走顶部栏、40px 按钮与去压暗逻辑。
  - 桌面（含 Shorts）断连按钮改为复用原容器并重设落点样式，避免重建时覆盖 `#menuManager` 造成旧菜单/React 根泄漏。
  - provider 对桌面 Shorts 继续传 `player`，并在 `hideSubtitleButton=false` 时支持恢复注入；未扩展 `m.youtube.com/shorts`。
- **#1584 b（桥接注册）**：`src/libs/youtubeBridgeRegistration.js` 的 matches 增加 `https://m.youtube.com/*`；测试同步更新。
- **#1584 c（手机 CC）**：`youtubePlayerUi.js` 新增 `findYoutubeCcButton(player, href)`：桌面只在 player 内查，手机按 hostname 上溯到 `#player-container-id/.player-container/ytm-watch` 后查兄弟控制栏。provider 的 3 处查找（`#checkPlayer`、`enableCc`、`#isYtSubtitleEnabled`）全部改走 helper；`src/injectors/youtubeBridge.js` 在自包含函数内加等价 helper（会被序列化，不能引用模块常量），snapshot 与 refresh 两处改走 helper。
- **#1584 d（ASR 缓存）**：`src/subtitle/asr/cacheBackground.js` 放行 `www` + `m` 两个 origin；导出 `isYoutubeOrigin` 并新增 6 个测试。
- **#1591 a（默认值/开关）**：`setting.js`、`Subtitle.js` 默认值改为 false；只有显式 `true` 才进入常驻去压暗/长按检测，旧存档缺键按关闭。补 ru/ar 标签；**按 Dalton 最终要求，开关下方不写任何说明文案，`hold_2x_no_dim_description` 已删除，作者建议的“明确文案说明”未采用（产品决策）**。开关仍保留在首个设置区（Dalton 之前要求靠前；作者建议的“移到靠后实验/移动端分组”属可选，本次未移动）。**旧存档已保存 `true` 的用户升级后仍为开，需要手动关一次。**
- **#1591 c（三小项）**：pointerdown 排除 `.kiss-caption-container`、`.kiss-caption-window`；新增 `#holdPointerId` / `#holdPointerKind`，pointer 按 pointerId、touch 按 identifier 只跟踪首指，第二指的 down/move/up 不再结束或取消第一指的长按；`removeToggleButton({ keepHold: true })` 与 provider 的 `hideSubtitleButton` 配合，只隐藏按钮不解除长按监听；`injectToggleButton` 在 hide 提前返回之前先挂监听。桌面 Shorts 隐藏按钮时也不挂监听。
- **额外修正**：`subtitle_helper_1` 改为“支持 Youtube 桌面网站与手机版 m.youtube.com”（7 种语言）；桥接层 CC 状态读取/点击修复；在 `#syncNoDim`/`#unwatchHold2x` 中清理新指针状态。

### 10.2 验证结果

- 改动相关自动化：
  - `src/subtitle`：**42 套件 / 892 测试全部通过**（含新增 `asr/cacheBackground.test.js`；修复前基线 41/875）。
  - `youtubeMobile.test.js`：**27/27** 通过（原 18/18；新增默认关闭、CC 查找、桌面 Shorts、按钮隐藏解耦、字幕浮层排除、多指 pointerId、touch identifier、断连按钮复用等用例）。
  - `YouTubeCaptionProvider.test.js`：**87/87** 通过（含手机兄弟控制栏 CC 联动、隐藏按钮 `keepHold` 传参）。
  - `youtubeBridge.test.js`：**11/11** 通过（含手机 CC 状态与 refresh 点击）。
  - `youtubeBridgeRegistration.test.js` + `i18n.test.js` + `Options/Subtitle.test.js`：**3 套件 / 121 测试**通过。
  - `tsc --noEmit`：退出码 0；改动文件 Prettier `--check` 通过；改动生产源码 ESLint 0 error。
  - 说明：`YouTubeCaptionProvider.test.js` 仍有基线已有的 ESLint 错误（`import/first`、`jest/no-conditional-expect` 等，本次未新增、未处理）；该文件不在 `check:pr` 的 lint 范围内。
- 构建与打包：
  - `pnpm build:firefox -- --lite` 成功。
  - 交叉平台：`pnpm build:chrome -- --lite` 成功，构建产物同样含 `hold2xNoDim:!1`、`https://m.youtube.com/*`、手机 CC 选择器，旧“仅桌面”文案已消失。非 lite 的 `pnpm build:chrome` 在本环境失败于 Local AI 的 `onnxruntime-common` 包入口解析（依赖/安装环境既有问题，非本次改动），因此 `check:pr` 的完整 Chrome 构建在本环境也不能直接通过。
  - 真实 fork 分支复测：`feat/mobile-youtube-subtitles` 42 套件 / 881 测试通过；`feat/mobile-hold-2x-no-dim` 42 套件 / 892 测试通过（均在基于 `6dd7ef7` 的分支上；相关 8 套件分别 251/262 测试）。
  - 最终包：`/sdcard/Download/DSH-Go/kiss-translator-mobile-firefox-hold2x-off-p1-fixed.xpi`，**71 个文件、2.9 MB**，版本 `2.2.10`，自用 ID `kiss-translator-mobile@fishjar.github.io`；**由实际 `feat/mobile-hold-2x-no-dim` 分支构建**，构建后只在 build manifest 补入自用 gecko ID，未提交到分支。旧包 `...hold2x-off-by-default.xpi` 保留。
  - 已解包核对：`hold2xNoDim:!1` 存在于 `background.js/content.js/options.js/popup.js`，无 `hold2xNoDim:!0`；`background.js` 含 `https://m.youtube.com/*`；`content.js` 含 `ytmClosedCaptioningButtonButton`、`.kiss-caption-window` 与新 helper 文案；不含 `hold_2x_no_dim_description`，开关下方无说明文案，旧“仅支持桌面”文案已消失。
  - 压缩包校验：71 文件、`testzip` 无坏块；`.nojekyll` 存在；SHA-256 `99a633a9553f2efdabfd8876b093705d97a57fe5bdccf8ed092971de9b90b5bc`。
  - `web-ext lint`：**0 errors / 30 warnings**（与修复前同一类告警，含 DANGEROUS_EVAL、UNSAFE_VAR_ASSIGNMENT 等）。
  - **`pnpm check:pr` 仍未通过**：最终树复跑 `build:rules` 仍报 `ERR_MODULE_NOT_FOUND: file:///.../src/config/rules`（ESM 无扩展名导入）；与修复前 PR head/未改上游基线一致，属既有构建问题，未在本次修改。`build:firefox -- --lite` 能成功不代表 `check:pr` 通过，PR 描述中不能勾选该项。
- 补丁：
  - `/sdcard/Download/DSH-Go/kiss-author-p1-fixes.patch`：从原始交接包快照（两 PR 叠加 + 自用 Firefox ID）到旧基线最终树的累计 diff，共 13 个文件；含默认关闭与全部 P1/额外修正；排除 `.env`、`node_modules`、`build`、`tmp`、`.git`。`git apply -p1 --check` 在原始快照上通过。SHA-256 `05ad9f0cfb2c45f0c9b9bd8b592d1e116535f89af76a1240221920363058b0a5`。注意这是针对旧基线联合快照的累计补丁，不是拆分后的 #1584-only / #1591-only 补丁，也不包含真实 fork 分支比旧基线多出的上游 `6dd7ef7` 提交。
  - 交接包 `kiss-mobile/` 快照仍基于旧基线 `fe84184a` + 全部修复，已与本地 old-base 工作树逐文件哈希一致（1416 个非生成文件，`.env` 除外）；**实际推送到 fork 的 `feat/mobile-youtube-subtitles` / `feat/mobile-hold-2x-no-dim` 基于 `6dd7ef7`**，修复已重放并保留上游新提交。最终 xpi 从推送的 #1591 分支构建，因此包含 `6dd7ef7` 的新增内容。
- 全仓 Jest 回归：**481 套件，470 通过、11 失败；8576 测试中 8537 通过、39 失败**（`CI=true react-app-rewired test --watchAll=false --runInBand --silent`，约 12 分钟）。11 个失败套件为：`src/apis/trans.batchLine.test.js`、`src/components/icons/lucide/lucideIcons.test.js`、`src/libs/customElementsContainer.test.js`、`src/libs/syncScope.test.js`、`src/scripts/test-term-replace.test.js`、`src/views/Options/ImageTranslate.test.js`、`src/views/Options/PluginDirectory.test.js`、`src/views/Options/ServiceUpgrade.test.js`、`src/views/Options/TerminologyPlayground.test.js`、`src/views/Popup/PopupCont.test.js`、`src/views/Popup/PopupCont.serviceMenu.test.js`。上述 11 个套件在未修改的原始快照中单独复跑**同样失败**（6+3+2 个），均属既有问题，不涉及本轮改动的字幕/桥接/设置文件。全仓并非全绿，不能宣称“全仓测试通过”。
- 文档：`KISS交接文档.md`、`调查结论-作者7项P1核实.md`、`kiss-pr-1584-state.md`、`kiss-mobile-说明.md` 顶部已加最终状态说明；`kiss-pr-body.md`、`kiss-hold2x-pr-body.md` 已标注为修复前草稿（未同步 GitHub），并提示 `check:pr` 不能勾选。

### 10.3 交付物

- 最终安装包：[/sdcard/Download/DSH-Go/kiss-translator-mobile-firefox-hold2x-off-p1-fixed.xpi](/sdcard/Download/DSH-Go/kiss-translator-mobile-firefox-hold2x-off-p1-fixed.xpi)
- 累计补丁：[/sdcard/Download/DSH-Go/kiss-author-p1-fixes.patch](/sdcard/Download/DSH-Go/kiss-author-p1-fixes.patch)
- 最终源码快照：`/sdcard/Download/kt翻译插件开发/KISS交接包/kiss-mobile/`
- 原交接包/原 xpi 未被覆盖；旧默认关闭包保留。

### 10.4 未完成/需要 Dalton 或真机确认

1. **GitHub 更新**：**已完成（2026-12-24）**。
   - #1584：`44c6e220..a1bd4bec`（fast-forward）；#1591：`5e77c304...e0adfd8f`（force-with-lease）。链接：[PR #1584](https://github.com/fishjar/kiss-translator/pull/1584)、[PR #1591](https://github.com/fishjar/kiss-translator/pull/1591)。
   - 两个 PR 正文已用 REST API 更新（`gh pr edit` 因仓库 Projects classic 字段报错），作者评论已回复：[#1584 回复](https://github.com/fishjar/kiss-translator/pull/1584#issuecomment-8037584318)、[#1591 回复](https://github.com/fishjar/kiss-translator/pull/1591#issuecomment-8037585335)。
   - #1591 仍 stacked 在 #1584 当前修复分支上（基于 `6dd7ef7`）；`#1584` 合并后如需按作者要求再基于最新 `dev` rebase，可继续处理。
   - 作者 P1 的**默认关闭**已实现；**开关下方不写说明文案、开关不后移分组**按 Dalton 最终要求未采用作者建议，已在 PR 正文和回复中如实说明。
2. **`pnpm check:pr`**：仍被上游 `build:rules` 的 ESM 扩展名/Node 兼容问题阻塞，作者明确要求跑通；要么先单独修这个既有构建问题，要么在 PR 中如实说明并请作者接受。不能声称已通过。
3. **真机复测**：2026-12-24 已由 Dalton 在 MEIZU 21 + Firefox Nightly 上手动完成主要验证，结果见第 11 节。新包身份、ON 长按、OFF、按字幕不误触、隐藏按钮长按、原生 CC 联动、插件设置持久化均通过；普通点按保留原生轻微压暗已按 Dalton 意见接受。未在全新配置验证“默认关闭”（旧存档已为 true）；本机未配 ASR，ASR 路径未测；桌面 Shorts 按钮落位已在手机桌面站验证，桌面分支不挂长按逻辑，真 PC 未测。`pnpm check:pr` 仍未通过；GitHub 已推送、PR 正文与作者回复已更新（见本节第 1 项）。
4. **未适配/未专门覆盖项**：`m.youtube.com/shorts` 仍未适配（`youtubeCaptionSource.js` 对 `/shorts/` 直接只找桌面节点），手机 Shorts 不在本次范围，建议在 PR/说明中明确；手机同页多播放器/预加载场景的 CC 归属未单独测试（`findYoutubeCcButton` 取首个匹配容器内的 CC）。
5. **测试范围**：`src/subtitle` 与改动相关套件全绿；全仓仍有既有失败（见 10.2），与本轮改动无关但不能宣称“全仓测试通过”。

### 10.5 建议真机手工复测清单

> 本节是 2026-12-24 前的建议清单，实际结果见第 11 节。其中“开启后普通点按不压暗”实际仍保留原生轻微压暗，Dalton 认为正常；桌面 `www.youtube.com` 分支不启用长按去压暗，桌面 Shorts 长按不适用。

- 桌面 `www.youtube.com/shorts/...`：KISS 按钮在右下角 36px 悬浮，不出现手机顶栏/40px 样式；桌面分支不挂长按监听。
- 手机 `m.youtube.com`：原生 CC 开着/关着分别检查双语字幕是否跟随；点 CC 开关后状态联动；ASR 缓存/播放是否正常。
- 设置页：长按倍速不压暗默认关闭；开启后普通点按可能保留原生轻微压暗、长按有 2x 标志；关闭后恢复原生压暗；旧存档已开启者保持开启。
- 长按：按住字幕浮层不预隐藏；双指操作时第二指抬起不结束第一指长按；隐藏 KISS 字幕按钮后长按不压暗仍生效。
- 桌面 Shorts 隐藏按钮时不应出现去压暗类或长按监听。

---

## 11. 2026-12-24 用户手动真机验收（Mika 结果复核后）

### 11.1 Mika 的证据复核

- 下载目录中找到的 Mika 测试产物：2026-12-23 22:23–23:14 的截图（`kiss_*`、`case4b_*`、`v1.png`、`v2.png` 等）和 `kiss_case4c/d/e` 三组连续帧/tar 包；没有找到文字版测试报告或结论文件。Mika 的文字回复可能在其他 App 聊天里，本机文件未包含。
- 可证明曾出现过 ON 长按效果：`kiss2x_on_b.png`、`case4b_4.png` 都能看到顶部 `2x »`、控制层隐藏且双语字幕仍可见。
- 不能作为有效证据的截图：
  - `kiss_case2_ON_controls.png` 实际是另一个 App 的设置页，不是 YouTube 或 KISS 设置；
  - `v2.png` 是无关购物页面；
  - `kiss_case1_off_controls.png`、`kiss_case2_ON_hold_mid.png`、`kiss_case2_ON_after_release.png` 等看不到控制栏/KT 按钮或 2x 标志，无法确认对应步骤；
  - `v1.png` 长按字幕出现 Android 文本选择菜单（复制/搜索/翻译），需要人工确认字幕交互。
- Mika 证据未覆盖：新包身份/helper 文案、默认关闭、隐藏功能按钮、原生 CC 联动、桌面 Shorts、插件设置持久化。结论：**证据不完整且混入无关截图，不能据此判定通过/失败**；由 Dalton 于 2026-12-24 在真机上手动补测。

### 11.2 手动验收结果

测试环境：MEIZU 21 + Firefox Nightly（`org.mozilla.fenix`）；安装包 SHA-256 `99a633a9553f2efdabfd8876b093705d97a57fe5bdccf8ed092971de9b90b5bc`；扩展 ID `kiss-translator-mobile@fishjar.github.io`，版本 2.2.10。旧扩展（默认开版本）的存档 `hold2xNoDim` 为 true，因此升级后首次看到开关为开。

| 检查项 | 结果 | 实际观察 |
|---|---|---|
| 新包安装/身份 | **PASS** | 更新后字幕设置顶部显示「1、支持 Youtube 桌面网站与手机版 m.youtube.com。」；开关下无任何说明；版本 2.2.10 |
| 开关 ON，普通点按 | **接受（非失败）** | 控制栏出现，仍保留 YouTube 原生底部轻微渐变压暗；Dalton 认为正常，不需要为此修改 |
| 开关 ON，长按 2x | **PASS** | 顶部出现 `2x »`；控制层/压暗消失，双语字幕不被遮挡；松手后控制栏恢复，**无压暗闪烁、无压暗残留**（Dalton 明确“没有，不是不明显”） |
| 开关 OFF | **PASS** | 普通点按有原生压暗；长按 2x 无 KISS `2x »`、无去压暗/隐藏控制层 |
| 按在双语字幕上长按 | **PASS** | 不出现 KISS `2x »`；控制层/压暗未被隐藏；字幕可选中、可拖动；随后空白处长按仍正常 2x |
| 隐藏功能按钮后长按 | **PASS** | 蓝色 KT 按钮消失；长按仍能出现 `2x »`、不遮挡画面/字幕 |
| 原生 CC 联动（未配 ASR） | **PASS** | CC 关闭并刷新：双语字幕不出现；打开 CC：出现；再关闭：停止/消失 |
| 插件设置页持久化 | **PASS** | 在插件设置页把开关关掉、等 2 秒、刷新设置页：保持关闭；刷新视频后长按无 KISS 效果 |
| 播放器内设置行为 | **正常（设计如此）** | 视频播放界面里的字幕设置是临时覆盖，刷新/重开会回到插件设置保存值；“关掉后跳回开”是测试入口不对，不是持久化 bug。持久化以插件设置页为准 |
| 默认关闭（全新配置） | **未单独验证** | 该 profile 首次看到即开（旧存档 true）；不清数据/换 profile 无法验证全新默认。包内 `setting.js` 默认值为 false，旧存档保持 true 属预期 |
| KT 按钮位置 | **正常** | 广告/视频未播放前出现在右侧下方，播放开始后到顶部 CC 左侧；Mika 截图里同时出现的小/大 KT 属该过渡/回退状态，Dalton 确认为正常 |
| 桌面 Shorts 按钮/普通观看页 | **PASS（手机桌面站）** | 在手机打开桌面站 `www.youtube.com/shorts/...`：按钮右下 36px 悬浮；普通 `www.youtube.com/watch` 页按钮正常 |
| 桌面 Shorts 长按去压暗 | **N/A（不适用）** | `www.youtube.com` 走 desktop 分支，不调用 `#watchHold2x()`；桌面 YouTube 也没有手机版长按 2x 手势，鼠标长按会变右键，无法/无需用手机+鼠标测试。真 PC 未测，不影响按钮落位这个 P1 的验证 |
| ASR 已配置路径 | **未测** | 本机未配 ASR；本次只验证未配 ASR 的 CC 联动 |
| 触屏查词体验 | **改进建议** | 长按字幕可查词但触屏不顺手，Dalton 建议以后考虑加开关关闭查词以防误触；不属于本次修复失败 |

### 11.3 结论与剩余项

- 手机端核心路径（新包身份、ON 长按、OFF、按字幕、隐藏按钮、CC、插件设置持久化）均通过；作者 P1 中桌面 Shorts 按钮落位验证通过，桌面长按去压暗不适用。
- 未验证/未测：全新配置下的默认关闭；ASR 已配置路径与缓存；多指手势（第二指按下/抬起不结束第一指长按，仅单测覆盖）；真 PC 桌面 Shorts（按钮落位已在手机桌面站验证）；手机同页多播放器/预加载场景的 CC 归属；`m.youtube.com/shorts` 仍不在适配范围。
- 手动测试没有改动源码/包；测试完成后插件设置页开关处于关闭状态（Dalton 最后操作）。
- PR 对外时不能写“全仓测试通过”；`pnpm check:pr` 仍未通过。GitHub 推送、PR 正文更新与作者回复已于 2026-12-24 完成（见 10.4 第 1 项）。
- 需要如实说明的产品决定：开关下方没有说明文案（Dalton 最终要求），作者要求的“明确文案说明”未采用；默认关闭已实现。


