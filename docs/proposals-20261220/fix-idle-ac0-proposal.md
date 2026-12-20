# #599 修复方案：交流电「关闭显示器=永不」被误判成直流 240s（`/idle` → offSec=240）

- 核实基线：`origin/main` = **313f08f7**（含 PR #597）。issue #599: <https://github.com/elysia395/dsh-wallpaper-engine/issues/599>（OPEN，无评论）。
- 结论：**#599 成立**，属宿主 `lib/routes/idle.js` 的解析缺陷；推荐 **方案 B（两档分开 + 宿主按当前供电档选 `offSec`）**，**不需要改客户端**，**不改变 `/idle` 回包形状**。
- 改动面：仅 `lib/routes/idle.js` + `test/verify-idle-route.mjs`（+ 可选 CHANGELOG）。不改仓库工作树（所有实验在 `.dsh-tmp/we-main-verify/` 隔离副本完成）。

---

## 1. 根因核实（main 代码 + 实测）

### 1.1 契约

`powercfg /q SCHEME_CURRENT SUB_VIDEO VIDEOIDLE` 输出中 `0x…` 的出现顺序（本机实测，Windows 中文系统）：

```
最小: 0x00000000 / 最大: 0xffffffff / 增量: 0x00000001 / 当前交流: 0x00000000 / 当前直流: 0x000000f0
```

`idle.js` 的 `parseVideoIdle`（main 94–105 行）取**最后两个** `0x…` 作为 `[ac, dc]`——顺序判断是对的。错在**合并逻辑**：

```js
// origin/main:lib/routes/idle.js:94-105
function parseVideoIdle(stdout) {
  ...
  const ac = all[all.length - 2];
  const dc = all[all.length - 1];
  if (ac === 0) return dc;   // ← 交流「永不熄屏」被替换成直流 240
  if (dc === 0) return ac;
  return Math.min(ac, dc);
}
```

`0` 在 powercfg 里的语义是「**该供电档**永不熄屏」，不是「没有值」。`if (ac === 0) return dc;` 把 AC 档的「永不」当成「AC 没给，用 DC 吧」，于是 `/idle` 恒报 `offSec: 240`。

实测矩阵（`matrix-test.mjs` 跑 main 原函数；`we-main-verify` 修复版用 vm 提取后同样跑过）：

| 输入 | main `parseVideoIdle` | 影响 |
|---|---|---|
| **AC=0(永不), DC=240**（#599 现场） | **返回 240** | 交流下无输入 240s 即判离开 ❌ |
| AC=240, DC=0(永不) | 返回 240 | 电池下也用 AC 的 240（原注释有意为之，属取舍） |
| AC=600, DC=300 | 返回 300 | 取 min，交流下 300s 就暂停（早于实际 600s） |
| AC=0, DC=0 | 返回 0 | 正确 |
| 输出不足两个 `0x` | 返回 -1 | 正确 |

### 1.2 客户端语义（`src/client/plugin-apply.js:196-244`，main）

- 15s 一拍 `pollIdle()`（`IDLE_POLL_MS = 15000`），页面隐藏不拍；`idleSupported === false` 一次即停。
- 判定（210–214 行）：
  ```js
  const offSec = Number(r.data.offSec);
  const idleSec = Number(r.data.idleSec);
  // offSec 0 = 永不熄屏 ⇒ 这条阈值不成立；锁屏则与阈值无关，立刻算「人离开」。
  const away = r.data.locked === true
    || (Number.isFinite(offSec) && offSec > 0 && Number.isFinite(idleSec) && idleSec >= offSec);
  ```
  → **`offSec = 0` 时阈值判据天然不成立**（`offSec > 0` 为假），只保留 `locked` 一条路；不需要改客户端。
- 判据进入 `src/client.js:1286` 的 `occlusionReason()`：`if (selection.pauseOnIdle !== false && idleAwayActive) return weT("人离开(空闲)");` —— 与 #525 一致，复用既有暂停链。
- 供电状态客户端也能拿到（`navigator.getBattery()` → `weBattery.charging`，plugin-apply.js:311-320），但 `pollIdle()` 并不需要它（见方案 B）。

