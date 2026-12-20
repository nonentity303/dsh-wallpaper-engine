# #571 / PR #572 视频停滞看门狗现状与回归清单（origin/main 313f08f7）

> 只读核对：`git -C wallpaper-engine-fork show origin/main:<path>`（origin/main = `313f08f751575bf91b0b28fb956d2532df30605e`）。未 checkout、未改工作树（`git status --porcelain` 干净）。
> 现场对照：`dev-docs\测试报告-wallpaper-视频壁纸暂停-隔离复现-2026-12-20.md` T7（1.5.4，隔离引擎 33080，壁纸 3258614220）。
> 本地真机探针：Edge（`browser_*`）tab 893860010 打开 `we-rvfc-test\probe2.html`（ffmpeg 生成 8s MP4，127.0.0.1:34999）。

## 0. 结论（先行）

**能解决「设置窗让路恢复后卡死」这一条现象**（按设计应自动恢复），但属于「3 秒后兜底 `load()` 重启」的缓解，不是根因修复：

- 现场快照逐条满足 `videoStallEligible()` 全部条件（见 §2 对照表），因此 #572 发版后看门狗必然进入计时，3s 无进展 → `video.load()` 重启 → `loadedmetadata` 恢复到 17.06 → 继续播（loop 保留）。
- 真实 Edge 探针证明恢复路径可行：`load()` 不会清掉已挂的 rVFC 回调（加载前 rvfc=196 → 加载后 232 持续增长），`load()` 后立刻 `play()` 立即 resolve，`loadedmetadata` 中 `currentTime=4` 生效，`loop=true` 保留，恢复后继续推进（`ct=5.424`）。
- 残余缺口：3 次退避耗尽后只剩一条 `auto recovery stopped` warn 屏日志、无 UI 提示、且**手动点播放不会重置看门狗历史**；根因（假播放态为何产生）未修；`moved` 判据把 currentTime 任意微变算进展（理论漏检）；`videoHasBufferedAhead` 在缓冲末端的 stalled 会被当欠载放过（本现场不命中）。
- **1.5.4 安装版不含看门狗**（npm latest 仍 1.5.4，main 的 package.json version 也是 1.5.4）——必须等含 #572 的 npm 版本发布后再复验；main 自身未跑真机复现（本次只读）。

## 1. 看门狗实现（origin/main）

### 1.1 常量与状态机 `src/client/audio-playback.js:159-348`

- `VIDEO_STALL_TICK_MS = 1000`、`VIDEO_STALL_AFTER_MS = 3000`、`VIDEO_STALL_RETRY_BACKOFF_MS = [5000, 15000]`、`VIDEO_STALL_STABLE_MS = 15000`、`VIDEO_STALL_MAX_ATTEMPTS = 3`（:164-168）。
- `videoStallStates = new WeakMap()`；状态字段 `{ timer, lastTime, lastFrames, lastProgressAt, healthySince, attempts, nextRetryAt, exhausted, resumeAt }`（:169-179）。
- `videoStallSnapshot(video)` 取 `currentTime` 与 `getVideoPlaybackQuality().totalVideoFrames`（:181-192）。
- `videoHasBufferedAhead(video)`：任一 buffered 段 `end(i) > currentTime + 0.1`（:208-218）。
- `videoStallEligible(video)`（:221-232）逐条：
  1. `video.isConnected === false` → false
  2. `!videoStallInActiveLayer(video)` → false（:194-201 `document.getElementById(LAYER_ID).contains(video)`，`LAYER_ID = "dsh-wallpaper-engine-layer"` 在 `src/client.js:161`）
  3. `document.hidden === true` → false
  4. `video.paused !== false || video.ended === true || video.error || video.seeking === true` → false
  5. `!(Number(video.readyState) >= 2)` → false
  6. `!videoHasBufferedAhead(video)` → false
  7. `isEffectivelyPlaying()` 为假 → false
  8. `typeof video.load !== "function"` → false
