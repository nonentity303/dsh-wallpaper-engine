# 自动暂停（人离开空闲）期间点播放按钮没反应 —— 修复方案提案（#599）

分析对象：`origin/main` = `313f08f7`（工作树旧分支未动；只读 `git show`）。实施前请从 `origin/main` 建干净分支，本提案不改工作树。

## 0. 结论（先说结果）

**推荐方案 (a)：`onTogglePlay()` 在「自动暂停态」下不翻转 `selection.playing`，改为立即重查 `/idle`（绕过节流、合并 in-flight），回包后由 `pollIdle` 自己 `emit()` 恢复。** 不采用「用户手势覆盖 autoPauseReason」的 (b)：那会绕过 #597 的总开关/子开关门控，尤其与 `pauseOnSettings` / `pauseOnBattery` 语义冲突。

最小改动 3 处（同一个内联扁平作用域，不需要新模块）：

1. `src/client.js`：新增两个模块级桥变量 `idleRecheckNow`、`pointerDownAutoPause`（`idleAwayActive` 声明的同一段）。
2. `src/client/plugin-apply.js` 的 idle 轮询块：`pollIdle` 增加 in-flight 合并（`idleInflight`），并注册 `idleRecheckNow = () => pollIdle()`；`onIdleWake` 在 pointerdown 时记录「按下发生在自动暂停态」；cleanup 复位。
3. `src/client/handlers/playback-handlers.js` 的 `onTogglePlay()`：自动暂停态分支（含按下标记的竞态加固）先于现有的「重试播放」分支；不翻 `playing`、回包前不 `emit()`。

## 1. 根因（两条点击路径）

`onTogglePlay()`（`src/client/handlers/playback-handlers.js:26-37`）现在是：

```js
function onTogglePlay() {
  if (selection.playing && playbackIsVideoLike(selection) && !selection.videoPlaying) {
    const layer = document.getElementById(LAYER_ID);
    const v = layer && layer.querySelector("video");
    if (v && v.dataset) delete v.dataset.wePlayRefused;
    setTransient("videoError", "");
    emit();
    return;
  }
  setTransient("playing", !selection.playing);
  emit();
}
```

空闲自动暂停时 `selection.playing` 仍是 `true`（用户意图），`isEffectivelyPlaying()` 由 `occlusionReason()` 的 `pauseOnIdle && idleAwayActive` 挡住（`src/client.js:1286`）。

- **视频类壁纸**（`type === "video"` 或 `scene.sceneVideo`，且非 live render）：元素被 `applyVideoPlayback` 的 `!isEffectivelyPlaying()` 分支 `pause()`，`syncVideoState()` 把 `videoPlaying` 写成 `false`；快捷面板按钮文案 `playbackLive ? 暂停 : 播放` 因此显示「播放」。点击时命中上面的「重试播放」分支：清拒绝标记 + `emit()` → `syncLayers` → `applyVideoPlayback` → 复算 `isEffectivelyPlaying()` 仍为 `false`（`idleAwayActive` 还在）→ `pause()`。**点了没反应**。
- **实时场景/网页壁纸**（`isLiveScene` ⇒ `playbackIsVideoLike === false`）：按钮 `playbackLive = sel.playing = true` 显示「暂停」；点击落到最后一行 `setTransient("playing", false)` → **记成用户暂停**；之后 `/idle` 回 `idle-back` 清掉 `idleAwayActive`，`isEffectivelyPlaying()` 仍因 `selection.playing === false` 为假 → 停在「用户暂停」，用户必须再点一次。这对应 #599 diag 的 `beat · playing=false hold=用户暂停`。