### 1.3 复现链（与 issue 一致）

AC=0、DC=240 → `/idle` 回 `offSec:240` → 无输入 240s 后 `idleSec >= offSec` → `idleAwayActive = true` → diag `play-state … hold=人离开(空闲)` → 视频 `pause()`。用户点播放时 `onTogglePlay()` 只是 `setTransient("playing", true)`，`occlusionReason()` 仍为真，媒体被立刻再停 → 看起来「点了没反应」，15s 后才随 `idleSec` 回落恢复。**这是 issue 附带的次生现象，不是独立 bug**（根因修掉即消失；`onTogglePlay` 可另议，见 §6）。

---

## 2. 选项评估

| 方案 | 做法 | 评估 |
|---|---|---|
| **A** | `parseVideoIdle` 里 `if (ac === 0) return 0;`（AC=0 就报 0） | 改一行。但**只在交流下正确**：若 `AC=240, DC=0`，`dc===0` 分支仍返回 240；若 `AC=0, DC=240` 且**实际在电池供电**，也会报 0 → 电池下永远不自动暂停（丢掉 #525 的省电判据，电池档永不熄屏是用户设置、但也可能是用户没意识到的退化）。且无法区分「AC 永不、DC 240」在两种供电下的正确值。**不推荐单用**。 |
| **B（推荐）** | `parseVideoIdle` 返回 `{ ac, dc }`；宿主按**当前供电档**挑 → `offSec = acLine===1 ? ac : acLine===0 ? dc : 保守回落`；0 原样保留 | 语义正确：每档取自己的值。不改客户端（`offSec>0` 语义天然成立）。不改回包形状（`offSec` 仍是 number）。供电档可以从**已有的长驻探针**顺带取（`GetSystemPowerStatus` 的 `ACLineStatus`），**不新起进程、不新加 HTTP 字段**；electron 宿主回落 `powerMonitor.isOnBatteryPower()`。**推荐**。 |
| **C** | 回包加 `offSecAc` / `offSecDc`（+ `acLine`），客户端按 `weBattery.charging` 选 | 可做但更重：要改客户端、`lib/client.js` 产物需 `npm run build`、`verify-logging` R8 / `verify-auto-pause-policy` 等静态判据都要跟着改；且 `navigator.getBattery()` 在部分 WebView 不可用（Chrome 是好的，但无谓多一条数据面）。若坚持「客户端知道两档」可作为将来扩展，本 issue 不需要。**不推荐**。 |

补充：C 的可选变体「宿主回 `offSecAc/offSecDc` + 客户端按批」在本仓库代价是 build + 多守卫；而宿主侧供电探测已有现成落点（`createWindowsIdleProbe` 的 C# 外壳本来就在 `Add-Type`，加一个 `GetSystemPowerStatus` 只多 8 行 C#）。

### 边界问题（题目点名要检查的）

- **DC>0、AC=0**（#599 现场）：**交流供电**下必须回 `0`（不判 away，只留 locked）；**电池供电**下回 `dc`（240，电池下 4 分钟暂停符合电源计划）。方案 B 两者都对。
- **AC>0、DC=0**：原 `if (dc === 0) return ac;` 在**交流供电**下回 ac 是对的；在**电池供电**下回 ac（240）意味着**电池下永远按交流阈值自动暂停**（即电池「永不熄屏」被无视，#525 的「人离开」在电池下变成「按交流熄屏阈值」的激进判据——会提前停，不算严重，但不是用户电源计划的真实含义）。方案 B 下电池回 `0`，**电池下不自动暂停**（只保留 `locked` + 既有 `pauseOnBattery` 开关）。这是一条**有意为之的行为变化**：判据跟随电源计划，不再「借用」另一档。
- **两者都 0**：回 `0`（`locked` 仍可判离开）。正确。
- **供电未知**（ACLineStatus=255 / 探针未起 / powerMonitor 无）：若两支都 `>0` → `min`（沿用 #525 旧的自保逻辑）；若**任一为 0** → `0`（不猜档，宁可这一拍不启用阈值，也不重演 #599）。都取不到 → `-1`。

---