- `armVideoStallWatch(video)`（:275-285）：仅当 eligible 且 `lastTime===null` 时设基线 `lastProgressAt = Date.now()`，然后排 1s tick。
- `videoStallTick(video, st)`（:313-348）：
  - 未连接 → `stopVideoStallWatch` 删表；
  - **`!videoStallEligible(video)` → `resetVideoStallObservation(video)`（lastTime/lastFrames=null、lastProgressAt=0、healthySince=0）并续排 tick**（:315-320）——暂停/隐藏/让路/换源/后台都不计时；
  - `healthySince` 满 15s → `attempts=0, nextRetryAt=0, exhausted=false`（:323-327）；
  - `lastTime===null` → 记录新基线，`lastProgressAt = now`（:328-331）；
  - `moved = snap.time !== st.lastTime || (snap.frames>=0 && lastFrames>=0 && snap.frames !== lastFrames)`；moved → 更新、`healthySince ||= now`；未动且 `now - lastProgressAt >= 3000` → `videoStallRecover`（:332-345）。
- `videoStallRecover(video, st, now, snap)`（:287-311）：
  - `attempts >= 3` → 仅首次打 `still stalled after 3 load attempts; auto recovery stopped (ct=… rs=…)`（warn）后 return（:288-295）；
  - `now < nextRetryAt` → return（退避）；
  - 记 `attempts++`、`backoff = [5000,15000][attempt-1]`（第 3 次仍 15000）、`nextRetryAt = now + backoff`、清基线、`healthySince=0`、`if (snap.time > 0) st.resumeAt = snap.time`（:306）；
  - 打 `no progress (ct=<秒> rs=<readyState>) -> load() restart <n>/3`（warn）（:307-308）；
  - `try { video.load(); } catch {}` 后立刻 `try { applyVideoPlayback(video); } catch {}`（:309-310）。
- `videoStallLog` → `liveLog("video-resume", text, level || "info")`（:234-236），diag 由 `src/live-layer/diag.js:40-57` 走 `apiUrl("/diag")?msg=…&lvl=warn|info` 上报，服务端 `lib/routes/diag.js:143-150` 用 `parseLiveLogLine` 正则解析 `[we-live …] <tag> · <detail>`。

### 1.2 武装入口与恢复点

- `watchVideoState(video)`（`src/client.js:1391-1441`）：已挂过（`weStateWatched==="1"`）→ 只 `armVideoStallWatch(video)` 返回（:1393）；首次挂时注册：
  - `["play","playing","pause","ended","error","emptied"]` → `syncVideoState`（:1395-1397）；
  - `ended` → videoEnd 轮播（:1404-1417）；
  - `["loadeddata","canplay"]` → `applyVideoPlayback`（:1423-1425）；
  - `loadedmetadata`：`const st = videoStallStates.get(video); if (!st || !(st.resumeAt > 0)) return; const at = st.resumeAt; st.resumeAt = 0; const dur = Number(video.duration); video.currentTime = dur > 0 && Number.isFinite(dur) ? Math.min(at, Math.max(0, dur - 0.05)) : at;`（:1428-1438）；
  - 末尾 `armVideoStallWatch(video)`（:1440）。
- `applyVideoPlayback(video)`（`src/client/audio-playback.js:350-379`）：先 `watchVideoState(video)`；`!isEffectivelyPlaying()` → **`resetVideoStallObservation(video)`**（同步清观察窗）+ `video.pause()` + `syncVideoState`（:354-361）；已 paused=false 且无 ended/error → 只 `syncVideoState` 返回（:362，**不检查 ct/fr 前进**——这正是 #571 在 1.5.4 的漏点，由看门狗 1s 独立 tick 补上）；`playRefusalBlocks` → 返回；否则 `video.play()` 并处理 then/catch（:364-378）。
- 看门狗不读 `liveWatchdogHeld()`（`src/live-layer/watch.js:688-707` 是 live iframe 场景的另一套 1s tick 看护：`document.hidden === true || !isEffectivelyPlaying()` 时 `stall=0, resumed=false`），视频看门狗用 `videoStallEligible` 自己判（不暂停/隐藏/让路/失焦/空闲时不计时）。
- 换层：`src/live-layer.js:537-558` 旧层让出 `LAYER_ID`（`id=""`、`weFading="1"`）→ `videoStallInActiveLayer` 对旧层 video 返回 false，旧层不再计时；`plugin-apply.js:379-440` dispose 时 `weStopDraw()` + `releaseLayerMedia(node)` + `node.remove()`，看门狗靠下一拍 tick 的 `isConnected===false` 停表并删状态。