**放大链**：`onIdleWake`（`plugin-apply.js:228-234`）在 `pointerdown` 上发 `/idle`（节流 1s，且只在 `idleAwayActive` 为真时发）；`click` 在其后。回包前 `idleAwayActive` 仍是 `true`，旧 `onTogglePlay` 在同步阶段就翻状态并 `emit()`，回包后 `emit()` 也没用了：意图已被写错。`/idle` 判定在宿主（`lib/routes/idle.js`：`away = locked || (offSec > 0 && idleSec >= offSec)`），点击本身会更新 Windows `LastInputInfo`，所以**不需要真的移动鼠标**；只是旧代码没在点击时重新取这个事实、且把意图翻反了。测试环境的 CDP 点击不更新系统 `LastInputInfo`，所以隔离引擎 33080 里要真实移动鼠标才会让 `idleSec` 归零（#599 复现里的 `idleSec 6~7`）。

## 2. 方案比较

### (a) 推荐：自动暂停态不翻意图 + 立即重查 `/idle`

- `selection.playing` 只表示「用户意图」。自动暂停期间它本来就是 `true`；点击按钮的语义是「我要现在播」，不是「用户暂停」。
- 点击本身就是输入，`/idle` 马上会给出 `idleSec≈0`；立即重查（不等 15s 那一拍、不受 `onIdleWake` 的 1s 节流）后 `pollIdle` 把 `idleAwayActive` 清掉并 `emit()` → `applyVideoPlayback` / live 控制链自然恢复。
- 其它自动暂停源（hidden / covered / blur / battery / settings）**不由点击清除**：分支直接 `return`（不翻 `playing`、不越过门控），等条件自然消失后自动恢复。
- 唯一新增的「动作」是让 idle 条件源**立刻复测**；判定源仍是 `occlusionReason()`/`autoPauseReason()`（#597 的唯一判定链）。

### (b) 不推荐：用户手势覆盖（置「用户强制播放」位直到下一轮确认）

- 与 #597「总开关总门控」冲突：总开关打开时，`pauseOnHidden/pauseOnSettings/pauseOnCovered/pauseOnBlur/pauseOnBattery` 是用户显式选的条件；一次点击就把它们整体绕过，会破坏：
  - `pauseOnSettings`：设置窗还开着就播放，壁纸在设置窗背后跑（省电/画面让路语义失效）；
  - `pauseOnBattery`：电池供电下点击后继续耗电；
  - `pauseOnHidden` / `pauseOnBlur`：通常点不到，但一旦能点到，语义同样错。
- 与已有状态重复：`selection.playing === true` 已经编码「用户想播」；再加「强制」位要自己定义何时清（下一次 `pollIdle` 回包？away 仍 true 就清 ⇒ 播一下又停；不清 ⇒ 子开关永久失效到某轮确认）。
- 只在「原因是 idle 且点击使 `/idle` 归零」这一种情形有意义，而那正是 (a) 的自然结果。**结论：不做 (b)。**

### 对 pauseOnHidden / pauseOnSettings 的语义

- `pauseOnHidden`：页面隐藏时用户点不到按钮；修复不改变它（`hiddenHoldActive` 仍由 `applyHiddenHold` 1200ms 防抖维护）。
- `pauseOnSettings`：设置窗让路期间点击播放按钮（就发生在设置页里），修复后**不会**把 `playing` 翻成 `false`（修复前会，导致关设置窗后壁纸不恢复、还要再点一次），也**不会**越过让路强行播放；关窗后 `settingsYieldActive()` 变假 → 下一次 `emit()`（`onOcclusionChange` 的 window focus/visibilitychange 监听、3s 复核或点击重查触发的 emit）即恢复。这与 #597 一致：自动暂停仍是暂停，用户意图保持为播放。

## 3. 函数级 diff 草稿

### 3.1 `src/client.js`（`let idleAwayActive = false;` 附近，约 1238 行）

```diff
 let idleAwayActive = false;
+// #599：立即重查 `/idle` 的桥（由 apply(ctx) 的轮询块注册；onTogglePlay 在自动暂停态点击时调用）。
+// 同一瞬间 pointerdown 唤醒与 click 共享 pollIdle 的 in-flight 请求，不重复打宿主探针。
+// eslint-disable-next-line prefer-const -- 跨片段写入：src/client/plugin-apply.js 注册/清理
+let idleRecheckNow = null;
+// #599：pointerdown 时若处于自动暂停态，记下时间戳；click 若在其后 1.5s 内到达，即便回包
+// 已先清掉 idleAwayActive，本次点击也算「恢复手势」，不得再翻转成用户暂停。
+// eslint-disable-next-line prefer-const -- 跨片段写入：src/client/plugin-apply.js 记录，playback-handlers.js 消费
+let pointerDownAutoPause = 0;
```