## 3. 推荐方案实现要点

1. `parseVideoIdle(stdout)` → 返回 `{ ac, dc }`（`all.length < 2` → `{ac:-1,dc:-1}`）；**不**再 `if (ac===0) return dc`、不再 `Math.min` 合并。
2. `video` 缓存改成 `{ ac: -1, dc: -1, at: 0, busy: false, acLine: -1 }`；`refreshVideoIdle` 写入两档。
3. 供电档：`createWindowsIdleProbe` 的 C# 外壳加 `GetSystemPowerStatus`（`ACLineStatus`: 0=电池 1=交流 255=未知），探针每行输出从 `idle` 改成 `idle|acline`（解析正则 `^(\d+)(?:\|(\d+))?$`，兼容旧格式）；回调 `setPowerCallback` 写 `video.acLine`。无 powerMonitor 时 `isOnBatteryPower()` 兜底。**每拍 `/idle` 都会刷新 acLine**（因为 stdout 解析在 settle 之前调用 onPower），即供电变化最多滞后一次 15s 轮询，够用。
4. `currentOffSec()` 按 `currentAcLine()` 选档；未知时按上面的保守回落。
5. 不改回包字段（仍 `{ supported, platform, idleSec, offSec, locked, ts }`）；不改 `DEPS`（仍 `['disposers','base']`）；不新增 `disposers` 句柄（探针仍是 1 个 + 路由 1 个 = 2）。
6. `test/verify-idle-route.mjs`：把第 50–51 行那条「源码判据」从「同时看交流与直流 + Math.min」改成新契约的判据；并新增行为断言（见 §5）。可导出 `parseVideoIdle` 供直接 import 测试（该文件只导出 `registerIdleRoutes` / `DEPS`，新增一个纯函数导出不影响任何现有守卫；如不想扩导出面，测试用 `vm` 提取函数体亦可）。

> 实测证据（本机）：改后的长驻探针（C# 加了 `GetSystemPowerStatus`）输出 `0|1`（ACLineStatus=1 交流在线、BatteryFlag=128 无电池）；`powercfg` 实测 AC=0x0、DC=0xf0；`node --check`、`node test/verify-idle-route.mjs`、`eslint lib/routes/idle.js` 均通过；`tsc --noEmit` 对 `lib/routes/idle.js` 零报错（隔离副本缺子包依赖导致的 3 条 TS2307 与本改动无关）。

---

## 4. diff 草稿（函数级，可直接贴 PR）

工作文件：`we-main-verify\lib\routes\idle.js`（相对 `origin/main`：`67 insertions, 19 deletions`）。完整逐行 diff 在 `idle-diff.txt`；下面给同一内容的精简版（路径以仓库为准）：