### 1.3 测试 `test/verify-video-stall-watchdog.mjs`（main，321 行）

- 直接 `new Function('with(__scope){'+SRC+'}')` 执行 `src/client/audio-playback.js`，mock video 的 `load()` 会 `paused=true; currentTime=0; totalFrames=0; readyState=2`。
- 覆盖：3s 无进展 load()+play()、resumeAt 记住 10、正常欠载 12s 不重启、前瞻缓冲存在但 3s 无进展才恢复、后台/让路/暂停不重启、`document.hidden` 不重启、回前台重新观察 3s 才恢复、后台冻结后第一拍不误判、意图暂停不计、恢复后假播放仍兜住（load=1）、readyState<2 不判定、ended/error/seeking 不计、反复无进展 5s/15s 最多 3 次（`gaps=5000,15000`、`load=3`）、上限后不再重试、稳定 15s 清零、清零后再停可恢复、元素移除停表删状态。
- 已在 `we-main-verify`（main 的解压副本）本地跑通：`node test/verify-video-stall-watchdog.mjs` → 全 PASS，末行 `ALL VIDEO STALL WATCHDOG CHECKS PASSED`；该测试已收入 `test/run-guards.mjs:133`。
- 测试**未覆盖**：真实 `load()`/rVFC 交互、Edge canvas 路径、scene 内嵌 MP4、currentTime 微抖判据、耗尽后手动重试重置。

## 2. 对照「设置窗让路恢复后卡死」现场逐条判断

现场（1.5.4 T7）：`paused=false, readyState=2, currentTime=17.06 恒定, totalVideoFrames=15456 恒定, buffered=[0,22.02], networkState=1, error=null`，设置窗已关（`data-we-settings-yield` 移除，`playing=true`），`hidden=false`。

| 看门狗条件（main） | 现场 | 是否满足 |
|---|---|---|
| `isConnected`（video 在 DOM） | 在 | ✅ |
| `videoStallInActiveLayer`（在 `#dsh-wallpaper-engine-layer` 内） | 在 | ✅ |
| `document.hidden !== true` | 页面可见（恢复由设置窗关闭触发） | ✅ |
| `paused === false` | `paused=false` | ✅ |
| `ended === false`（loop 视频） | ended=false | ✅ |
| `!video.error` | `error=null` | ✅ |
| `video.seeking !== true` | 非 seek 中 | ✅ |
| `readyState >= 2` | `readyState=2` | ✅ |
| `videoHasBufferedAhead`（`end(i) > ct+0.1`） | 22.02 > 17.16 | ✅ |
| `isEffectivelyPlaying()` | 设置窗已关 → `settingsYieldActive()` false；hiddenHold 无；`selection.playing=true` | ✅ |
| `typeof video.load === "function"` | 原生 video | ✅ |