> 说明：这两个名字放在 `autoPauseEnabled()` **之前**（不在 `verify-auto-pause-policy.mjs` 的 `autoPauseEnabled..isEffectivelyPlaying` 切片内），不会改变 A1–A7 的 vm 沙箱；C 组测试会自带桩。

### 3.2 `src/client/plugin-apply.js`（idle 段 200–244 行）

```diff
       const IDLE_POLL_MS = 15000;
       let idleWatch = 0;
       let idleSupported = null;
+      let idleInflight = null;
-      const pollIdle = async () => {
+      const pollIdle = async () => {
         if (disposed || idleSupported === false) return;
         if (typeof document !== "undefined" && document.hidden === true) return;
-        const r = await apiFetch("/idle");
-        if (disposed || !r || !r.ok || !r.data || typeof r.data !== "object") return;
-        idleSupported = r.data.supported === true;
-        if (!idleSupported) return;
-        const offSec = Number(r.data.offSec);
-        const idleSec = Number(r.data.idleSec);
-        // offSec 0 = 永不熄屏 ⇒ 这条阈值不成立；锁屏则与阈值无关，立刻算「人离开」。
-        const away = r.data.locked === true
-          || (Number.isFinite(offSec) && offSec > 0 && Number.isFinite(idleSec) && idleSec >= offSec);
-        if (away === idleAwayActive) return;
-        idleAwayActive = away;
-        // 留痕：事后能一眼看出"那段时间为什么壁纸停了"（与 occlusion-recheck 同一族）。
-        try { liveLog("play-state", liveStateBrief(away ? "idle-away" : "idle-back")); } catch { /* ignore */ }
-        emit();
+        // #599：pointerdown 唤醒与紧随其后的 click 会同时来取 —— 合并成一个在途请求。
+        if (idleInflight) return idleInflight;
+        idleInflight = (async () => {
+          const r = await apiFetch("/idle");
+          if (disposed || !r || !r.ok || !r.data || typeof r.data !== "object") return;
+          idleSupported = r.data.supported === true;
+          if (!idleSupported) return;
+          const offSec = Number(r.data.offSec);
+          const idleSec = Number(r.data.idleSec);
+          // offSec 0 = 永不熄屏 ⇒ 这条阈值不成立；锁屏则与阈值无关，立刻算「人离开」。
+          const away = r.data.locked === true
+            || (Number.isFinite(offSec) && offSec > 0 && Number.isFinite(idleSec) && idleSec >= offSec);
+          if (away === idleAwayActive) return;
+          idleAwayActive = away;
+          // 留痕：事后能一眼看出"那段时间为什么壁纸停了"（与 occlusion-recheck 同一族）。
+          try { liveLog("play-state", liveStateBrief(away ? "idle-away" : "idle-back")); } catch { /* ignore */ }
+          emit();
+        })();
+        try { await idleInflight; } finally { idleInflight = null; }
       };
+      // #599：点击播放按钮时立即重查一次（绕开 onIdleWake 的 1s 节流；不等 15s 那一拍）。
+      idleRecheckNow = () => pollIdle();
...
-      const onIdleWake = () => {
+      const onIdleWake = (ev) => {
+        // #599：pointerdown 先于 click；记录按下瞬间是否在自动暂停态，供 onTogglePlay 识别
+        // 「本次点击起始于自动暂停」的恢复手势（即使 /idle 回包已先一步把状态恢复）。
+        if (ev && ev.type === "pointerdown") {
+          pointerDownAutoPause = (typeof autoPauseReason === "function" && selection.playing && autoPauseReason() !== "")
+            ? Date.now() : 0;
+        }
         if (disposed || !idleAwayActive) return;
         const now = Date.now();
         if (now - idleWakeAt < 1000) return;
         idleWakeAt = now;
         pollIdle().catch(() => { /* ignore */ });
       };
```