```diff
--- a/lib/routes/idle.js
+++ b/lib/routes/idle.js
@@ -5,7 +5,7 @@
- *   · offSec     number   电源计划「关闭显示器」秒数；0 = 永不熄屏；-1 = 取不到
+ *   · offSec     number   当前供电档下电源计划「关闭显示器」秒数；0 = 永不熄屏；-1 = 取不到
@@ -23,8 +23,12 @@
- *     最后两个（交流 / 直流），两支都会熄屏时取更早的那支（笔记本电池常比交流短）。
- *     0 = 永不熄屏，只取另一支；
+ *     最后两个（交流 / 直流）；**不合并**成"更早的那支"：每个供电档的 0 都是**该档永不熄屏**，
+ *     合并会把交流「永不」误判成直流的时长（#599）。`parseVideoIdle` 返回 `{ ac, dc }`，宿主再按
+ *     当前供电档（交流 / 电池）选对应值：该档为 0 ⇒ offSec = 0（客户端 offSec > 0 判据不成立），
+ *     该档取不到 ⇒ offSec = -1。offSec 是**按当前供电档**选出来的那一支，不是两档的最小值；
+ *     供电**未知**时：两档都 >0 取更早的，任一档为 0 ⇒ 0（不猜档，宁可这一拍不启用阈值也不
+ *     把「永不熄屏」误判成时长）——#599 的 AC=0 不会污染电池档。
@@ -62,21 +66,30 @@ const IDLE_SERVER_PS = [
   '  [StructLayout(LayoutKind.Sequential)]',
   '  public struct LII { public uint cbSize; public uint dwTime; }',
+  '  [StructLayout(LayoutKind.Sequential)]',
+  '  public struct SPS { public byte ACLineStatus; public byte BatteryFlag; public byte BatteryLifePercent; public byte SystemStatusFlag; public uint BatteryLifeTime; public uint BatteryFullLifeTime; }',
   '  [DllImport("user32.dll")]',
   '  public static extern bool GetLastInputInfo(ref LII p);',
+  '  [DllImport("kernel32.dll")]',
+  '  public static extern bool GetSystemPowerStatus(ref SPS p);',
   '  public static uint Get() {',
   ...
   '  }',
+  '  public static uint AcLine() {',
+  '    SPS s = new SPS();',
+  '    if (!GetSystemPowerStatus(ref s)) return 255;',
+  '    return s.ACLineStatus;',
+  '  }',
   '}',
   "'@",
   'Add-Type -TypeDefinition $src',
   'while ($true) {',
   ...
-  '  [Console]::Out.WriteLine([IdleTime]::Get())',
+  '  [Console]::Out.WriteLine([IdleTime]::Get().ToString() + "|" + [IdleTime]::AcLine().ToString())',
   '  [Console]::Out.Flush()',
   '}',
@@ -86,22 +99,23 @@ const IDLE_SERVER_ENCODED = ...
 /**
  * 解析 `powercfg /q … VIDEOIDLE` 的输出：所有 `0x…` 的最后两个 = 当前交流 / 直流电源设置（秒）。
  *
- * 0 = 「永不熄屏」：那一支不参与取值；两支都会熄时取**更早**的那支 —— 笔记本电池（直流）
- * 常比交流短，只看交流会在拔电后错过真正的熄屏点。
+ * **不合并**两档：交流 0 = 交流下永不熄屏，电池 0 = 电池下永不熄屏（#599：合并会把交流的
+ * 「永不」当成直流时长，导致交流供电无输入 4 分钟就自动暂停视频壁纸）。每一档原样带回，
+ * 由宿主按**当前供电档**选值；0 就是 0（客户端 offSec > 0 判据不成立），-1 = 解析不出来。
  * @param {string} stdout
- * @returns {number}
+ * @returns {{ ac: number, dc: number }}
  */
 function parseVideoIdle(stdout) {
   const all = [];
   const re = /0x([0-9a-fA-F]{1,8})/g;
   let m;
   while ((m = re.exec(stdout)) !== null) all.push(parseInt(m[1], 16));
-  if (all.length < 2) return -1;
+  if (all.length < 2) return { ac: -1, dc: -1 };
   const ac = all[all.length - 2];
   const dc = all[all.length - 1];
-  if (ac === 0) return dc;
-  if (dc === 0) return ac;
-  return Math.min(ac, dc);
+  // 0 = 「该档永不熄屏」，是**每一档各自**的事实（#599）：不能把交流的 0 退化成直流的时长，
+  // 也不能把直流的 0 退化成交流的时长。两档原样带回，由宿主按当前供电档挑（currentOffSec）。
+  return { ac, dc };
 }
@@ -115,6 +129,8 @@ function createWindowsIdleProbe(disposers) {
   let failStreak = 0;
+  /** 供电档回调：探针每行输出来 `idle|acline` 时先喂它（0=电池 1=交流 255=未知）。 */
+  let onPower = null;
@@ -186,12 +202,15 @@
-          // Add-Type / PowerShell 的杂项输出（警告、版本横幅）可能混进 stdout：只认纯数字行，
+          // 探针一行回 `idle|acline`（acline: 0=电池 1=交流 255=未知）；也兼容纯 idle 秒数行。
+          // Add-Type / PowerShell 的杂项输出（警告、版本横幅）可能混进 stdout：只认这两种行，
           // 否则第一条非数字会把排队中的请求提前判成 -1。
-          if (!/^\d+$/.test(line)) continue;
+          const pm = /^(\d+)(?:\|(\d+))?$/.exec(line);
+          if (!pm) continue;
           failStreak = 0;
           retryAt = 0;
-          settle(parseInt(line, 10));
+          if (pm[2] !== undefined && onPower) { try { onPower(parseInt(pm[2], 10)); } catch { /* ignore */ } }
+          settle(parseInt(pm[1], 10));
@@ -213,11 +232,14 @@
+  /** 由 `registerIdleRoutes` 注入：探针随行带回供电档（0=电池 1=交流 255=未知）。 */
+  function setPowerCallback(cb) { onPower = cb; }
+
   disposers.push(() => {
     retryAt = Number.POSITIVE_INFINITY;
     stopChild();
   });
-  return { request };
+  return { request, setPowerCallback };
 }
@@ -246,7 +268,8 @@ export function registerIdleRoutes(webServer, c) {
-  const video = { offSec: -1, at: 0, busy: false };
+  // 两档分开缓存：{ ac, dc } 各一支（-1 = 取不到；0 = 该档永不熄屏）。
+  const video = { ac: -1, dc: -1, at: 0, busy: false, acLine: -1 };
@@ -258,8 +281,12 @@
-          const offSec = parseVideoIdle(text);
-          if (offSec >= 0) { video.offSec = offSec; video.at = Date.now(); }
+          const parsed = parseVideoIdle(text);
+          if (parsed && (parsed.ac >= 0 || parsed.dc >= 0)) {
+            video.ac = parsed.ac >= 0 ? parsed.ac : -1;
+            video.dc = parsed.dc >= 0 ? parsed.dc : -1;
+            video.at = Date.now();
+          }
@@ -267,15 +294,36 @@
+  /** 当前供电档：0 = 电池，1 = 交流，-1 = 未知（探针没给出、powerMonitor 也没给）。 */
+  function currentAcLine() {
+    if (video.acLine === 0 || video.acLine === 1) return video.acLine;
+    const mon = getPowerMonitor();
+    if (mon && typeof mon.isOnBatteryPower === 'function') {
+      try { return mon.isOnBatteryPower() ? 0 : 1; } catch { /* ignore */ }
+    }
+    return -1;
+  }
+
+  /** 按当前供电档返回该档的熄屏阈值；供电未知时：两支都 >0 取更早的，任一为 0 ⇒ 0，都取不到 ⇒ -1。 */
   function currentOffSec() {
     if (!IS_WIN) return -1;
     if (Date.now() - video.at > VIDEOIDLE_REFRESH_MS) refreshVideoIdle();
-    return typeof video.offSec === 'number' ? video.offSec : -1;
+    const { ac, dc } = video;
+    const acLine = currentAcLine();
+    if (acLine === 1) return ac;
+    if (acLine === 0) return dc;
+    if (ac < 0 && dc < 0) return -1;
+    if (ac < 0) return dc;
+    if (dc < 0) return ac;
+    if (ac === 0 || dc === 0) return 0;
+    return Math.min(ac, dc);
   }
@@ -278 +326,2 @@
   const idleProbe = createWindowsIdleProbe(disposers);
+  idleProbe.setPowerCallback((acLine) => { video.acLine = acLine; });
```

