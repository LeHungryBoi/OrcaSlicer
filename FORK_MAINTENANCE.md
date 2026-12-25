# OrcaSlicer Personal Fork — Maintenance Ledger

> **For every future agent and maintainer:** Read this file **before** editing GUI/rendering code or merging upstream into this fork. Update it **in the same commit** whenever you add/remove a fork change, merge upstream, or discover new evidence. Do not let this file drift from reality.

This repository is `LeHungryBoi/OrcaSlicer`, a personal fork of [`OrcaSlicer/OrcaSlicer`](https://github.com/OrcaSlicer/OrcaSlicer).

**Mission:** Fix OrcaSlicer's Windows-specific UI / system-wide stutter on our own hardware, and keep that fix alive across upstream updates — or retire it cleanly if upstream ever ships an equivalent fix.

---

## 1. Repository Layout, Remotes, and Branches

| Item | Value |
|---|---|
| Local checkout | `D:\8G_Project\OrcaSlicer` (full clone; `core.longpaths=true` set locally) |
| `origin` (fetch/push) | `https://github.com/LeHungryBoi/OrcaSlicer.git` |
| `upstream` (fetch only) | `https://github.com/OrcaSlicer/OrcaSlicer.git` — push URL is set to `DISABLED` so we never push to official |
| `main` | Clean, fast-forward-only mirror of `upstream/main`. **Never commit fork work directly on `main`.** |
| `win-ui-perf` | Active branch for our Windows UI/performance work and this ledger. Pushed to `origin`. |

Why `main` stays clean: it gives us an always-clean upstream reference tree for side-by-side builds, exact diffs, and A/B performance testing without our changes.

```powershell
# See only what our branch adds on top of the last merged clean main:
git log --oneline main..win-ui-perf
git diff main...win-ui-perf          # merge-base diff: our net patch

# See exact tree difference against the latest fetched upstream tip:
git fetch upstream
git diff upstream/main win-ui-perf   # two-dot (or space-separated) for git diff = exact tree diff

# List commits unique to our branch (two-dot for git log is correct here):
git log --oneline upstream/main..win-ui-perf
```

---

## 2. Current State (as of fork setup: 2026-12-25)

- **Fork base / last merged upstream commit:** `db9ef4684b5d34dbcc57fb919138d56f69090a0b` (`db9ef468`, committed 2026-12-24, `fix prim tower brim z-fighting (#18614)`).
- **Version at base:** `version.inc` has `SoftFever_VERSION` = `2.6.0-dev`. Latest official release at setup time was `v2.5.4`.
- **C++ changes on `win-ui-perf` right now:** **None yet.** Our C++ performance patch has **not** been written. Current fork delta is documentation only (`FORK_MAINTENANCE.md` + pointer block in `AGENTS.md`).
- **Do not assume the fix exists.** Any agent picking this up should first run the reproduction on the user's Windows machine, then implement and test a fix behind a toggle, then fill in Ledger entry #2.

---

## 3. What Problem Are We Solving? (Upstream Threads & Root-Cause Evidence)

Upstream has multi-year, high-comment threads about OrcaSlicer making the whole Windows desktop laggy (mouse cursor stutters, windows redraw slowly, Explorer/CAD/browser stutter while CPU/RAM look normal in Task Manager). Official developers could not reproduce on their PCs. OrcaSlicer's automated triage bot (`orcamon`) runs on **Linux only** and posted on 2026-12-23 / 2026-12-25 that it **has no Windows machine** and cannot test Windows' multiplane overlay (MPO) path — which is why these threads stay stuck.

"UI lag" in those threads actually mixes **three different mechanisms**. Keep them separate:

| Mechanism | Evidence & threads | What triggers it / known facts |
|---|---|---|
| **A. Windows OpenGL presentation ↔ DWM / MPO transition stalls (primary target)** | [#18490](https://github.com/OrcaSlicer/OrcaSlicer/issues/18490) (`[Windows 11 / NVIDIA] Desktop cursor stutters for seconds when leaving the Prepare viewport, even with an empty plate`, open since 2026-12-18); [#12601](https://github.com/OrcaSlicer/OrcaSlicer/issues/12601) (system-wide lag / mouse spikes, reported on Windows 10/11 up to 2.5.0); linked to [#3899](https://github.com/OrcaSlicer/OrcaSlicer/issues/3899) | Moving pointer from 3D viewport to sidebar/taskbar, or finishing a pan/orbit and letting redraws drop, causes DWM to move Orca's surface into **Independent Flip** on a plane. ETW `DxgKrnl` trace showed `VSyncInterrupt` intervals jumping to **~100 ms** (vs ~7 ms at 144 Hz) for ~2–5 s. **Disabling MPO system-wide eliminated it**; re-enabling MPO brought it back. Desktop cursor outside Orca stutters while Orca's own clicks still work. |
| **B. Device tab WebView2 / camera / network plugin / background timers** | #3899 comments (OctoPrint pages, Device tab camera feed, Bambu network plugin page faults/IRQL load); [#18245](https://github.com/OrcaSlicer/OrcaSlicer/issues/18245) | Device tab WebView2 and camera feeds drive heavy GPU/compositor load; Bambu network plugin caused excessive page faults and interrupts for some users. `DevManager` 5 s refresher keeps running while minimized (`MainFrame` `wxEVT_SHOW` only stops on hide), and Home login refresh timer runs WebView script every 2 s. |
| **C. Main-thread UI / config I/O / rebuild stalls** | [#997](https://github.com/OrcaSlicer/OrcaSlicer/issues/997) (`UI Slow to respond when changing settings tabs`, ~84 comments since 2023-05, still open); [#6388](https://github.com/OrcaSlicer/OrcaSlicer/issues/6388) (closed: `OrcaSlicer.conf` rewritten with ~1,720 tiny 4-byte writes on every UI tweak, painful on network/slow disks) | 1 s+ delay clicking Quality/Strength/Speed/Support tabs on Windows; config write amplification. |

### What the #18490 reporter already tested (do not re-test dead ends as standalone fixes)

Tested and **did NOT stop** the stutter (with MPO enabled): `glFinish()`, `DwmFlush()`, swap interval 0 or 1, 1-pixel `glReadPixels` readback, `BlitFramebuffer` `GL_BACK`→`GL_FRONT` **without** `SwapBuffers`, G-SYNC vs fixed refresh, HAGS on/off, NVIDIA power mode, native vs layered DXGI presentation flags, lower mouse polling rate (1000 Hz → 125 Hz), MSAA off, turning scene reuse off, and FPS caps of 60 / 30 / 5. Keeping redraws going continuously or a gradual ramp-down only **delayed** onset by roughly the redraw duration / 2–3 s — pointing to a **presentation-cadence / idle transition** rather than raw GPU throughput.

### What DID work in #18490's local test build

An offscreen OpenGL render target + CPU readback + **GDI bitmap child window** presentation (skipping `m_canvas->SwapBuffers()` on Windows) gave **zero visible stutter across 6/6 viewport exits**, including 4 pan-and-release cycles, and panning felt equally smooth. Bambu Studio 2.9.2.65 on the same PC was also smooth (worth investigating what swapchain/present model Bambu Studio uses — Bambu Studio and Orca share wxWidgets/OpenGL ancestry, so diffing Bambu Studio's GLCanvas3D presentation code is a high-value lead).

> **Important user-specific caveat:** The #18490 reporter had an **NVIDIA RTX 3090 + 144 Hz** monitor. The user's desktop (from profile: **AMD Ryzen 7 3800X + Radeon RX 580**) is different. Before writing a big fix, verify which of Mechanism A / B / C the user actually experiences, and on which driver/monitor configuration.

---

## 4. Reference Experiment from #18490 (Study It — Don't Blindly Commit It)

- Public attachment: `https://github.com/user-attachments/files/36530079/OrcaSlicer-2.5.4-presentation.patch`
- Reporter diagnostics zip: `https://github.com/user-attachments/files/36530039/OrcaSlicer-viewport-diagnostics.zip`
- **Offline local copy cached outside git tracking:** `D:\8G_Project\OrcaSlicer\.git\fork-refs\OrcaSlicer-2.5.4-presentation.patch` (inside `.git/`, never pushed).

That patch is written against `v2.5.4` (`74449c73`) and is **diagnostic harness code**, not a clean patch to apply onto `2.6.0-dev`. Its working `ORCA_PRESENT_TEST=bitmap` (`Bitmap16`) mode does:

1. `#ifdef __WXMSW__` only, and only when `m_canvas_type == ECanvasType::CanvasView3D`.
2. Creates a hidden child `HWND` of the wxGLCanvas HWND with `WS_EX_NOPARENTNOTIFY`, `WS_CHILD`, `WM_NCHITTEST` → `HTTRANSPARENT` (mouse passes straight through to wx canvas), `WM_ERASEBKGND` → 1, and `WM_PAINT` doing `SetDIBitsToDevice(...)`. DIB header uses `biBitCount = 32`, `biCompression = BI_RGB`, and **positive `biHeight = h`** (bottom-up), which matches `glReadPixels`'s bottom-up row order so no vertical flip is needed.
3. `begin()` binds its own non-MSAA FBO with `GL_RGBA8` color renderbuffer + `GL_DEPTH24_STENCIL8` depth/stencil renderbuffer sized to canvas client size, replacing `GL_FRAMEBUFFER` for the scene render. A `ScopeGuard` calls `restore()` to put back the previous FBO binding.
4. Instead of `m_canvas->SwapBuffers()`, `present()`:
   - Verifies current `wglGetCurrentContext()` and bound draw FBO match its FBO (bails out safely otherwise).
   - Binds `GL_READ_FRAMEBUFFER` to the FBO, saves and resets pixel-pack state (`GL_PACK_ALIGNMENT=4`, `ROW_LENGTH=0`, `SKIP_ROWS=0`, `SKIP_PIXELS=0`) and binds `GL_PIXEL_PACK_BUFFER` to 0 (important so `glReadPixels` doesn't write into an existing PBO offset!).
   - Calls `glReadPixels(0, 0, w, h, GL_BGRA, GL_UNSIGNED_BYTE, pixels.data())` (forces CPU/GPU sync).
   - Restores pixel-pack state and original draw FBO, `ShowWindow(child, SW_SHOWNOACTIVATE)` once, `InvalidateRect` + synchronous `UpdateWindow` so `WM_PAINT` blits immediately.
5. On any setup or presentation failure, destroys the child window and permanently falls back to normal `m_canvas->SwapBuffers()` for the process.

**Why `Bitmap16` as-is is NOT our final fix (limitations to solve or design around):**
- **Synchronous `glReadPixels` stalls the pipeline** every presented frame: 2560×1440×4 B = **14.7 MB/frame** (~0.88 GB/s at 60 FPS, ~2.1 GB/s at 144 FPS). On PCIe / iGPU / RX 580 this can hurt frame times or power usage. If we use readback, consider **async PBO readback with 1–2 frame ring buffer** (`GL_PIXEL_PACK_BUFFER` + fence sync) so the GPU is never synchronously blocked, or first test cheaper presentation alternatives.
- **Only handles `CanvasView3D` (Prepare)** — not `CanvasPreview` (Preview), UV editor, Design/CAD, or other `ECanvasType` canvases, or thumbnail offscreen captures. Also note frame capture (`m_frame_capture`, `GLCanvas3D.cpp` ~L3488) and `SceneCache` interact with where pixels are rendered.
- **Z-order / overlap / flicker / DPI / resize:** a native `HWND` child on top of a wxGLCanvas can overlap ImGui popups/tooltips only if those render inside the same GL frame (they do here because GDI presents after ImGui), but native menus/dialogs, drag overlays, `wx` erase/paint events, DPI scaling, and rapid resizing need explicit handling (`SetWindowPos` sizing, clip children, avoid `WM_PAINT` races).
- **Tearing / pacing:** `SetDIBitsToDevice` + `UpdateWindow` is not hardware-vsynced. Check perceived pan smoothness on the user's monitor.

**Other directions worth prototyping (behind toggles) before or alongside bitmap readback:**
1. Diff Bambu Studio's `GLCanvas3D` / wxGLCanvas creation and swap path vs Orca's to see why Bambu Studio stays smooth on the same machine (reporter-confirmed).
2. Win32/DXGI presentation modes that prevent DWM from promoting the viewport to MPO Independent Flip (e.g. a composition/DXGI swapchain or redirected window presentation that keeps DWM in composed flip mode) — only pursue if evidence shows Independent Flip entry is the trigger.
3. If CPU cost of bitmap presentation proves negligible at capped idle FPS (e.g. render scene uncapped while active, present via GDI or DXGI blit when idle), measure and compare.

---

## 5. Rendering / Preferences Code Map at Base `db9ef468`

Line numbers are exact for `db9ef468` — **after an upstream merge, grep the symbol names and update these numbers**.

| File | Symbol / lines at `db9ef468` | Why it matters to us |
|---|---|---|
| `src/slic3r/GUI/GLCanvas3D.cpp` | `GLCanvas3D::_render_frame(...)` (~L3300–3541) | Main frame pipeline: picking, scene vs overlay split, ImGui, final present. |
| `src/slic3r/GUI/GLCanvas3D.cpp` | `reuse_scene` / `_can_reuse_cached_scene` at **L3339**; `_render_scene` + `m_scene_cache` at **L3344–3349** | Upstream scene-reuse optimization from PR #15674 (commit `cb7bc15fa6082eb643a9150492ebd500a89322d5`). |
| `src/slic3r/GUI/GLCanvas3D.cpp` | `m_presented_signature` & `_overlay_signature(draw_data)` at **L3467–3480** | **"Skip unchanged frames"** (`opengl_skip_identical_frames`): when `reuse_scene` and overlay hash equals last presented signature, it returns at **L3477** **before drawing/swapping**. Turning this off caused immediate reproducible stutter in #18490 because `SwapBuffers()` runs continuously. |
| `src/slic3r/GUI/GLCanvas3D.cpp` | Frame capture at **~L3488** (`m_frame_capture`) | Screenshot/thumbnail capture hook — must keep working if presentation is redirected to an FBO. |
| `src/slic3r/GUI/GLCanvas3D.cpp` | **Final present block L3510–3540**: `if (m_canvas->IsShownOnScreen() && _set_current()) { m_canvas->SwapBuffers(); ... }` | **Single best choke point** for a Windows presentation policy. Already guards `IsShownOnScreen()` and rebinds this canvas's GL context before presenting (a modal dialog or another canvas sharing the app's one GL context may have stolen currency — see comment L3512–3516 and `is_frame_in_progress()`). Keep that rebind guarantee for any custom path. |
| `src/slic3r/GUI/GLCanvas3D.cpp` | `GLCanvas3D::on_idle` **L4793–4877**, `_get_effective_fps_cap()` **L9570**, `schedule_extra_frame(...)` | Idle dirty flags, `m_dirty` vs `m_overlay_dirty`, FPS cap pacing (`opengl_fps_cap` default 0 = unlimited at `AppConfig.cpp` L321). |
| `src/slic3r/GUI/GLCanvas3D.cpp` | `_is_scene_cache_enabled` **L9651**, `_is_scene_cacheable` **L9656**, `_is_frame_skipping_enabled` **L9688** | Note `_is_scene_cacheable()` returns false when Design/CAD sketch overlay is displayed (`SLIC3R_CAD`), while dragging gizmos/layer-height bars, or while interacting. |
| `src/slic3r/GUI/GLCanvas3D.hpp` | `m_scene_cache` L1087, `m_presented_signature` L1093, `is_frame_in_progress()` comment **L1146–1152**, `presented_frames()` L1343, `_render_frame` decl L1742 | Multi-canvas shared GL context constraints and presentation counters (`m_frame_counts.scene/reused/unchanged/presented`). |
| `src/slic3r/GUI/SceneCache.{cpp,hpp}` and `src/slic3r/GUI/GLTexture.cpp` (`copy_from_framebuffer`) | `SceneCache` | Already captures the rendered default framebuffer to a texture via `glCopyTexSubImage2D` (resolves MSAA). Reuse pattern knowledge if adding our own FBO. |
| `src/slic3r/GUI/FrameProfiler.{cpp,hpp}` | `m_frame_profiler.mark("swap")` at `GLCanvas3D.cpp` **L3520**; non-blocking GPU timer queries (4 frames in flight) | Built-in CPU/GPU section timings (shown via **Show render timings**). Measures Orca's CPU/GPU work — **not** DWM compositor latency or external cursor smoothness. |
| `src/slic3r/GUI/SceneBenchmark.{cpp,hpp}` | `run_scene_benchmark()` | Built-in scene benchmark; logs scene cache and VSync settings (`SceneBenchmark.cpp` L483). |
| `src/libslic3r/AppConfig.hpp` **L38–42**, `src/libslic3r/AppConfig.cpp` **L321–350** | `SETTING_OPENGL_FPS_CAP` (`opengl_fps_cap`), `SETTING_OPENGL_SCENE_CACHE` (`opengl_scene_cache`, default `true`), `SETTING_OPENGL_SKIP_IDENTICAL_FRAMES` (`opengl_skip_identical_frames`, default `true`), `SETTING_OPENGL_SHOW_FPS_OVERLAY`, `SETTING_OPENGL_SHOW_RENDER_TIMINGS` | Add any new preference key and default here. |
| `src/slic3r/GUI/Operations/PreferenceOps.cpp` **L535–560** (`Graphics > FPS`) and `src/slic3r/GUI/Preferences.cpp` **L1179, L1198, L2420–2425** | UI definitions and enable/disable coupling for the OpenGL settings | Put new preference UI checkbox in `PreferenceOps.cpp` next to FPS options (less conflict-prone than old monolithic `Preferences.cpp` blocks; still wire enable state in `Preferences.cpp` if dependent). |
| `src/slic3r/GUI/MainFrame.cpp` (`wxEVT_SHOW` handler) and `src/slic3r/GUI/DeviceCore/DevManager.cpp` | Mechanism B: 5 s device refresher, `reset_to_active()`, `refresh_connection()` | Only touch if profiling shows background timers / network plugin are the user's trigger. |

---

## 6. Change Ledger (Our Commits and Merge History)

**How to fill this in:**
- **C++ changes:** add one row per logical change/PR on `win-ui-perf`. Record exact files touched, config keys added, behavior when enabled vs disabled, and how to merge if upstream touches the same lines.
- **Upstream merges:** add a row with date, old base SHA → new base SHA, which files conflicted, and how conflicts were resolved.
- Don't try to record a commit's own hash inside itself (amending changes the hash). Refer to it by subject or fill its short SHA in the next ledger update.

| Date | Commit / type | Files touched | What changed and why | Merge / conflict strategy if upstream changes it | Status & verification result |
|---|---|---|---|---|---|
| 2026-12-25 | Initial fork setup (`win-ui-perf` based on `db9ef468`) | `FORK_MAINTENANCE.md` (new), `AGENTS.md` (4-line pointer block under title) | Fork scaffolding and maintenance rules. No C++ changes yet. | Keep pointer block at top of `AGENTS.md`; resolve any header conflict by keeping both upstream title and our pointer block. Exclude `FORK_MAINTENANCE.md` and pointer from any PR opened to upstream. | Setup only — untested in app (no build run yet). |

---

## 7. Upstream Sync / Merge Procedure (Default = Merge, Not Rebase)

We **merge** `upstream/main` into `win-ui-perf` rather than rebasing:
- Keeps already-pushed commit SHAs stable (no force-push, safe for multiple agents over time).
- Preserves a merge history showing *when* upstream's graphics code changed relative to our patch.
- `main` stays clean and FF-only, so `git diff main...win-ui-perf` is easy to read.

### Step-by-step

```powershell
cd D:\8G_Project\OrcaSlicer

# 0. Work must be committed (or stashed) and on a clean tree.
git status

# 1. Fast-forward clean main to official upstream and push mirror.
git switch main
git fetch upstream
git merge --ff-only upstream/main
git push origin main

# 2. Inspect what upstream touched BEFORE merging, especially graphics/UI files.
git log --oneline db9ef468..upstream/main -- src/slic3r/GUI/GLCanvas3D.cpp src/slic3r/GUI/GLCanvas3D.hpp src/slic3r/GUI/SceneCache.cpp src/slic3r/GUI/SceneCache.hpp src/slic3r/GUI/GCodeViewer.cpp src/slic3r/GUI/FrameProfiler.cpp src/slic3r/GUI/Operations/PreferenceOps.cpp src/libslic3r/AppConfig.cpp
# (Replace db9ef468 with the previous base SHA recorded in Section 2.)

# 3. Merge clean main into our work branch.
git switch win-ui-perf
git merge --no-ff main -m "Merge upstream/main into win-ui-perf (YYYY-MM-DD)"
```

### Conflict triage rules

1. **Never resolve rendering conflicts by just "taking ours".** Read `git log -p <old-base>..main -- <conflicted-file>` for upstream's intent first.
2. **Hotspots and how to merge them:**
   - **`GLCanvas3D.cpp` final present block (~L3510) or `on_idle` (~L4793):** Keep upstream's scene/overlay and context-rebinding logic intact. Our code should ideally be a narrow Windows-only helper called where `m_canvas->SwapBuffers()` used to be, with the normal `SwapBuffers()` fallback retained. If upstream refactored `_render_frame` into separate methods, re-attach our call at the new present site.
   - **SceneCache / `m_presented_signature` / skip-identical-frames logic:** Prefer upstream's newer cache/signature improvements; adapt our toggle condition on top rather than reverting upstream's cache key fixes (upstream's scene-cache key bugs cause stale viewport highlights/tooltips).
   - **`AppConfig.cpp` defaults / `AppConfig.hpp` defines / `PreferenceOps.cpp`:** Pure append conflicts — keep both sides' keys/controls, keep alphabetical or section ordering consistent.
   - **`AGENTS.md`:** Keep our short personal-fork block at the top plus upstream's changes below it.
3. **Dependencies changed?** Check `deps/` changes in `git diff <old-base>..main -- deps/`. If deps CMake files or versions changed, rebuild deps (`build_win.bat -d -s ...`) or clean deps tree first — stale `deps/build` libraries can cause mysterious link or runtime crashes.

### Step 4 — Close the loop (required on every merge)

- Update **Section 2** with the new upstream base SHA/date and update line numbers in **Section 5**.
- Add a merge row to the **Section 6 Ledger**.
- Build and run the **Section 9 Verification Checklist** before pushing `win-ui-perf` to `origin`.

---

## 8. Keeping Our Diff Mergeable (Design Rules)

1. **Windows-only isolation:** Wrap Windows presentation work in `#ifdef __WXMSW__`. If it exceeds ~150 lines in `GLCanvas3D.cpp`, put the Win32/D3D/DXGI helper class in its own files (e.g. `src/slic3r/GUI/WinViewportPresenter.{hpp,cpp}`, registered in `src/slic3r/CMakeLists.txt` alongside `GUI/SceneCache.cpp` at L621 / `GUI/FrameProfiler.cpp` at L625) so upstream merges to `GLCanvas3D.cpp` touch at most a few call lines.
2. **One preference + env override:** Add one `AppConfig` key (e.g. `win_present_mode`: `default` vs our fix, or `auto`/`off`) and one checkbox in `PreferenceOps.cpp`. Support an environment variable override (e.g. `ORCA_WIN_PRESENT_MODE=...`) read once at startup for instant A/B tests without rebuilding. Preserve default upstream behavior until our fix is proven, then decide default-on.
3. **Fallback path always works:** If custom presentation fails to initialize or encounters an unexpected GL state, log a `BOOST_LOG_TRIVIAL(warning)` once and fall back permanently (or for that frame) to standard `m_canvas->SwapBuffers()`.
4. **Follow upstream `AGENTS.md` style:** C++17, PascalCase classes, snake_case functions/variables, `#pragma once`, smart pointers/RAII, include every header you use (clang-tidy enforces include-what-you-use on changed lines), `SetSizerAndFit`. If adding new visible UI strings, wrap in `L(...)` as single full-sentence msgids and add any new source file to `localization/i18n/list.txt` (verify formatting with `scripts/run_gettext.bat --full`).
5. **Never commit build outputs** (`build/`, `build-dbg*/`, `deps/build*/`, `*.user`, installer zips) or `.git/fork-refs/` contents.

---

## 9. Build on This Windows Machine and Verify the Fix

### 9.1 Installed toolchain (verified 2026-12-25)

- **Visual Studio Build Tools 2026** (`vswhere` finds it at `D:\Program Files (x86)\Microsoft Visual Studio\18\BuildTools`; `build_win.bat` supports `--vs 2026` / auto-detect, writes `OrcaSlicer.slnx`).
- **CMake 4.5.2** at `D:\BuildTools\CMake\bin\cmake.exe` — `where cmake` already puts it first on PATH. (`build_win.bat` explicitly searches for a real CMake and skips Strawberry Perl's bundled CMake.) CI uses CMake `~4.3.0`; `build_win.bat` sets `CMAKE_POLICY_VERSION_MINIMUM=3.5` for older dep subprojects.
- **Proxy:** Downloads need the local proxy `http://127.0.0.1:2080`. User env `HTTP_PROXY`/`HTTPS_PROXY` and git `http.proxy` are already set. CMake ExternalProject `file(DOWNLOAD)` and git clones inside deps builds rely on env/git proxy — verify if a dep download stalls.

### 9.2 Build commands (batch file — invoke via `cmd /c` from PowerShell)

Run from `D:\8G_Project\OrcaSlicer` in PowerShell:

```powershell
# First time: build dependencies (MSVC Release -> deps/build/OrcaSlicer_dep) AND the slicer.
# Official deps are NOT published as release zip assets; they must be built once.
# On Ryzen 7 3800X (8c/16t), use -j 16 (or lower if RAM pressure). Deps build takes a long time on first run.
cmd /c "build_win.bat -d -s --config release -j 16"

# Subsequent slicer-only builds after pulling/editing C++:
cmd /c "build_win.bat -s --config release -j 16"

# Optional: stage a self-contained app folder with cmake --install (-i):
# Produces build\OrcaSlicer\orca-slicer.exe (all DLLs/resources beside it).
cmd /c "build_win.bat -s --config release -i -j 16"
```

- Without `-i`, the built binary is `build\src\Release\orca-slicer.exe` (default MSBuild or Ninja Multi-Config). With `-i`, the staged folder is `build\OrcaSlicer\` (`orca-slicer.exe` inside).
- **User preference (2026-12-25): no installer and no debugger for now — run straight out of the build folder.** Do **not** run `--installer` (needs NSIS, which is intentionally not installed). Note `-i` (`--install`) only runs `cmake --install` to stage a self-contained `build\OrcaSlicer\` folder — it does **not** invoke NSIS or an installer. Use an isolated config dir or `tools/mcp/orca_mcp.py` so daily settings aren't overwritten. Keep large build artifacts on D: (`D:\BuildTools` / repo `build` dirs, never C:).
- Leave `ORCA_RELEASE_BUILD` unset for local builds (official release signing pins are only needed when `ORCA_RELEASE_BUILD=ON`).
- Slicer config changes that touch CMakeLists require configure (default `build_win.bat -s` re-runs configure unless `--no-configure` is passed).
- Run `ctest --test-dir build -C Release --output-on-failure` (configure with `--tests` / `-DBUILD_TESTS=ON` first if `tests/` was skipped; default `build_win.bat` passes `-DBUILD_TESTS=OFF`).
- Run `scripts\run_clang_tidy.ps1` on changed C++ lines before pushing.

### 9.3 Isolated / automated testing without touching daily settings

OrcaSlicer has a built-in MCP server and Python driver (`tools/mcp/orca_mcp.py`, docs in `tools/mcp/README.md` and `docs/HLSD/mcp-server.md`). It auto-detects `build\src\Release\orca-slicer.exe` (and `build-clang\...`) on Windows:

```powershell
python tools\mcp\orca_mcp.py launch --bin "D:\8G_Project\OrcaSlicer\build\src\Release\orca-slicer.exe"
# Use printed tool names / orca_mcp.py call ... / screenshot ... / stop
python tools\mcp\orca_mcp.py stop
```

`launch` creates a fresh temporary `OrcaSlicer.conf` (setup wizard skipped, update checks and daily tips off), and on Windows gives the instance its **own WebView2 profile** so it doesn't clash with your normal OrcaSlicer session.

**Warning for manual double-click runs:** launching `orca-slicer.exe` normally **shares `OrcaSlicer.conf` and presets with your installed official OrcaSlicer** unless you pass a separate config/data dir or use `orca_mcp.py`. Never clobber your daily `D:\Program Files\OrcaSlicer` install with an experimental build — keep a backup copy of any official exe you replace (same discipline as Handy's `handy.exe.bak`).

### 9.4 Reproduction & performance verification protocol (Windows)

**Step 1 — Establish the baseline on the user's machine before claiming a fix works.**
Record: Windows build (`winver`), GPU model & driver version, monitor resolution/refresh rate, mouse polling rate. On `main` (clean `upstream/main` build), test:
1. Open Prepare with an empty plate (and also a real multi-color project later).
2. Set `FPS cap` = 0, `Reuse the 3D scene while idle` = on, then test `Skip unchanged frames` **off** (worst case from #18490) and **on** (default).
3. Orbit with LMB and pan with RMB around the viewport, release, immediately move the pointer into the settings sidebar / over Windows taskbar / outside the Orca window and keep moving it for ~5–10 s. Repeat **10 times**.
4. Score cursor smoothness outside Orca (smooth 60/144 Hz vs <10 Hz choppy cursor for seconds). Record how many of 10 exits stutter.
5. Also check long-session behavior (leave idle 30–60 min on Preview and Device tabs if relevant) to distinguish Mechanism A from B/C.

**Diagnostic control experiment (NOT a fix to ship):** Temporarily disable MPO system-wide and reboot to confirm whether the user's symptom is MPO-related. Registry: `HKLM\SOFTWARE\Microsoft\Windows\Dwm`, `DWORD OverlayTestMode = 5`, reboot. To revert: delete `OverlayTestMode` (or set 0) and reboot. Requires admin; do not leave this enabled silently on the user's machine.

**Step 2 — Measure, don't trust FPS alone.**
- In #18490, Orca completed 207 swaps in 7 seconds (~30 FPS) with max per-second interval ~35 ms while the desktop cursor was still visibly stuttering. **High SwapBuffers FPS does not prove the compositor is smooth.**
- Measure desktop cursor / DWM pacing with a second process or system-wide tool while moving the cursor outside the viewport (e.g. PresentMon / ETW `DxgKrnl` trace like #18490's `VSyncInterrupt` intervals, or LatencyMon / custom ETW sampling). Compare 10-exit stutter count before vs after.
- Use Orca's built-in overlays (`Show FPS overlay`, `Show render timings`, FPS overlay shows both **FPS** (presented swaps/s) and **3D** (scene redraws/s), plus `FrameProfiler` section ms) to make sure the fix didn't tank scene FPS or add huge CPU time per frame.
- Compare our toggle **ON vs OFF in the same binary** (via preference or env var) to isolate our patch from other build differences.

**Step 3 — Regression checklist after any fix OR upstream merge**
- [ ] Pan/orbit/zoom feel responsive; no input lag introduced by presentation buffering (watch out for 1–2 frame PBO latency tradeoffs).
- [ ] Resize window, maximize/restore, change DPI / move between monitors with different scaling.
- [ ] Hover highlights, tooltips, plate icons, and notification toasts update (no stale frame reuse).
- [ ] Gizmos (Move/Scale/Rotate, Measure, Paint, Layer Height, Cut, Assembly) render overlays and drag previews correctly.
- [ ] Switch between Prepare ↔ Preview ↔ Home ↔ Device tabs; hidden canvases don't steal renders or throw GL errors (`GL_INVALID_OPERATION` / context currency warnings in log).
- [ ] Open a modal dialog from a gizmo / toolbar and close it; context is rebound to correct canvas before presenting.
- [ ] Screenshot / plate thumbnail / 3MF project thumbnail export produces non-black, non-flipped images (especially if scene renders into our own FBO — verify `m_frame_capture` / thumbnail readback path).
- [ ] Minimize, restore, and occlude window behind another app — no hang, no runaway 100% GPU/CPU.
- [ ] Check Orca debug log for repeated warnings (`GLCanvas3D: could not rebind...`, fallback warnings, GL errors).

---

## 10. Retiring Our Fix If Upstream Officially Fixes It

Whenever upstream merges a fix touching OpenGL presentation, DWM/vsync, idle frame pacing, or `GLCanvas3D`:

1. Merge upstream into `main` and build a clean `main` binary.
2. Test the clean upstream build with the **exact Section 9.4 protocol** (including `Skip unchanged frames` off and the user's normal settings) on the user's Windows machine.
3. If upstream's fix passes the 10-exit test and smoothness benchmarks as well as ours (or better), **retire our C++ patch** rather than maintaining a parallel presentation path forever. Revert our C++ commits on `win-ui-perf` (or keep the preference default `off` for one release cycle), merge `main`, and record the retirement in the Ledger with the upstream PR/commit hash and test results.
4. Update `main` and push both `main` and `win-ui-perf` to `origin`.

---

## 11. Rules Specific to Contributing Back Upstream (Optional, Not Default)

Our fork is for the user's machine first — never auto-open PRs to `OrcaSlicer/OrcaSlicer`. If the user explicitly asks to submit a fix upstream:
- Do not include `FORK_MAINTENANCE.md` or the fork pointer block in `AGENTS.md` (cherry-pick only the clean C++ commits onto a fresh branch off `upstream/main`).
- Read `CONTRIBUTING.md` including its "If you are an AI agent" section, and follow upstream `AGENTS.md` (cross-platform support, `_L()` translation rules, `localization/i18n/list.txt`, clang-tidy, tests/verification notes, minimal non-duplicative diff).