cleanup（约 337–358 行）：

```diff
         if (idleWatch) { try { clearInterval(idleWatch); } catch { /* ignore */ } idleWatch = 0; }
         // 模块级的「人离开」状态必须一起复位：停用/热重载时若正处在离开态，下一次挂载在
         // `/idle` 回包前会继续卡在暂停链里。
         idleAwayActive = false;
+        idleRecheckNow = null;
+        idleInflight = null;
+        pointerDownAutoPause = 0;
```

注意保留 `verify-logging.mjs` R8 的正则字面：`/apiFetch\("\/idle"\)/`、`/IDLE_POLL_MS/`、`/document\.hidden === true\) return;/`、`/idleSupported === false\) return;/`、`/clearInterval\(idleWatch\)/`、`/idleAwayActive = false;/`、`/visibilitychange", onIdleWake\)/` 全部仍在（`pollIdle` 仍是 async，开头两行 `return;` 字形未改）。

### 3.3 `src/client/handlers/playback-handlers.js`（`onTogglePlay`，26–37 行）

```diff
 function onTogglePlay() {
+  // #599：自动暂停期间（人离开空闲 / 设置窗让路 / 遮挡 / 失焦 / 电池 / 软渲染）的点击是
+  // 「我要它现在播」，不是「用户暂停」。绝不能把 playing 翻成 false —— 那会被记成用户
+  // 暂停，之后 /idle 回来也起不来（#599）。先立刻重查 /idle（点击本身是输入，宿主探针
+  // 会给出 idleSec≈0）：回包清掉 idleAwayActive → pollIdle 自己 emit → 恢复播放。
+  // 其余自动暂停条件不归点击管（#597 总开关总门控），保持原状态等条件消失。
+  // pointerdown 的按下标记处理「回包先于 click」的竞态：按下时还在自动暂停、抬手时已恢复，
+  // 迟到的 click 不得再把刚恢复的播放翻成暂停。
+  const pressedInAutoPause = pointerDownAutoPause > 0 && Date.now() - pointerDownAutoPause < 1500;
+  pointerDownAutoPause = 0;
+  const autoPauseNow = selection.playing && typeof autoPauseReason === "function" ? autoPauseReason() : "";
+  if (selection.playing && (autoPauseNow || pressedInAutoPause)) {
+    if (idleAwayActive && typeof idleRecheckNow === "function") {
+      const p = idleRecheckNow();
+      if (p && typeof p.then === "function") p.catch(() => { /* 这一拍取不到：下一拍 15s 再来 */ });
+    }
+    return; // 不翻 playing、不先 emit —— 回包后由 pollIdle 的 emit 恢复
+  }
   if (selection.playing && playbackIsVideoLike(selection) && !selection.videoPlaying) {
     const layer = document.getElementById(LAYER_ID);
     const v = layer && layer.querySelector("video");
     if (v && v.dataset) delete v.dataset.wePlayRefused; // 清掉拒绝标记才能重试
     setTransient("videoError", "");
     emit(); // syncLayers → applyVideoPlayback 会重新 play()
     return;
   }
-  setTransient("playing", !selection.playing);
-  emit();
+  const next = !selection.playing;
+  setTransient("playing", next);
+  emit();
+  // 「用户暂停」态点击恢复时若系统正判人离开（autoPauseReason 此时非空），顺手立刻重查 ——
+  // 这次点击也是用户输入，不该干等 15s。
+  if (next && idleAwayActive && typeof idleRecheckNow === "function") {
+    const p = idleRecheckNow();
+    if (p && typeof p.then === "function") p.catch(() => { /* ignore */ });
+  }
 }
```