配套 `test/verify-idle-route.mjs`（把旧「Math.min + 0 不参与」判据换成新契约，并直接测 `parseVideoIdle`）：

```diff
@@ -44,8 +44,12 @@
-// 源码判据（审计意见 #535）：探针必须是**长驻** powershell（Add-Type 只编一次），
-// 不能每拍现编 C# —— 那会跟 #532 的降 CPU 尖峰直接打架；阈值要同时看交流 / 直流。
+// 源码判据（审计意见 #535）：探针必须是**长驻** powershell（Add-Type 只编一次），
+// 不能每拍现编 C# —— 那会跟 #532 的降 CPU 尖峰直接打架；阈值必须**分档保留**，
+// 不能把一档的「永不熄屏(0)」合并成另一档的时长（#599）。
 ...
-check('熄屏阈值同时看交流与直流（0 = 永不熄屏的那支不参与）',
-  /const dc = all\[all\.length - 1\]/.test(idleSrc) && /Math\.min\(ac, dc\)/.test(idleSrc));
+check('熄屏阈值按交流/直流分档返回（0 = 该档永不熄屏，原样保留）',
+  /return \{ ac, dc \};/.test(idleSrc) && !/if \(ac === 0\) return dc/.test(idleSrc)
+  && !/if \(dc === 0\) return ac/.test(idleSrc));
+check('熄屏阈值按当前供电档挑（当前供电档由探针 ACLineStatus 提供）',
+  /const acLine = currentAcLine\(\)/.test(idleSrc) && /GetSystemPowerStatus/.test(idleSrc));
```

