# Veyra mods — feature catalog

**Upstream base (last packaged):** Veyra **2.2.2** → release `v2.2.2-mods.1` (content updated on `main`)  
**Local trees:** `Veyra-2.2.2-source/` · deploy `Veyra-2.2.2-New-NVIDIA-win64-portable/`  
**Prior gold (behavior reference):** `v2.2.0-mods.1` / `Veyra-2.2.0-source` on `JACKYLI6207/Veyra-NRVideo-mods`  
**Update this file** when a port adds/drops behavior.

---

## Smoke matrix (after any port)

| # | Check |
|---|--------|
| A | Dual same-model GPUs: list shows `一号` then `二号`; settings bind without dual-check glitch |
| B | Capture FPS custom (e.g. 48) applies on start (not stuck at 60) |
| C | Window capture + 跟隨: submit≈window content rate, not monitor Hz |
| D | Monitor capture + 跟隨: still follows display refresh |
| E | 分屏: slider 0–100% + 换边; drag divider still works |
| F | Title maximize: whole app+panels fill **work area**; F11 still picture-only |
| G | 分屏 + FG: enhanced side animates FG; original does **not** flash enhanced |
| H | 只看原画: FG pauses; leaving compare restores FG |
| I | 分屏: left/right FPS badges; still visible in picture fullscreen |
| J | 性能設定選具體顯卡 → 監控＋運算都綁該卡；「自动」才走最強卡；重開片源後生效 |
| K | 啟動無音樂（除非設置明確開啟 introMusic） |
| L | Pro 頁靜止時畫面高度不再抖（metersHeight 不回讀 implicitHeight） |
| M | 雙卡跨 GPU DXGI：顯示器在 A 卡、運算在 B 卡仍能開 DXGI（staging bridge） |
| N | 螢幕來源對話：運算 GPU + 輸出顯示器列；顯示器標「插在N号显卡」 |
| O | 切換擷取模式主螢幕不閃白窗；光流選 AMD（未編譯）不誤關補幀 |

---

## 1. Dual-GPU 一号 / 二号

**Intent:** Same-model cards get stable PCI-bus slot labels; smaller bus = upper slot = 一号, listed first.

| Role | Paths |
|------|--------|
| Enum/sort/label | `src/ui/bridge/GpuAdapterEnum.cpp`, `GpuAdapterEnum.h` |
| Settings bind | `src/ui/bridge/Preferences.cpp`, QML `SettingsPage.qml` / `VSelect.qml` |
| Capture GPU pick | `src/ui/bridge/Capture.cpp` |

**Anchors / keywords:** `slotLabel`, `busFromLocation`, `busFromRegistry`, `busNumber`, `一号`, `二号`, `slotIndex`

**Port notes:**
- Sort **ascending** by PCI bus (do not invert).
- Prefix display name: `一号 | …` / `二号 | …`.
- Keep stable adapter ids so preference checkboxes do not select both cards.
- Note: some machines report PNP bus = `-1`; labels may fall back — document if seen.

**Verify:** Two identical NVIDIA GPUs show ordered labels; toggling one does not check the other.

---

## 2. Custom capture FPS + commit-before-start

**Intent:** Numeric FPS cap 0–240 (0 = follow). Value must be written **before** capture starts.

| Role | Paths |
|------|--------|
| Prefs / bridge | `src/ui/bridge/Capture.cpp`, `QmlPlayerBridge_p.h` (`captureFps`) |
| Dialog | `qml/Veyra/ScreenSourceDialog.qml` |
| Settings UI | `qml/Veyra/SettingsPage.qml`, `NodePage.qml` (custom fps row) |

**Anchors / keywords:** `captureRequestedFps`, `setCaptureRequestedFps`, `fpsCustom`, commit-before-start / write prefs before `start`

**Port notes:**
- Dialog must flush custom FPS into bridge/prefs **before** open/start capture.
- Engine/`ScreenCaptureSource` must honor `options.fps` when > 0.

**Verify:** Set 48 → start capture → measured input ≈ 48 (not monitor 60/144).

---

## 3. Window follow = content FPS (not monitor)

**Intent:** Window + FPS=0 tracks **window content present rate** (drop WGC duplicates). Monitor + FPS=0 still follows display refresh.

| Role | Paths |
|------|--------|
| Core | `src/source/ScreenCaptureSource.cpp`, `include/veyra/source/ScreenCaptureSource.h` |

**Anchors / keywords:** `followWindow`, `followDisplay`, `updateRate`, `monitorRate`, `contentSamples`, center-patch duplicate drop, `screen-rate` log