语义检查：
- `selection.playing === false`（用户暂停）且 `idleAwayActive === true`：`autoPauseNow` 因 `selection.playing` 为假而取 `""`，`pressedInAutoPause` 条件带 `selection.playing` 也为假 → 走正常翻转 `false → true`，然后触发重查 idle（新增），恢复不被 15s 饿死。**不会**把用户暂停态误判为自动暂停。
- 总开关关闭（`autoPauseEnabled:false`）：`autoPauseReason() === ""` → 正常翻转（A3/A4 行为不变）。
- 视频类被浏览器拒绝（`videoPlaying=false`、无自动暂停原因）：走原「重试播放」分支（verify-playback-controls B1–B9 不变）。
- `pointerDownAutoPause` 只在有效 pointerdown 时被 `onIdleWake` 刷新（window capture）；键盘 Enter/Space 的 click 没有 pointerdown，按 1.5s 过期判定，不会长期残留误吞一次点击。

## 4. 时序（pointerdown → click → 回包）

1. `pointerdown`（window capture 的 `onIdleWake`）：记录 `pointerDownAutoPause`；若 `idleAwayActive` 且距上次 >1s → `pollIdle()` 发 `/idle`（`idleInflight` 置位）。
2. `click`（React `onClick: onTogglePlay`，同一手势稍后）：`autoPauseNow` 非空（`idleAwayActive` 尚未被回包清）或 `pressedInAutoPause` → **不写 `setTransient("playing")`、不 `emit()`**；调 `idleRecheckNow()` → 因为是同一在途请求，直接返回 `idleInflight`；`return`。
3. `/idle` 回包：`away=false` → `idleAwayActive=false` → `liveLog("play-state", "idle-back")` → `emit()`（同步广播 `syncLayers` / `applyEffects` / React store）→ `applyVideoPlayback` 见 `isEffectivelyPlaying() === true` → `video.play()` → `syncVideoState` 写 `videoPlaying=true` → 再 `emit` → 面板显示「播放中 / 暂停」。
4. 若回包仍 `away=true`（真实离开 / 锁屏 / 测试环境 CDP 点击未更新 `LastInputInfo`）：`away === idleAwayActive` → `pollIdle` 直接返回、不 `emit`；`selection.playing` 仍为 `true`，状态仍显示「自动暂停（人离开(空闲)）」。**不会**变成「用户暂停」；用户真实移动鼠标或下一次 15s 轮询后恢复。
5. **回包前 `emit()` 的后果**（旧实现）：同步 `emit()` 会跑完整 `syncLayers`→`applyVideoPlayback`，因 `idleAwayActive` 还在 → `pause()`；UI 立即显示「已暂停/用户暂停」；回包 `idle-back` 再 `emit()` 时 `selection.playing` 已 `false` → 停在用户暂停。所以修复必须是「先发请求、回包后 emit」，而不是「先翻 playing、回包后再修」；也**不做乐观更新**（避免面板闪一次播放中）。
6. 回包先于 click 的竞态：`pointerDownAutoPause` 在 pointerdown 已记为真；回包恢复后 click 到达 → `pressedInAutoPause` 为真且 `selection.playing` 仍真 → 走自动暂停分支 `return`（不再翻成暂停）；`idleRecheckNow` 不再重复发（`idleAwayActive` 已 false）。若没有这条加固，用户长按/慢抬手会「播了一下又被暂停」。

## 5. 测试

### 5.1 `test/verify-auto-pause-policy.mjs`（现有 15 项保持绿，新增 C1–C6 共约 6 项）

现有 A1–A7、B1–B8 不改断言。追加（读 `src/client/handlers/playback-handlers.js` 的 `playbackIsVideoLike + onTogglePlay` 切片，在同一个 vm context 里加载；prelude 补桩）：