**结论**：`videoStallEligible` 全部为真 → 恢复后进入计时。恢复后第一拍（`lastTime===null` 或 arm 时已置基线）开始计 `lastProgressAt`；每 1s tick 检查 `ct`/`frames` 均不变（17.06 / 15456）→ 约 3~4s 后调 `videoStallRecover` → `snap.time=17.06>0` ⇒ `resumeAt=17.06`；`video.load()` + 立即 `applyVideoPlayback(video)`（load 后 `paused` 变 true ⇒ `video.play()`；`loadeddata`/`canplay` 监听也会再补一次 play）；`loadedmetadata` 监听把 `currentTime` 设回 `Math.min(17.06, 22.02-0.05)=17.06`；`seeking` 期间 eligible 为假 → 观察窗重置不计时；seek 完成 ct 前进 → 重新观察。**约 3s 内不会误重启**：计时起点是恢复为 eligible 的首拍（arm/reset 置 `lastProgressAt=now`），未满 3s 不触发。

- 暂停/让路时不计时：`applyVideoPlayback` 在 `!isEffectivelyPlaying()` 时**同步** `resetVideoStallObservation`（:357），并 `video.pause()`；tick 里也有 `!eligible → reset`。设置窗打开期间 `data-we-settings-yield` → `occlusionReason` 返回「设置窗口打开(壁纸让路)」→ `isEffectivelyPlaying()` false ⇒ `paused=true` + 观察窗清零。✅（后台冻结很久回来后的第一拍不误判，测试也覆盖。）
- `liveWatchdogHeld()` 与本看门狗无关；视频看门狗的「让路/隐藏/失焦/空闲」全经 `isEffectivelyPlaying()` + `paused` 过滤，覆盖齐全。
- `load()` 之后 loop 与位置：`video.load()` 不清元素上的 `loop`/`autoplay`/`preload`/`playsinline`（`video-layer.js:264-278` 设的属性保留；轮播 `videoEnd` 档 `loop=false` 也保留）；位置由 `resumeAt` + `loadedmetadata` 恢复。真实 Edge 探针（probe2）确认：`load()` 后 `paused=false`、`ct=5.424`、`loop=true`、`frames=140`、`seekedTo=4`、`playAfterLoadOk=true`，rVFC 计数 196→232 持续增长 ⇒ rVFC 绘制循环在 load 后不中断（`src/client/media-frame.js:167-193` `weDrawTick` 每次 `requestVideoFrameCallback(weDrawTick)` 续挂）。

## 3. 盲点/残余缺口逐条