（若导出 `parseVideoIdle`，再补 `import { parseVideoIdle }` 与下表行为断言；不导出则用 `vm` 提取函数体。）

### CHANGELOG 片段（可选，`docs/CHANGELOG.md` 未发布段；英文镜像 `docs/en/CHANGELOG.md` 同步）

```md
#### 修复：「关闭显示器=永不」被误判成另一供电档的时长，交流电下视频壁纸 4 分钟自动暂停（#599）

- **问题**：`parseVideoIdle` 把 `powercfg` 的交流 0（永不熄屏）替换成直流的 240 秒，`/idle` 回 `offSec:240`，
  交流供电下无输入 4 分钟即 `idleAwayActive` → 「人离开(空闲)」暂停视频壁纸。
- **修复**：两档分开返回，宿主按当前供电档（`GetSystemPowerStatus` 的 ACLineStatus / electron `isOnBatteryPower`）
  取该档值；供电未知时两档都 >0 取更早的，任一为 0 则回 0（不猜档）。客户端不变（`offSec > 0` 判据天然成立）。
- **判据**：`verify-idle-route` 的分档解析断言 + 供电档断言；新增行为矩阵用例。
```

---

## 5. 验证命令与新增测试清单

### 5.1 本地验证（隔离副本 `.dsh-tmp/we-main-verify`，不碰仓库工作树）

```powershell
node --check lib/routes/idle.js
node test/verify-idle-route.mjs          # 已过（隔离副本需 node_modules junction，eslint/tsc 才有）
node test/verify-auto-pause-policy.mjs   # #525 策略守卫，不应受影响
node test/verify-logging.mjs             # R8 六条（/idle 轮询 + 清理），不应受影响
node test/verify-layer-ownership.mjs     # idleWatch mock，不应受影响
npm run lint -- lib/routes/idle.js        # 实测 eslint 零输出（通过）
npm run typecheck                         # 实测 lib/routes/idle.js 零报错
node test/run-guards.mjs verify           # 或 npm run verify
npm run verify:all                        # 含 build（本方案不改客户端源码 → lib/client.js 不重建）
node test/tools/host-route-index.mjs --write   # 只有 handler/注释行号变化时才需要；重算后 verify-route-index 再跑
node test/tools/guard-targets.mjs --write      # 若新增/改名守卫才需要
```

> `eslint/tsc` 需 `node_modules`：隔离副本里用 junction 指向 `wallpaper-engine-fork\node_modules` 即可（不改仓库）。`tsc --noEmit` 的 3 条 `TS2307` 是隔离副本缺子包依赖，与 `idle.js` 无关。

### 5.2 建议新增的测试用例（写进 `test/verify-idle-route.mjs` 或新 `test/verify-idle-parse.mjs`）

1. `parseVideoIdle` 输出不足两个 `0x` → `{ac:-1, dc:-1}`。
2. **#599 回归**：`AC=0, DC=240` → `{ac:0, dc:240}`；`currentOffSec` 在 `acLine=1` 时回 `0`（不是 240）。
3. `AC=240, DC=0`：`acLine=1` → `240`；`acLine=0` → `0`（电池下不拿交流值当阈值）。
4. `AC=600, DC=300`：`acLine=1` → `600`；`acLine=0` → `300`；`acLine` 未知 → `300`（两支都 >0 取更早）。
5. `AC=0, DC=0`：任意供电档 → `0`。
6. 供电未知（acLine=-1/255）+ `AC=0, DC=240` → `0`（不猜档、不重演 #599）；供电未知 + 两支都取不到 → `-1`。
7. 回包形状不变：`supported/platform/idleSec/offSec/locked/ts`，`offSec` 永远是 number；`offSec===0` 当且仅当当前档永不熄屏。
8. 探针输出解析：`"0|1"`、`"12|0"`、`"7"`（旧纯数字兼容）、`"0|255"`、杂项行（忽略）——验证 `onPower` 在 `settle` 之前被调用（用假 stdout 回调）。
9. 注册期零 spawn / `disposers.length === 2` / `DEPS === ['disposers','base']` 保持不变（现有断言覆盖）。
10. 负对照：把 `parseVideoIdle` 改回 `if (ac === 0) return dc;` ⇒ 第 2 条判红（防回归）。