```
// 追加到 prelude：
'let idleRecheckNow = null;',
'let pointerDownAutoPause = 0;',
'let __writes = []; let __emits = 0;',
'const LAYER_ID = "layer";',
'document.getElementById = function () { return null; };',
'function setTransient(k, v) { __writes.push([k, v]); if (k === "playing") selection.playing = v; }',
'function emit() { __emits++; }',
'function liveRenderEnabled() { return false; }',        // playbackIsVideoLike 需要（weT 已在上方 prelude 定义，勿重复）
'function __setIdleRecheck(fn) { idleRecheckNow = fn; }',
'function __idleBack() { idleAwayActive = false; emit(); }',
```
（在现有 `__reset` 追加 `__writes = []; __emits = 0; idleRecheckNow = null; pointerDownAutoPause = 0;`。）

- **C1 自动暂停态点击不翻意图、触发重查**：`__reset({ idleAway: true, selection: { playing: true, url: "/x", type: "video" } })`；`__setIdleRecheck(() => { rechecks++; return Promise.resolve(); })`；调 `onTogglePlay()` → 断言 `selection.playing === true`、`__writes` 中没有 `["playing", false]`、`__emits === 0`、`rechecks === 1`。
- **C2 重查回包清掉 idle → 有效播放恢复**：异步版：`__reset({ idleAway: true, selection: { playing: true, url: "/x", type: "video" } })`；`__setIdleRecheck(async () => { __idleBack(); })`；`onTogglePlay()`；`await Promise.resolve(); await Promise.resolve();` → `isEffectivelyPlaying() === true`、`autoPauseReason() === ""`。
  - ⚠️ 注：C2 是**桩**（`__idleBack` 只模拟回包），被实测的能力是「切换后有效播放恢复」；真实 `pollIdle` 的 `away===idleAwayActive` 分支返回、`idle-back` 日志与 `emit()` 由 5.2 的源码契约 + 人工复现覆盖。若 vm 是同步执行的 check（现有 `check(name, fn)` 是同步），C2 需先 `await` 或改成同步断言（`__idleBack()` 在桩里同步调用也可，只是真实实现是异步，别在 C2 里断言 Promise 链细节）；C1–C6 的最终形态以实现时能通过为准，保持判据有牙（负对照见 C6）。
- **C3 用户暂停态不误入自动暂停分支**：`__reset({ idleAway: true, selection: { playing: false, url: "/x" } })`；`onTogglePlay()` → `selection.playing === true`（正常恢复）。
- **C4 总开关关闭时点击照常翻转**：`__reset({ idleAway: true, selection: { playing: true, autoPauseEnabled: false } })`；`onTogglePlay()` → `selection.playing === false`、`__writes` 含 `["playing", false]`。
- **C5 设置窗让路（非 idle）点击不翻意图、不越门控**：`__reset({ yield: true, selection: { playing: true } })`；`onTogglePlay()` → `selection.playing === true`、`__emits === 0`。
- **C6 负对照**：把 `if (selection.playing && (autoPauseNow || pressedInAutoPause))` 分支摘掉（字符串替换为 `if (false)`）→ C1 判据必须判红（`selection.playing` 变 false）。C1–C5 的桩里 `idleRecheckNow` 必须由测试注入；**不注入时**（`null`）自动暂停态点击也应 `selection.playing === true`、`__emits === 0`（只是不重查），C1 可加这一条防「不设桥就崩」。

### 5.2 现有接线断言补充（B9，源码契约）

- `src/client/handlers/playback-handlers.js` 含 `autoPauseReason`、`idleRecheckNow`、`idleAwayActive`、`pointerDownAutoPause`，且自动暂停分支在 `playbackIsVideoLike(...) && !selection.videoPlaying` 分支之前。
- `src/client/plugin-apply.js` 含 `idleInflight` 合并、`idleRecheckNow = () => pollIdle()`、cleanup 的 `idleRecheckNow = null` 与 `pointerDownAutoPause = 0`；`onIdleWake` 以 `ev` 参数记录 pointerdown。
- `src/client.js` 含 `let idleRecheckNow = null;`、`let pointerDownAutoPause = 0;`（跨片段写入注释）。
- 负对照：删掉 `idleRecheckNow = () => pollIdle()` → B9 判红。