| # | 项 | 判断 | 说明与建议 |
|---|---|---|---|
| a | `load()` 后 `currentTime` 归 0 能否可播 | **能** | Edge 探针实证：load() 后立即 `play()` 立即 resolve（`playAfterLoadOk=true`），`loadedmetadata` 里 `currentTime=4` 生效且继续播到 5.42；`loop` 保留；rVFC 不失效。恢复路径可行。注意 `weDrawFrame` 在 load 期间 `videoWidth/Height=0` 会跳过绘制（`media-frame.js:106-111`），恢复新帧到来后 rVFC 回调会重画。 |
| b | stall 期间被暂停（设置窗让路）不该计时是否成立 | **成立** | `applyVideoPlayback` 在 `!isEffectivelyPlaying()` 路径**同步** `resetVideoStallObservation`（audio-playback.js:357）+ `video.pause()`；tick 中 `paused !== false` 也会走 `!eligible → reset`（:315-319）。设窗让路时 `isEffectivelyPlaying()` false（`occlusionReason` 的 `pauseOnSettings!==false && settingsYieldActive()`），且 `pauseOnSettings` 开关关掉（#597）后若仍让路 `data-we-settings-yield` CSS 也仍在，但 `pauseOnSettings===false` 时不暂停 ⇒ 看门狗也照常按「应播」计时——这是符合 #597 语义的。 |
| c | 3 次退避耗尽后只剩 `auto recovery stopped` | **是，缺口** | `videoStallRecover`（:288-295）打一次 `still stalled after 3 load attempts; auto recovery stopped (ct=… rs=…)` warn 后 return；tick 继续跑但每次 `attempts>=3` 直接 return（exhausted 不再打日志）。此时 `paused=false` 但界面仍显示「播放中」（`syncVideoState` 判 `!paused && !ended && !error`），无 UI 提示；`onTogglePlay` 重试分支只清 `wePlayRefused`（`src/client/handlers/playback-handlers.js:26-37`），**不重置 `videoStallStates` 的 attempts/exhausted/nextRetryAt** ⇒ 手动点播放也救不回来，只能刷新/换壁纸。属「现有看门狗未处理好」，建议作为 #571 的后续小修复（见 §5）。 |
| d | Edge canvas 路径、scene 内嵌 MP4 是否覆盖 | **覆盖** | Edge 画布路径（`src/wallpaper/video-layer.js:283-293`）是「屏外解码 `<video>` + `<canvas>`」，video 仍在层内 ⇒ `videoStallInActiveLayer` 真、其余条件同（`isEffectivelyPlaying`、paused 等）；看门狗 `load()` 作用于同一 video，canvas 由 rVFC 回调重绘（load 不清 rVFC）。scene 内嵌 MP4（`src/media-prep.js:480-505` `isSceneVideo`）是可见原生 `<video>`，走同一 `buildMedia → syncLayers → applyVideoPlayback → watchVideoState` 链。**注意**：Edge 分支下若用户关闭 `edgeCompat` 走的仍是同一 video 元素；无额外分支遗漏。 |
| e | `buffered=[0,22.02]` 完全缓冲但 stalled 是否照样触发 | **照样触发** | `videoHasBufferedAhead` 只看 `buffered.end(i) > ct+0.1`（:208-218），不判断「是否完全缓冲」；现场 22.02>17.16 ⇒ 满足。**反向盲点**：若 stalled 时 ct 已贴近 buffered 末端（缓冲欠载，如 17.06 与 22.02 之间的 5s 内其实还有数据，不算；但若 ct=22.0、end=22.02，差 <0.1）则被当「正常欠载」放过且不触发——设计刻意防误 load（测试「正常缓冲欠载连续 12 秒不触发」），但网络 IDLE（`networkState=1`）且剩余缓冲极小仍 stalled 时会漏检。 |
| f | `moved` 判据 | **理论盲点** | `moved = snap.time !== st.lastTime || frames 变`（:333-334）——currentTime 任意浮点微变（如 17.06↔17.060001 抖动）即算「有进展」，若帧数冻结会被永久放过。现场 ct 恒定（17.06），故不触发；建议阈值化（如 `Math.abs(dt) > 1e-3` 或仅依赖 `totalVideoFrames` 单调增）。 |
| g | 根因 | **未修，新 issue** | 看门狗只是 3s 后 `load()` 兜底；「暂停→恢复后为何进入假播放」未定位（很可能 Chromium 解码器/合成器状态，或 120fps 素材 + 设置窗玻璃 backdrop-filter 叠加）。#571 关闭前应注明是 watchog 缓解而非根因；「点暂停/播放只翻 paused」的现象在 #572 下也仍存在（手动播放不重置看门狗），只是 3s 后自动兜底。 |
| h | 3 次成功的「缓解」是否保留位置 | **是** | `resumeAt = snap.time`（:306）只在 `snap.time > 0` 设；`loadedmetadata` 监听 `Math.min(at, dur-0.05)`（client.js:1434-1436）避开片尾；`loadedmetadata` 后 `st.resumeAt=0` 防重复 seek。 |

## 4. 发版后回归清单（#572 进 npm 版后）

### 4.1 同步与前置检查

1. `npm view dsh-plugin-wallpaper-engine version` 确认 > 1.5.4（或 `dist-tags` 含 #572 的版本）；在隔离引擎 33080（`dsh-test-engine`）装该版本并按需重启引擎（宿主 `lib/*.js` 改动需重启；客户端改动刷新页面即可）。
2. 确认安装版 `…\profiles\web\node_modules\dsh-plugin-wallpaper-engine\lib\client.js` 含 `VIDEO_STALL_AFTER_MS`、`armVideoStallWatch`、`video-resume`、`no progress (ct=` 字符串；同法确认 1.5.4 不含（负对照）。
3. 诊断日志：`dsh-test-engine\we-data\diag\http.jsonl`（`video-resume` tag，`lvl=warn`）；浏览器 DevTools 里 `video` 元素快照（`paused/readyState/currentTime/totalVideoFrames/buffered/networkState/error`）。