**Port notes:**
- `followWindow()` ≈ `fps==0 && kind==Window`.
- Do **not** overwrite measured content rate with `monitorRate` while following a window.
- Warm-up: allow high cadence until enough content samples, then adapt interval.
- Drop frames whose center patch did not change (compositor duplicates).

**Verify:** Locked ~40 Hz window → follow ≈ 40, not 120/144. Monitor follow still ≈ refresh.

---

## 4. Split UI — slider + swap

**Intent:** Compare mode 2 gets 0–100% split + 原画/增强换边; picture drag remains.

| Role | Paths |
|------|--------|
| UI | `qml/Veyra/ProDisplayPanel.qml`, `ExportPage.qml` (labels) |
| Bridge | `src/ui/bridge/View.cpp`, `Playback.cpp`, `QmlPlayerBridge.h`, `QmlPlayerBridge_p.h` |
| Present | `VideoPresenter::present(..., comparisonSwap)`, `EngineController*` call sites |
| Image path | `src/engine/EngineControllerImage.cpp` (swap-aware split test) |

**Anchors / keywords:** `compareSwap`, `compareSplit`, `setCompareSplit`, `comparisonSwap`, `setCompareSplitAt`

**Semantics:**
- Default: left = original, right = enhanced.
- Swap on: left = enhanced, right = original.
- Slider: percent of original vs enhanced (hints in ProDisplayPanel).

**Verify:** Slider and 换边 move sides; drag on picture still updates split.

---

## 5. Work-area window maximize ≠ F11

**Intent:** Chrome min/max/close always available. Maximize = **entire app + panels** to monitor **work area**. Picture fullscreen (F11 / transport) stays separate.

| Role | Paths |
|------|--------|
| Window state | `qml/Veyra/Main.qml` (`windowMaximized`, `applyWindowMaximized`) |
| Chrome | `qml/Veyra/TopDock.qml`, `IconData.js`, `NodePage.qml` / `ProPage.qml` margins |

**Anchors / keywords:** `windowMaximized`, `applyWindowMaximized`, `screenAvailableAt`, work area, `windowChromeWidth`

**Port notes:**
- Do **not** use `Window.Maximized` if it collapses to FullScreen and hides panels (known Qt/frameless pitfall).
- Manual geometry: store restore rect; set x/y/w/h from available geometry.
- Picture fullscreen path (`toggleFullscreen` / `fullTarget`) must stay independent.

**Verify:** Maximize keeps Pro/Node side panels; F11 is picture-only.

---

## 6. Split FG on enhanced + no original flicker

**Intent:**
- Mode `1` (只看原画): FG paused.
- Mode `2` (分屏): application FG continues on **enhanced** half; original holds real source.
- Fix flicker: generated presents must still scissor-blit original reference.

| Role | Paths |
|------|--------|
| Present overlay | `src/engine/VideoPresenter.cpp` |
| FG leases | `src/pipeline/EnhanceGraph.cpp` (generated `FrameLease`) |
| Admit / present | `src/engine/EngineController.cpp` (`comparisonMode_==1` vs `!=1`, readiness/nextPts) |
| UI hints | `src/ui/bridge/View.cpp`, `Status.cpp`, `ProDisplayPanel.qml` |
| API | `VideoPresenter.h` (`comparisonSwap` arg if not upstream) |

**Anchors / keywords:**
- `(!generated||comparison==2)`
- `refSlot=generated?(1u-(slot&1u)):slot`
- `comparison!=1` **wrong for XeSS** — use `!comparison` so XeSS off in any compare
- Generated lease: `referencesValid=retainReferences`, refs from `1-parity`
- `previewFrameReadiness(..., comparisonMode_==1||...)`
- `comparisonMode_!=1` when advancing nextPts past generated

**Critical bug to avoid:** Presenting FG frames **without** original overlay → original half flashes enhanced at FG rate.

**Verify:** 分屏+FG smooth on enhanced; original stable; 只看原画 stops FG.

---

## 7. Split FPS badges

**Intent:** Left/right live FPS on picture; survive picture fullscreen.

| Role | Paths |
|------|--------|
| Metrics | `Playback.cpp` `processedFps` / `processedFpsKnown`; `QmlPlayerBridge.h` props |
| Overlay | **`qml/Veyra/Main.qml`** (not ProPage-only) |
| Export mirror | `qml/Veyra/ExportPage.qml` |

**Semantics:**
- 原画: `processedFps` (capture → prefer `captureFps`; else `snapshot.fps` / source completed)
- 增强: `submitFps` (includes FG / XeSS SDK submit when applicable)
- Respect `compareSwap` for which corner is which
- `videoCover: true` so native HWND cuts out labels