### 5.3 受影响的既有测试与处理

- `test/verify-logging.mjs` R8：保持现有 6 个正则的字面（`pollIdle` 开头两行 `return;` 不改、`apiFetch("/idle")` 仍在小写/同一行位置）；`idleWakeEvents`/`visibilitychange", onIdleWake)` 不变。**无需改断言**；若改写 `pollIdle` 时改成 `return Promise.resolve()` 会让 R8 判红，别改。
- `test/verify-layer-ownership.mjs`：`teardownViolations` 的 mock scope（约 438 行）补 `idleRecheckNow: null, idleInflight: null, pointerDownAutoPause: 0`（cleanup 里是赋值，不读，但补键消除 scopeMiss 风险）。
- `test/verify-playback-controls.mjs`：环境无自动暂停原因（`autoPauseReason() === ""`），B1–B9 走原分支；构建产物后必须重跑。
- `test/verify-client.mjs`、`test/verify-picker-model.mjs`、`test/verify-scene-live.mjs`：只断言调用点/上下文，不改 UI 文案，预期不变。
- 新增测试若**新建文件**并加入 `test/run-guards.mjs` 的 verify 步骤表，必须同步 `test/fixtures/verify-chain.json`（`node test/verify-guard-chain.mjs --write-fixture`）；为最小化，推荐把 C 组直接并入 `test/verify-auto-pause-policy.mjs`，不改步骤表。

### 5.4 验证命令（在干净分支 / 临时 worktree 执行；不要在旧分支工作树）

```powershell
cd wallpaper-engine-fork
node scripts/build-client.mjs                 # 或 node test/verify-client-sync.mjs，重建 lib/client.js
node test/verify-auto-pause-policy.mjs        # 15 → 21 项全绿
node test/verify-playback-controls.mjs
node test/verify-logging.mjs
node test/verify-layer-ownership.mjs
node test/verify-client.mjs
node test/verify-idle-route.mjs
node test/verify-video-stall-watchdog.mjs
node test/verify-occlusion-client.mjs
npm run lint
npm run verify:static
npm run verify                                 # 整链（test/run-guards.mjs verify）
```

人工复现（隔离引擎 33080，参考 #599 步骤）：制造 `idleSec >= offSec` 的 `/idle` 回包（或 `locked=true`）→ 等 `hold=人离开(空闲)` → 点快捷面板播放按钮 → 期望 immediate 重查后恢复；若环境是 CDP 点击，`idleSec` 不归零时保持「自动暂停」而不是「用户暂停」。

## 6. 风险清单

1. **系统空闲重新触发**：`away` 只由宿主 `/idle` 决定；点击后 `idleSec` 归零 → 不会立刻再触发（阈值默认 240s+）。但若宿主 `parseVideoIdle` 的 AC=0 分支仍把 DC 阈值当 AC 阈值（`lib/routes/idle.js:94-103` `if (ac === 0) return dc;`，issue #599 附带抱怨），用户不碰鼠标 240s 后又会自动暂停——那是独立问题，建议另开修复（AC=0 常亮屏时是否停用离人阈值需产品定；`offSec=0` 会让 `offSec > 0` 自然不判 away，但锁屏仍能判）。
   - 若 `offSec` 取不到（探针尚未就绪，`currentOffSec()` 返 -1）：`away=false` 会把 `idleAwayActive` 清掉——现有行为，不在本次改动范围。
