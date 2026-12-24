# KISS Translator mobile YouTube handoff archive (2026-12)

This branch collects the handoff documents, source snapshot, deliverables, and real-device test evidence for the mobile YouTube subtitle and hold-to-2x work on fork `DaltonChen6/kiss-translator`.

> This is a **public** fork. The archive includes raw test screenshots and handoff notes; review before sharing outside the project.

## Branch and PR state

- Base: `dev` at `6dd7ef79d0f0c6d06166df81d1d8e6b5184cfa2c`.
- PR #1584 (`feat/mobile-youtube-subtitles`): https://github.com/fishjar/kiss-translator/pull/1584 — head `a1bd4bec0e0b3a09e30ccd84c47bcba2e770f47d`.
- PR #1591 (`feat/mobile-hold-2x-no-dim`): https://github.com/fishjar/kiss-translator/pull/1591 — head `e0adfd8fe6903ff15cca886eea9d0399aa0dde55`.
- PR bodies were updated and the author's review comments were answered on 2026-12-24:
  - #1584 reply: https://github.com/fishjar/kiss-translator/pull/1584#issuecomment-8037584318
  - #1591 reply: https://github.com/fishjar/kiss-translator/pull/1591#issuecomment-8037585335
- #1591 is stacked on #1584's current branch. After #1584 is merged, #1591 may need a rebase on the latest `dev` per the author's request.
- `pnpm check:pr` was not passing in the test environment (existing `build:rules` ESM loading failure; non-lite Chrome fails on Local AI `onnxruntime-common`). It is not claimed as passing in either PR.

## Contents

### `project/`

Complete copy of the original handoff project folder (`/sdcard/Download/kt翻译插件开发/` on the phone):

- `KISS交接包/KISS交接文档.md`, `KISS交接包-独立复核报告.md` (report is in `deliverables/`), PR state notes, investigation notes, patches, old XPI, and the full source snapshot `KISS交接包/kiss-mobile/`.
- `KISS交接包.zip` (the original handoff archive).
- The source snapshot is the older-base handoff tree; the actual PR branches above are authoritative for code review.

### `deliverables/`

- `KISS交接包-独立复核报告.md` — independent review plus final fix/verification record (including manual real-device results from 2026-12-24).
- `kiss-translator-mobile-firefox-hold2x-off-p1-fixed.xpi` — final self-use Firefox Lite build (version 2.2.10, extension ID `kiss-translator-mobile@fishjar.github.io`; SHA-256 `99a633a9553f2efdabfd8876b093705d97a57fe5bdccf8ed092971de9b90b5bc`).
- `kiss-translator-mobile-firefox-hold2x-off-by-default.xpi` — earlier default-off build.
- `kiss-author-p1-fixes.patch` — cumulative old-base patch.
- `kiss-real-device-test-prompt.md` — handoff test prompt used for the manual verification.
- `kiss-translator-mobile-firefox.xpi`, `kiss-translator-mobile-firefox-id.xpi` — earlier self-use builds.

### `test-evidence/`

Raw artifacts from the 2026-12-23 test attempt:

- `kiss_*` and `case4b_*` screenshots, `v1.png`, `test_*.png`.
- `kiss_case4c/`, `kiss_case4d/`, `kiss_case4e/` frame folders and their `.tar.gz` archives.
- Note: two files were intentionally **not** uploaded and remain on the phone: `kiss_case2_ON_controls.png` (an unrelated app settings page containing personal account information) and `v2.png` (an unrelated shopping page). The rest of the evidence is included. The evidence is incomplete/partly invalid, as documented in report section 11.1; the reliable acceptance is the 2026-12-24 manual test in section 11.2.

## Manual verification summary (2026-12-24)

Device: MEIZU 21, Firefox Nightly 164.0a1 (`org.mozilla.fenix`). Final XPI above, installed over the previous 2.2.10 build.

Passed:

- New build identity: helper text new; no description under the hold switch; version 2.2.10.
- ON long-press: top `2x »`, control layer/dimming hidden, captions still visible; release restores without dim flash.
- OFF: normal tap has native dim; long-press has no KISS `2x »` and no no-dim effect.
- Long-press on bilingual subtitles: no KISS `2x »`, controls not hidden, subtitles still selectable/draggable; blank-area long-press still works.
- Hide function button: button disappears; long-press still works.
- Native CC (no ASR configured): CC off + refresh hides KISS subtitles; CC on shows; CC off stops.
- Extension-options persistence: switch off, wait 2s, refresh options page stays off; video has OFF behavior.
- Desktop-site Shorts on the phone: KISS button bottom-right 36px; normal desktop watch page button normal. Desktop long-press no-dim is N/A (desktop branch does not attach hold logic; desktop YouTube has no mobile long-press gesture).

Not done/limits:

- No fresh-profile test of the default-off state (old profile had `hold2xNoDim: true`; code default is `false`).
- ASR-configured path and multi-touch second-finger gesture were not manually tested; they are covered by unit tests only.
- A real desktop PC was not used; desktop-site verification was on the phone.
- In-player subtitle settings are temporary overrides and reset on refresh; persistence is via extension options.

## Local cleanup

After this archive was pushed and verified, the following phone-local project data was removed to free storage: the project folder, KISS deliverables, uploaded test evidence, local git worktrees/build caches, and temporary staging files. The two excluded screenshots and unrelated files were left in place. Node_modules/build outputs were not uploaded.