### 4.2 步骤与判据

- **R1（核心，T7 复现）**：选视频壁纸 3258614220（120fps 21.97s loop），播放中打开设置窗（玻璃模式）→ 等 ≥3s（壁纸让路暂停）→ ESC 关闭。
  - 预期：恢复播放；若仍进入假播放（paused=false、ct/fr 冻结、rs=2），恢复后约 3~4s 出现 warn `video-resume · no progress (ct=17.06 rs=2) -> load() restart 1/3`；随后 ct 从 0 起、经 loadedmetadata 跳回 ~17.06 继续推进、画面恢复；**不应出现** `auto recovery stopped`。
  - 判据：无需手动刷新/换壁纸即恢复；diag 最多 1 条 restart 日志（正常一次即愈）。
- **R2（不误触发）**：正常播放 → 切标签页隐藏 → 切回（`pauseOnHidden=true`）；打开/关闭设置窗；失焦/空闲（按配置开关触发）各一次。预期：这些期间及恢复后 3s 内**无** `no progress ... load() restart`；切回/关窗后恢复播放，diag 只有 `play-state`/`beat` 类日志。
- **R3（正常欠载不误 load）**：对视频源做网络节流或临时断流（若难以控源，可在 DevTools 用带宽限制/暂停请求），观察 12s：预期无 `load() restart`（`videoHasBufferedAhead` 为假 ⇒ 不计停滞）。
- **R4（稳定 15s 清零）**：一次成功 restart 后让视频连续正常播 15s 以上，再制造一次假播放（重复 R1）：预期仍能 `restart 1/3`（attempts 已清零；diag 上两次 restart 之间隔了 15s+ 稳定段）。
- **R5（手动/暂停语义）**：假播放出现后、未到 3s 时点「暂停」→ 立即停止计时（`paused=true` ⇒ eligible=false，观察窗清零）；点「播放」→ 继续计时，3s 后仍会 restart（现状）。确认不出现「暂停后仍 load()」。
- **R6（次要路径）**：选一张有 `sceneVideo` 的 scene 壁纸、以及一张走 Edge 画布镜像（`edgeCompat` 开）的视频壁纸，各重复 R1；预期同样被 load() 兜住。R7（可选，耗尽场景）：人造持续 stalled（断网/损坏文件），确认只出现 3 条 `restart i/3` + 1 条 `auto recovery stopped (ct=… rs=…)`，此后不再自动 load；记录为已知限制（见 §5 缺口 c）。
- **R8（1.5.4 对照）**：保持 1.5.4 的隔离副本或记录，对照同步骤无 `video-resume` 日志（证明确实由 #572 生效）。

### 4.3 要看的 diag 日志字符串

- `video-resume · no progress (ct=<当前秒> rs=<readyState>) -> load() restart <1|2|3>/3`（warn；成功触发标志）
- `video-resume · still stalled after 3 load attempts; auto recovery stopped (ct=<秒> rs=<readyState>)`（warn；耗尽标志）
- 辅助定位：`play-state · playing=false hold=设置窗口打开(壁纸让路) hidden=0 focus=1 occlusion-recheck`、`tab-visible`、`beat · playing=true`（确认恢复时刻）。
- 日志格式：`[we-live <build>·p<page>] video-resume · <text>`（`src/live-layer/diag.js:40-57` 发送，`lib/routes/diag.js:143-150` 解析）。

### 4.4 预期修复后结果

ESC 关设置窗后约 1s 恢复；若浏览器的假播放态仍出现，3~4s 内自动 `load()` 重启一次并回到 17.06 继续播放，无需用户操作；正常场景无任何 restart 日志；极端持续失效最多 3 次重启后停止并留 `auto recovery stopped`（已知限制）。