**Verify:** Badges in windowed 分屏 and after F11 picture fullscreen.

---

## 8. GPU select = compute pin（選什麼就是什麼）

**Intent:** In 性能設定, picking a concrete GPU pins **monitor + compute/enhance/FG/export** to that card. 「自动」 uses highest-performance adapter. No separate “運算跟隨監控” toggle.

| Role | Paths |
|------|--------|
| Bridge | `src/ui/QmlPlayerBridge_p.h` (`applyComputeGpu`) |
| Prefs | `src/ui/bridge/Preferences.cpp` (`monitorGpu` / `computeOnMonitorGpu` sync) |
| UI | `qml/Veyra/SettingsPage.qml` (single 运算/监控显卡 row) |

**Anchors / keywords:** `applyComputeGpu`, `computeOnMonitorGpu`, `setPreferredAdapterLuid`, `monitorGpu`, `follow = chosen != nullptr`

**Port notes:**
- `follow = (chosen != nullptr)` — selecting any listed GPU forces compute pin; auto clears pin.
- Keep syncing `computeOnMonitorGpu` into prefs when selection changes.
- User must **reopen source** after switching GPU for full effect.

**Verify:** Select 一号 → log `compute gpu follow=true` + enhance runs on that LUID; 自动 → follow=false.

---

## 9. Startup music off by default

**Intent:** Opening the EXE must not play startup music unless the user explicitly enables it.

| Role | Paths |
|------|--------|
| Play gate | `qml/Veyra/Main.qml` (`musicOn`: `introMusic === true`) |
| Settings | `qml/Veyra/SettingsPage.qml` (switch checked only when `=== true`) |
| Asset | portable `media/startup-music*.mp3` may be omitted |

**Anchors / keywords:** `introMusic`, `vyMusic`, `startup-music.mp3`

**Port notes:**
- Do **not** use `introMusic !== false` (that treats missing pref as on).
- Opt-in only: `introMusic === true`.

**Verify:** Fresh launch silent; enabling the settings switch restores music if the mp3 exists.

---

## 10. gpu-bind tools (optional)

| Role | Paths |
|------|--------|
| Sources | `tools/gpu-bind/VeyraGpuPicker.cs`, `VeyraGpuBind.cs` |
| Release helpers | `publish/release-assets/VeyraGpuPicker.exe`, `指定运算显卡.exe` |

**Intent:** Write portable prefs `monitorGpu` / `computeOnMonitorGpu`. Less critical after feature 8, still useful for scripting.

---

## 11. Pro meters height latch（畫面尺寸抖動）

**Intent:** On a static Pro page, picture / video HWND must not thrash (~14 DIP / ~31 px) from meters layout feedback.

| Role | Paths |
|------|--------|
| QML | `qml/Veyra/ProPage.qml` (`metersHeight` from stage row count only) |
| HWND safety | `apps/veyra-qml/main.cpp` (`syncVideoGeometry` sub-threshold ignore) |

**Anchors / keywords:** `metersHeight`, `meter3Content.implicitHeight` (must **not** feed height), `stageGrid.implicitHeight`, `sub-threshold`, `threshold`

**Port notes:**
- Never sample `Layout.fillHeight` / `anchors.fill` card `implicitHeight` back into `videoCardHeight`.
- Keep a ≥64 px / ~2.5% HWND move threshold so residual thrash cannot call `SetWindowPos`.

**Verify:** Open screen source on Pro; host height stays stable while idle.

---

## 12. Cross-GPU DXGI capture bridge

**Intent:** DXGI Desktop Duplication is same-adapter only. When the **display** GPU ≠ **processing** GPU, duplicate on the display adapter and CPU-bridge (staging Map → `UpdateSubresource`) into the processing device — do **not** force-pin process GPU to the display card (user rejected LS-unlike forced same-GPU).

| Role | Paths |
|------|--------|
| Capture | `src/source/ScreenCaptureSource.cpp` (`crossGpuDup`, `bridgeStaging`, display-adapter D3D11) |
| UI log | `src/ui/bridge/Capture.cpp` (`processLuid` / `displayLuid` / `crossGpu`) |

**Anchors / keywords:** `DuplicateOutput`, `crossGpu`, `bridgeStaging`, `displayAdapter`, `gpu path display adapter=`

**Port notes:**
- Open DXGI on **display** LUID; processing stays user-chosen compute GPU.
- Cross-GPU path costs CPU copy — custom FPS (e.g. 72) may not sustain under NR+bridge; prefs must keep requested FPS (do not silently rewrite to 60).
- Window capture remains WGC (no DXGI for HWND); only monitor/path DXGI uses the bridge.