2. **两处入口**：`onTogglePlay` 是唯一实现（`src/ui/quick-panel.js:480`、`share picker-component.js`、`packages/media-bridge/src/wallpaper-current-section.js:78`、`src/picker/picker-modal.js:146-163` 全部调它），一改全生效。**文案不一致仍存在**：live 场景自动暂停时按钮文案仍显示「暂停」（`playbackLive = sel.playing = true`），点击却按「恢复」处理不动意图；`picker-modal` 的关闭卡用 `!sel.playing` 判 paused。建议作为可选第二步：按钮文案改为按「有效播放态」判（`playbackLive && !(autoPauseReason())`），涉及 quick-panel、media-bridge、picker-modal 三处渲染器，需另跑 verify-client/verify-picker-model/verify-scene-live；不放进本次最小 diff，以免扩大回归面。
3. **与 #572 视频看门狗共存**：看门狗在 `!isEffectivelyPlaying()` 时走 `resetVideoStallObservation` + `pause()`；本次改动不引入新的 `emit`（回包前不 emit），恢复时仍走原有 `emit → applyVideoPlayback → play()` 链、`watchVideoState` 重新计时；不会有「暂停期计时」误判。必须重跑 `verify-video-stall-watchdog.mjs`。
4. **#597 既有测试**：不修改 `autoPauseReason`/`occlusionReason`/`isEffectivelyPlaying` 的任何一行；A1–A7（含 A3 总开关关闭、A4 子开关、A6 用户暂停、A7 后缀）与 B1–B8 应全绿；B6 的 4 个 toggle handler 正则与 picker/quick ctx 文本不受影响。`verify-logging` R8 正则需字面保留（见 3.2 注意）。
5. **请求风暴 / 并发**：`pointerdown` 唤醒与点击重查共享 `idleInflight`；连点在前一请求在途时复用，不会排队打爆长驻 PowerShell 探针（探针 5s 超时队列）。仅当上一拍已回 `away=true` 且 `idleAwayActive` 仍真时下一次点击才发新请求（每秒最多一次的自然频率）。`onIdleWake` 的 1s 节流保持不变。
6. **测试环境限制**：CDP/自动化点击不更新 Windows `LastInputInfo`，隔离引擎里 `idleSec` 不会因点击归零；验证「恢复」需真实移动鼠标或给 `/idle` 桩返回 `away=false`。这不影响修复的正确性（点击不再翻成用户暂停）。
7. **设置窗让路（`pauseOnSettings`）行为变化**：修复前在「设置窗口打开(壁纸让路)」状态下点播放按钮会把 `playing` 翻成 `false`（记成用户暂停，关窗后不恢复）；修复后点击是 no-op（不翻意图、不越过让路），关窗后自然恢复。这是有意修正，但属于可观察行为变化，需在 PR 描述写明；`pauseOnBattery` / `pauseOnBlur` / `pauseOnCovered` / 软渲染 同理（点击不再破坏意图）。
8. **回包前无任何 UI 反馈**：点击到回包（本机探针通常几十~几百 ms；探针超时 5s）期间面板保持「自动暂停（原因）」。若探针慢/挂起，用户可能觉得还是没反应——但不会再错误变成用户暂停；下一拍 15s 或鼠标移动会补上。若要更积极，可让点击时给按钮一个临时 disabled/「正在恢复…」态（不在最小 diff）。
9. **`pointerDownAutoPause` 的误吞**：仅 1.5s 窗口且要求 `selection.playing === true`；键盘点击无 pointerdown 不触发；风险是一次恢复后极短时间内用户真实想暂停会被吞一次（可接受，必要时把窗口缩到 1000ms 或改用 pointerup 清）。

## 7. 范围外但相关（供 lead 决策）

- 宿主 `lib/routes/idle.js` `parseVideoIdle` 的 AC=0 语义（issue #599 附带）：`if (ac === 0) return dc;` 在「AC=永不熄屏、DC=240s」的台式机上把人离开阈值误设为 240s。若修，需改 `refreshVideoIdle/currentOffSec` 的语义（AC=0 → offSec=0 或区分 AC/DC 供电状态），并更新 `test/verify-idle-route.mjs` 的判据；**与本次客户端修复独立**。
- 文案一致性（见风险 2）可作为后续小 PR。

## 8. 交付说明

- 本文件只写在 `fix-toggle-play-proposal.md`；未修改 `wallpaper-engine-fork` 工作树，未 checkout/commit，未向 GitHub 提交或评论。
- 行号基于 `origin/main` = `313f08f7`；diff 以函数名/上下文定位。