## 5. 可选后续修复点（文件/函数 + 思路）

1. **耗尽后无恢复路径（现有看门狗，小修）**：`src/client/audio-playback.js` `videoStallRecover`（:287-295）+ `src/client/handlers/playback-handlers.js` `onTogglePlay`（:26-37）。思路：用户显式重试（`onTogglePlay` 的 retry 分支或 `applyVideoPlayback` 收到新的 `play()` 意图）时，对 `videoStallStates.get(v)` 清零 `attempts/exhausted/nextRetryAt` 并调用 `video.load()`（或至少重排 3s 观察）；同时把 `exhausted` 通过 `selection.videoError` 或新 transient 展示「自动恢复已停止，请刷新/换壁纸」。属现有看门狗未处理好。
2. **`moved` 判据微抖（现有看门狗，健壮性）**：`videoStallTick`（:333-334）。思路：加阈值 `Math.abs(snap.time - st.lastTime) > 1e-3` 或优先用 `totalVideoFrames` 单调增；防止 ct 抖动掩盖帧冻结。属现有看门狗未处理好（理论）。
3. **缓冲末端欠载误放（现有看门狗，边界）**：`videoHasBufferedAhead`（:208-218）。思路：当 `video.networkState === 1`（IDLE）且 buffered 已覆盖 [0, ct+ε] 但 ct 不再前进时仍视为停滞；或区分「无前向数据且 networkState 为 LOADING」才当正常欠载。属现有看门狗未处理好（边界）。
4. **根因（新 issue）**：假播放态本身的成因未定位（暂停→恢复后 Chromium 解码器不产帧；120fps 素材、玻璃模式 backdrop-filter 叠加可能是诱因）。看门狗是兜底；#571 可标注「由 #572 缓解，根因另开 issue」，后续可用 `chrome://media-internals` / `video.getVideoPlaybackQuality` 与 `HTMLVideoElement` 状态在复现时采集。属新 issue。
5. **测试补齐（现有测试）**：`test/verify-video-stall-watchdog.mjs` 增加：耗尽后手动重试重置、ct 微抖不计进展、buffered 末端边界、Edge canvas/sceneVideo 至少静态接线断言（可 mock 层）。属现有测试缺口。

## 6. 明确结论

**#571 的「设置窗让路恢复后卡死」这一条，能靠 #572 发版解决到「自动恢复、无需手动刷新」的程度**——现场逐条满足 `videoStallEligible`（§2 表），3s 无进展必然触发 `load()` 重启，`resumeAt` 保留 17.06、`loop` 保留、真实 Edge 探针证明 load 后 play/seek/rVFC 均可恢复（§3a）。但：(1) 这是 watchog 缓解，不是根因修复；(2) 3 次耗尽后无自动/手动恢复路径（需 §5-1 小修）；(3) 1.5.4 安装版不含该代码，必须等含 #572 的 npm 版本发布后按 §4 清单在隔离引擎 33080 复验一次，才算对 #571 闭环确认。

---
附：本地复核命令与证据
- `git -C wallpaper-engine-fork show origin/main:src/client/audio-playback.js`（看门狗 :159-379）；`show origin/main:src/client.js`（watchVideoState :1391-1441，isEffectivelyPlaying :1343-1351，occlusionReason :1282-1293）。
- `cd we-main-verify && node test/verify-video-stall-watchdog.mjs` → `ALL VIDEO STALL WATCHDOG CHECKS PASSED`（含 `gaps=5000,15000`、`load=3`）。
- Edge 探针：`we-rvfc-test\probe2.html`（8s MP4，tab 893860010 已关；server job 已停）。load() 前 rvfc=196 → 后 232；`playAfterLoadOk=true`；`seekedTo=4`；`ct=5.424`；`loop=true`；`frames=140`。