**Verify:** Display on GPU1, compute on GPU2 → DXGI opens; log `crossGpu=true`. Same-GPU → `crossGpu=false`.

---

## 13. LS-style screen dialog — process GPU + output display labels

**Intent:** Screen source dialog exposes **运算显卡** (process GPU) and **输出显示器**, with each display labeled by which GPU it is plugged into (`插在N号显卡`).

| Role | Paths |
|------|--------|
| Dialog | `qml/Veyra/ScreenSourceDialog.qml` |
| Labels | `src/ui/bridge/Preferences.cpp` (`fullscreenDisplays`, slot / `插在`) |
| Prefs | `fullscreenDisplay`, existing `monitorGpu` / compute pin (feature 8) |

**Anchors / keywords:** `fullscreenDisplays`, `fullscreenDisplay`, `插在`, `processGpu`, `placeFullscreenWindow`

**Port notes:**
- Output display preference is for **picture fullscreen** placement only.
- **Do not** call `placeFullscreenWindow` from `onStartScreen` — `setScreen` recreates the top-level HWND and flashes a **white window on the primary** monitor when switching capture mode.

**Verify:** Dialog lists displays with GPU tags; starting capture does not flash white on primary; F11 still parks on chosen output.

---

## 14. AMD OF missing → keep FG (NVIDIA portable)

**Intent:** NVIDIA portable builds often omit `VEYRA_HAS_AMD_OF`. Selecting AMD FidelityFX OF must not tear down VFG (`multiplier=1`).

| Role | Paths |
|------|--------|
| Stub / probe | `src/guidance/AmdOpticalFlow.cpp`, `include/veyra/guidance/AmdOpticalFlow.h` (`amdOpticalFlowCompiledIntoBuild`) |
| Caps | `src/ui/bridge/Hardware.cpp` (`flow1` available only if compiled) |
| Recovery | `include/veyra/engine/BackendRecovery.h` (AmdFidelityFx → Nvidia before killing FG) |
| Warn text | `src/engine/EngineController.cpp` |
| No white flash | `qml/Veyra/Main.qml` (`onStartScreen` must not `placeFullscreenWindow`) |

**Anchors / keywords:** `FidelityFX SDK not compiled`, `amdOpticalFlowCompiledIntoBuild`, `FailedBackend::OpticalFlow`, `ui-fg-rollback`, `flow1`

**Port notes:**
- Mark `flow1` unavailable when OF SDK not compiled; sanitize prefs Amd→NVOF.
- Recovery: one-way fallback Amd→Nvidia (never Nvidia→Amd loop).
- Deploy: copy `veyra_qml_ui.exe` only into `versions/<ver>/` — **never** overwrite root `Veyra.exe` (portable launcher); that causes “no Qt platform plugin”.

**Verify:** Select AMD OF on NVIDIA build → falls back to NVOF, FG stays on; root `Veyra.exe` still launches.

---

## File touch list (2.2.2-mods)

Use as a search checklist on new trees (paths may move):

```
apps/veyra-qml/main.cpp
include/veyra/engine/BackendRecovery.h
include/veyra/engine/EngineController.h
include/veyra/engine/VideoPresenter.h
include/veyra/guidance/AmdOpticalFlow.h
include/veyra/source/ScreenCaptureSource.h
include/veyra/ui/QmlPlayerBridge.h
qml/Veyra/ExportPage.qml
qml/Veyra/IconData.js
qml/Veyra/Main.qml
qml/Veyra/NodePage.qml
qml/Veyra/ProDisplayPanel.qml
qml/Veyra/ProPage.qml
qml/Veyra/ScreenSourceDialog.qml
qml/Veyra/SettingsPage.qml
qml/Veyra/TopDock.qml
qml/Veyra/VSelect.qml
src/engine/EngineController.cpp
src/engine/EngineControllerImage.cpp
src/engine/VideoPresenter.cpp
src/guidance/AmdOpticalFlow.cpp
src/pipeline/EnhanceGraph.cpp
src/source/ScreenCaptureSource.cpp
src/ui/QmlPlayerBridge_p.h
src/ui/bridge/Capture.cpp
src/ui/bridge/GpuAdapterEnum.cpp
src/ui/bridge/GpuAdapterEnum.h
src/ui/bridge/Hardware.cpp
src/ui/bridge/Playback.cpp
src/ui/bridge/Preferences.cpp
src/ui/bridge/Status.cpp
src/ui/bridge/View.cpp
tools/gpu-bind/*
NOTICE.md / README_FORK.zh-TW.md
```

Gold copies also live under `publish/release-assets/patch-files/` for the same relative paths.
