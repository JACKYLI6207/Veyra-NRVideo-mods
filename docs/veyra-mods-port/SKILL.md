---
name: veyra-mods-port
description: >-
  Ports JACKYLI6207 Veyra-NRVideo-mods (dual-GPU labels, custom capture FPS,
  window-follow rate, split compare UI/FG/FPS badges, work-area maximize,
  GPU select=compute pin, startup music off-by-default, gpu-bind tools,
  Pro meters latch, cross-GPU DXGI bridge, LS-style process GPU + output
  display labels, AMD-OF→NVOF keep-FG, no onStartScreen placeFullscreen)
  onto a newer upstream Veyra/Likely7 release. Use when upstream Veyra has a
  new version, the user asks to 移植/port/rebase mods, or mentions
  Veyra-NRVideo-mods / mods.N / 本叉改動.
---

# Veyra mods port (upstream → fork)

Port the unofficial JACKYLI6207 mods onto a newer [Likely7/Veyra-NRVideo](https://github.com/Likely7/Veyra-NRVideo) tree without losing intent.

## Canonical references

| Item | Location |
|------|----------|
| Gold fork | `https://github.com/JACKYLI6207/Veyra-NRVideo-mods` (`main` / latest `v*-mods.*`) |
| Local working tree | `Veyra-2.2.2-source/` (or the new upstream unpack) |
| Patch file set | `publish/release-assets/patch-files/` |
| Portable deploy | `Veyra-2.2.2-New-NVIDIA-win64-portable/` |
| Feature catalog | [features.md](features.md) |

Base this port on **behavior in features.md**, not blind file overwrite. Upstream renames and refactors are expected.

## When to use

- User: 上游新版 / 移植改動 / port mods / rebase onto 2.x+
- New upstream zip/source dropped beside or into this project
- Releasing a new `v*-mods.N` after a successful port

## Port workflow

Copy and track:

```
Port progress:
- [ ] 0. Inventory new upstream + old gold mods
- [ ] 1. Dual-GPU 一号/二号
- [ ] 2. Custom capture FPS + commit-before-start
- [ ] 3. Window follow = content FPS (not monitor)
- [ ] 4. Split UI (slider + swap)
- [ ] 5. Work-area window maximize (≠ F11)
- [ ] 6. Split FG on enhanced + no original flicker
- [ ] 7. Split FPS badges (incl. picture fullscreen)
- [ ] 8. GPU select = compute pin (選什麼就是什麼)
- [ ] 9. Startup music off by default
- [ ] 10. gpu-bind tools (optional)
- [ ] 11. Pro metersHeight latch + HWND sub-threshold (no size jitter)
- [ ] 12. Cross-GPU DXGI staging bridge (no forced same-GPU pin)
- [ ] 13. Screen dialog: process GPU + output display「插在N号」
- [ ] 14. No onStartScreen placeFullscreen; AMD OF→NVOF keep FG
- [ ] 15. Docs NOTICE / README_FORK / release
- [ ] 16. Build, deploy portable, smoke-test
```

### 0. Inventory

1. Unpack/checkout **new upstream** source.
2. Diff against gold fork tag (or `publish/release-assets/patch-files/`).
3. For each feature in [features.md](features.md), locate the **new** equivalent symbols (search keywords in that file).
4. Prefer surgical edits over copying whole upstream-divergent files.

### 1–10. Apply features

Apply in order (later features depend on compare/FG plumbing). For each feature:

1. Read its section in [features.md](features.md).
2. Search new tree for the listed **anchors / keywords**.
3. Re-implement intent; keep upstream style.
4. Mark checklist item done only after the **Verify** bullets pass (or are blocked and noted).

### 15. Docs + release hygiene

Update fork docs to match what actually landed:

- `NOTICE.md` — English change list
- `README_FORK.zh-TW.md` — Chinese summary
- Root `README.md` fork blurb (if present)
- Prefer **updating** the existing release/`main` content when the user says 只更新不新建; only bump `v{upstream}-mods.{N}` when they ask for a new tag

Keep GPL attribution; do not vendor NVIDIA SDK into git.

### 16. Build / deploy / smoke

Typical local path (adjust if build root moved):

1. Build via `C:\veyra-deps\build-veyra-2.2.2.bat` (or new upstream script).
2. Copy `veyra_qml_ui.exe` + changed `qml/Veyra/*.qml` into `Veyra-2.2.2-New-NVIDIA-win64-portable/versions/<ver>/` only.
3. **Never** overwrite root portable `Veyra.exe` (launcher) with `veyra_qml_ui.exe` — Qt platform plugin init fails.
4. Smoke per [features.md](features.md) **Smoke matrix** (incl. L–O).

## Conflict rules

| Situation | Action |
|-----------|--------|
| Upstream already has equivalent feature | Keep upstream; drop or thin the mod; document in NOTICE |
| Symbol renamed | Follow call graph from QML/`QmlPlayerBridge` / `EnhanceGraph::process` / `VideoPresenter::present` |
| Compare API gained/lost args | Preserve `comparison` mode semantics: `0` off, `1` original-only (FG off), `2` split (FG on enhanced) |
| XeSS vs app FG | Split must **not** enable XeSS whole-buffer FG; app FG (DLSS/VFG/FSR) OK on enhanced |
| Generated FG lease | Must carry `referencesValid` + previous-parity refs; present overlay uses `refSlot` for gen frames |
| FPS badges | Live on **Main.qml** (survive picture fullscreen); Export page may mirror |
| GPU pin UX | Selecting a specific GPU in 性能設定 must pin **both** monitor + compute; no separate follow toggle |
| Cross-GPU DXGI | Capture on **display** adapter + staging bridge; do **not** force process GPU = display GPU |
| Output display pref | Apply on picture fullscreen only — never `placeFullscreenWindow` in `onStartScreen` |
| AMD OF missing in NVIDIA build | Mark `flow1` unavailable; recovery Amd→NVOF once; keep FG |

## Do not

- Blind-copy entire `EngineController.cpp` / `EnhanceGraph.cpp` from old mods onto new upstream
- Treat `Window.Maximized` as picture fullscreen (that bug is why work-area maximize exists)
- Pause FG for compare mode `2` (only mode `1`)
- Put split FPS overlays only inside `ProPage` (hidden in picture fullscreen)
- Default-on startup music (`introMusic !== false`); default must be **off** unless `introMusic === true`
- Feed Pro meters `implicitHeight` into `videoCardHeight` / `metersHeight`
- Force same-GPU pin for DXGI against dual-GPU user intent
- Call `placeFullscreenWindow` when starting screen capture (white primary HWND flash)
- Overwrite portable root `Veyra.exe` with the UI binary

## After port

1. Sync changed files into `publish/Veyra-NRVideo-mods` + `publish/release-assets/patch-files/`.
2. Refresh `veyra-*-mods-patch-sources.zip`.
3. Commit/push fork; update existing GitHub release notes/assets when asked 只更新 — do not create a new repo/PR unless requested.
4. Update this skill’s `features.md` **Upstream base** line if version changed.
5. Mirror skill copies under `.cursor/skills/veyra-mods-port/` and user `~/.cursor/skills/veyra-mods-port/`.
