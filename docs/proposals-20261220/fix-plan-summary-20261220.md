# 修复方式总览（issue #599 + #571/#572 现状）· 2026-12-20

基线：`origin/main` = 313f08f7（含 #597、#572）。三份详细提案：
- `fix-idle-ac0-proposal.md`（宿主 #599 根因）
- `fix-toggle-play-proposal.md`（客户端自动暂停点击）
- `review-572-watchdog.md`（#572 看门狗现状/回归清单）

## 1. #599 根因修复（宿主 `lib/routes/idle.js`）— 推荐方案 B

**问题**：`parseVideoIdle` 把 `ac === 0`（交流「永不熄屏」）替换成 `dc`（240s），`/idle` 恒报 `offSec:240`；交流供电下无输入 4 分钟即 `idleAwayActive`。

**改法**：`parseVideoIdle` 返回 `{ac, dc}` 两档不再合并；长驻 PowerShell 探针用 `GetSystemPowerStatus` 顺带输出 `ACLineStatus`（`idle|acline` 行，兼容旧纯数字行）；`currentOffSec()` 按当前供电档选值：
- 交流：`ac`；电池：`dc`（0 原样保留 ⇒ 客户端 `offSec > 0` 判据天然不成立，只保留 `locked`）
- 供电未知：两档都 >0 取 min；任一为 0 回 0；都取不到回 -1
- 不改回包形状、不改客户端、不新增 spawn/路由/字段。

**行为变化（有意）**：`AC>0, DC=0` 时电池供电下不再借用交流阈值（电源计划本意）。

**测试**：`test/verify-idle-route.mjs` 旧「Math.min + 0 不参与」判据换成新契约（负对照：改回 `if (ac === 0) return dc` 必须判红）；新增行为矩阵（AC=0/DC=240 交流→0；AC=240/DC=0 电池→0；AC=600/DC=300 交流 600/电池 300/未知 300；都 0；未知+AC=0→0；探针行解析）。
**改动面**：`lib/routes/idle.js`（约 +67/-19）+ `test/verify-idle-route.mjs`（+1 CHANGELOG）。行号变则重跑 `node test/tools/host-route-index.mjs --write`。

## 2. 客户端「点播放没反应」独立修复（#599 附带放大，`onTogglePlay`）— 推荐方案 (a)

**问题**：自动暂停（`autoPauseReason() !== ""`）期间点播放，旧代码把 `selection.playing` 翻成 false（`beat · playing=false hold=用户暂停`），`/idle` 回来也起不来；视频类还会命中「重试播放」分支但 `idleAwayActive` 仍真，点了没反应。

**改法**（3 处）：
1. `src/client.js` 加 `let idleRecheckNow = null; let pointerDownAutoPause = 0;`
2. `src/client/plugin-apply.js`：`pollIdle` 加 `idleInflight` 在途合并；注册 `idleRecheckNow = () => pollIdle()`；`onIdleWake(ev)` 在 pointerdown 记录 `pointerDownAutoPause`；cleanup 复位三者。
3. `src/client/handlers/playback-handlers.js`：`onTogglePlay` 开头加自动暂停分支（`selection.playing && (autoPauseReason() || 1500ms 内按下于自动暂停态)`）→ 不翻 `playing`、不 `emit`，调 `idleRecheckNow()` 立即重查 `/idle`（点击本身是输入，宿主探针会归零），回包清 `idleAwayActive` 后由 pollIdle 自己 `emit` 恢复。否定「用户手势强制覆盖」方案（会绕过 #597 总开关/子开关）。

**测试**：并入 `test/verify-auto-pause-policy.mjs` 新增 C1–C6（不翻意图+触发重查、回包恢复、用户暂停态不误入、总开关关时照常翻、设置让路不越门控、负对照）+ B9 源码接线断言；保留 `verify-logging.mjs` R8 正则字面；`verify-layer-ownership` mock scope 补键；构建 `lib/client.js`。
**与 #599 关系**：宿主修好后此问题只在真实离开/锁屏时出现，但独立修复仍值得做（用户手势不再被记成「用户暂停」）。

## 3. #571/#572 看门狗现状（已合 main，不属 #599 修复）

- 看门狗能覆盖「设置窗让路恢复后假播放卡死」：现场逐条满足 `videoStallEligible`，约 3~4s `load()` 重启，`resumeAt=17.06` 恢复、`loop` 保留，真实 Edge 探针验证可行。
- 残余缺口：3 次退避耗尽仅 `auto recovery stopped` 且手动点播放不重置看门狗；`moved` 判据把 ct 微变当进展；缓冲末端欠载会漏检；根因未定位。
- npm latest 仍 1.5.4 不含该代码 → 等发版后按 `review-572-watchdog.md` §4 清单在隔离引擎 33080 复验。

## 4. 建议实施顺序

1. **先做 #599 宿主修复（方案 B）**：隔离副本已 `node --check` / `verify-idle-route` / `eslint` 通过，diff 在 `idle-diff.txt`。
2. 再做客户端 `onTogglePlay` 方案 (a)（可选第二步：按钮文案按有效播放态判，会扩大回归面，建议另开）。
3. #572 看门狗缺口（耗尽后手动重置等）作为 #571 后续小修，另开 PR/issue。
4. 发版后回归：`npm run verify` + 隔离引擎 33080 按回归清单复验。

**未做**：未改 `wallpaper-engine-fork` 工作树、未开分支、未提 PR/评论；待用户确认后再动手。