---

## 6. 风险与边界

- **不改客户端**：#599 的「点播放没反应」次生现象会随根因消失（`idleAwayActive` 不再在交流下误置真）；若仍想在用户在离开态主动点播放时立即清 `idleAwayActive`，可另开 issue（`onTogglePlay` 只在「意图播放但元素没播」时重试，不立即重查 `/idle`，且 `onIdleWake` 只对 key/pointer 事件提前一拍；`playback-handlers.js:26`）。
- **行为变化（有意）**：`AC>0, DC=0` 时电池供电下不再用 AC 值当阈值（旧代码 `return ac`）。电池下还有 `pauseOnBattery` 独立开关，不会使 #525 的省电能力整体失效；仅在用户把电池档设成「永不熄屏」时不再自动暂停——这是电源计划的本意（该档无熄屏点）。
- **#525 原意**：仍为「人离开但窗口还在前台」提供判据；锁屏（`locked`）与阈值无关，独立生效；非 Windows 仍 `supported:false`；取不到仍 `-1`，绝不 500。
- **探针协议变化**：stdout 行从纯数字改为 `idle|acline`，解析正则兼容旧纯数字行（混合版本部署时新宿主 + 旧探针（理论上同包）都能读）。`verify-idle-route.mjs` 的旧源码判据（50–51 行）**必须同步改**，否则语义漂移但不会红（因为它只匹配文本）；新判据要覆盖「不把 0 合并」的负对照。
- **供电档刷新时机**：靠 `/idle` 每拍探针输出（15s 节流），或 `powerMonitor.isOnBatteryPower()` 同步读；极端时滞 ≤ 一轮。若探针未启动（如只用了 electron 宿主），回落 `isOnBatteryPower()`。没有新增 spawn / 没有新增路由 / 没有新增回包字段。
- **生成物**：仅当 `handler` 行号变化时 `docs/ROUTE-INDEX.md` 需 `node test/tools/host-route-index.mjs --write`（当前 `| 4 | /idle | lib/routes/idle.js:319 |` → 改后行号约 343）；`docs/GUARD-MAP.md` 若未改守卫名/不改模块集合则无需重算（改了 `verify-idle-route` 的判据文本不影响生成物，只有模块/守卫名变化才需 `guard-targets --write`）。**不要手改**。
- **发布纪律**：本次只给方案与草稿，**未**改仓库、**未**提交 GitHub/评论。

---

## 7. 复现 / 证据文件（全在 ``）

| 文件 | 用途 |
|---|---|
| `fix-idle-ac0-proposal.md` | 本方案 |
| `idle-diff.txt` | 修复版 `lib/routes/idle.js` 相对 `origin/main` 的完整 diff（67+/19-） |
| `origin-idle.js` | `git show origin/main:lib/routes/idle.js` 导出的基线 |
| `matrix-test.mjs` | 跑 main `parseVideoIdle` 的输入矩阵（证实 #599） |
| `we-main-verify/` | `origin/main` 隔离副本（含修复版 idle.js + 跑过的 verify）；其 `node_modules` 是指向仓库 `node_modules` 的 junction |
| `probe-test.mjs` | 实测改后的长驻探针输出 `0|1`（ACLineStatus=1） |

**未执行**：未 checkout、未 commit、未改 `wallpaper-engine-fork` 工作树（工作树仍在 `feat/503-wallpaper-subtabs`），未向 GitHub 提交/评论。
