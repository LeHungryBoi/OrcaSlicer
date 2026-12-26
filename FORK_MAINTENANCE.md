# OrcaSlicer Personal Fork — Maintenance Ledger

> **For every future agent and maintainer:** Read this file **before** editing settings UI code or merging upstream into this fork. Update it **in the same commit** whenever you add/remove a fork change, merge upstream, or discover new evidence. Do not let this file drift from reality.

This repository is `LeHungryBoi/OrcaSlicer`, a personal fork of [`OrcaSlicer/OrcaSlicer`](https://github.com/OrcaSlicer/OrcaSlicer).

**Mission:** Eliminate OrcaSlicer's lag on Windows in the **left print-settings sidebar**:
1. Switching between parameter pages (**Quality, Strength, Speed, Support, Multimaterial, Others**).
2. Changing **printer / filament preset selections** in the sidebar dropdowns.
3. **Scrolling** through parameters in that panel (layer height, walls, speeds, etc.).
4. **Switching Global ↔ Objects** on the pill switch in the Process header (added 2026-12-27).

Upstream issue **#997** (`UI Slow to respond when changing settings tabs`, open since 2023-05-08, 84+ comments) and **#7089** (`option to disable or tune UI smooth scrolling`, open since 2024-10) track these symptoms. Upstream's `orcamon` test bot runs on Linux only and cannot reproduce the Windows delays.

> **Ruled out by the user (2026-12-25):** 3D viewport presentation stutter / Windows MPO / Independent Flip (#18490, and the cursor-focused part of #12601/#3899). **Do not chase MPO/OpenGL SwapBuffers presentation work for this fork.** Earlier notes about #18490 were superseded by the user's clarification.

---

## 1. Repository Layout, Remotes, and Branches

| Item | Value |
|---|---|
| Local checkout | `D:\8G_Project\OrcaSlicer` (full clone; `core.longpaths=true` set locally) |
| `origin` (fetch/push) | `https://github.com/LeHungryBoi/OrcaSlicer.git` |
| `upstream` (fetch only) | `https://github.com/OrcaSlicer/OrcaSlicer.git` — push URL is `DISABLED` so we never push to official |
| `main` | Clean, fast-forward-only mirror of `upstream/main`. **Never commit fork work directly on `main`.** |
| `win-ui-perf` | Active branch for our Windows sidebar performance work and this ledger. Pushed to `origin`. |

```powershell
# Our commits and our net diff on top of clean main:
git log --oneline main..win-ui-perf
git diff main...win-ui-perf

# Exact tree difference against the latest fetched upstream tip (two-dot / space-separated for git diff):
git fetch upstream
git diff upstream/main win-ui-perf
```

---

## 2. Current State

- **Base upstream commit:** `db9ef4684b5d34dbcc57fb919138d56f69090a0b` (`db9ef468`, 2026-12-24, version `2.6.0-dev`).
- **Branch:** `win-ui-perf`. See Section 6 (Change Ledger) for the current C++ changes and their commit subjects/SHAs.

---

## 3. Root Cause of the Sidebar Lag (Evidence from Code & Upstream Research)

The left settings panel on current Orca main is `src/slic3r/GUI/ParamsPanel.cpp` + `src/slic3r/GUI/Tab.cpp` (not the legacy `Sidebar.cpp`/`ScrollWrapper.cpp` filenames from older forks).

### A. Switching Quality ↔ Strength ↔ Speed ↔ Others destroys and rebuilds every native control

Call chain on `db9ef468`:
`m_tabctrl` selection event (`Tab::create_page_tree` ~L339) → `Tab::tree_sel_change_delayed` (~L8717) → `Tab::clear_pages()` (~L8554):
1. `Page::clear()` (`Tab.cpp:10353`) calls `OptionsGroup::clear()` (`OptionsGroup.cpp:675`) for every group: sets `group->sizer = nullptr`, `line.widget_sizer->Clear(true)` (destroys child HWNDs), clears `m_fields`.
2. `ParamsPanel::clear_page()` (`ParamsPanel.cpp:565`) calls `m_page_sizer->Clear(true)` to delete the group sizer shells/labels.
3. Then `Tab::activate_selected_page()` (~L8635) → `Page::activate` / `Page::activate_group` (`Tab.cpp:10283, 10316`) → `OptionsGroup::activate` (`OptionsGroup.cpp:606`) → `OptionsGroup::activate_line` recreates **every** label, `Field` (`OptionsGroup.cpp` field factory ~L58-153), icon, `StaticLine` and `wxSizer` from scratch.

**Why upstream's control pool barely helps:** `free_window` (`Field.cpp:924`) only pools `custom_ctrl` field windows (`OptionsGroup::clear` only calls `free_window` for `custom_ctrl`); ordinary widget sizers are destroyed via `Clear(true)` and every `Field` C++ object is destroyed and recreated. ProcMon in #997 showed "a million image file reads" per switch and **zero file reads on revisit when hiding pages instead of destroying them** (`akoolenbourke`).

**Upstream attempts and their status:**
- **#5386 / #5400** (May 2024, merged then reverted 1 day later): hid pages instead of destroying them, then called `reload_config()` on every tab on every parameter change. SoftFever's stated objections: (1) don't reload all tabs on every change, (2) UI logic assumes dynamic pages are rebuilt, (3) preferred widget control pool (which later got partially re-added in `1ff70be2` and still doesn't prevent `Field` wrapper/sizer rebuild).
- **#18208** (`69405de6`, merged 2026-12-08, already in `db9ef468`): fixed handle leaks from unpooled fields — explicitly does **not** fix switch speed.
- **PR #15674 (`cb7bc15`)**, **#15811 (`6a254c35` / `IdleScheduler` + incremental `Page::build_step`)**, **#14217 (binary `.opc` preset cache)**, **#14437 (printer preset switch)** — all already in `db9ef468`. They speed first build/prebuild or catalog loading, **not** repeat tab switches (`yw4z` noted ~150 ms+ draw/layout cost of the parameter area even after deferral).
- **PR #18133** (`teal-bauer`, `91d7a7e5`, "Reuse built process settings pages on Windows", **OPEN, unmerged**, `dirty` vs main): caches built `TabPrint` pages on Windows and got **−60% median switch time** (1320 ms → 531 ms on Win11/RTX 3090). **Never merged cleanly / not maintainer-reviewed.** We did **not** cherry-pick it verbatim — we wrote a safer variant (see below) fixing its lifetime and visibility bugs:
  1. #18133 left cached group sizers attached-but-hidden inside shared `m_page_sizer`; any other tab's `clear_pages()` → `m_parent->clear_page()` (`m_page_sizer->Clear(true)`) destroyed them while `group->sizer` stayed non-null → **use-after-free on revisit**.
  2. Its `Show(false)` / `Show(true)` on group sizers collided with `ConfigOptionsGroup::update_visibility` early returns (single-row groups never got `Show(true)` back → collapsed/invisible rows).
- **PR #18264** (`UshMask`, "Honor the latest selection when switching settings pages", **OPEN, unmerged**): small clean fix for rapid tab clicks where `UIBuildCanceled` left `m_active_page` non-null on a cleared page, so re-selecting it hit `if (m_active_page == page) return false;` and showed a blank/stale page. We **did** port this (`SettingsPageSwitch.hpp` + tests) — credit to `UshMask`.

### B. Scrolling the parameter list on Windows

- Main settings scroll view is `ParamsPanel::PageScrolledWindow` (`ParamsPanel.cpp`), a `wxScrolledWindow`. Upstream's default `wxScrollHelper` turns **one wheel notch into `linesPerAction` (default 3) separate line-scroll events**, and each one calls `Update()` (synchronous repaint flush) plus `ScrollWindow()` before the next; fast wheel bursts therefore queue up behind the hand.
- **Fork fix (2026-12-26):** `PageScrolledWindow` binds `wxEVT_MOUSEWHEEL` itself, accumulates `GetWheelRotation()` (handles high-resolution wheels), multiplies whole notches by `GetLinesPerAction()`, coalesces bursts through a 1 ms `wxTimer`, and calls `Scroll(-1, y + lines)` **once per burst** instead of once per line event. Measured with `ORCA_PROFILE_SCROLL=1`: each `Scroll` takes **~1–2 ms** (12 rapid notches coalesced into 9 scrolls, ~12 ms total). `ORCA_PROFILE_SCROLL=1` logs `Settings scroll lines=… from=… to=… ms=…`. Horizontal wheel events still fall back to wx. The `wxEVT_SCROLL_CHANGED` → `EnsureVisible` handler and `ShouldScrollToChildOnFocus` remain as upstream.
- `ParamsPanel::create_layout()` used to force `m_page_view->SetDoubleBuffered(true)` on Windows; the fork makes it configurable (`win_settings_scroll_double_buffer`, default **off**). With the custom wheel handler the default off keeps native `ScrollWindow` blits.
- Upstream **#15902** (`bd65cce3`, merged 2026-09-27, already in our base) fixed scroll rate DPI scaling (`SetScrollbars(1, FromDIP(20), ...)` — was unscaled 20 px, too slow at 125%/150% DPI).

### C. Printer / filament preset dropdown switches and config writes

- Selecting a filament preset runs `Plater` `on_select_preset` → `filament_preset_picked` (`Plater.cpp:13842+`): `preset_bundle->export_selections(*app_config)`, updates dynamic filament lists, calls `on_config_change(full_config())` and invalidates plate slice results. Printer switches go through `load_current_presets` (`GUI_App.cpp:10469+`) → `TabPrinter::update_pages()`, `load_current_preset()` on tabs (`Tab.cpp:7844` → `update()`, `reload_config()`), combo refills.
- Our cached inactive `TabPrint` pages reload values **when activated** (`page->reload_config()` after `toggle_options()`), so preset switches do not need to touch inactive pages eagerly.
- `AppConfig` save-on-idle (`GUI_App.cpp:4022`) is **next-idle, not time-debounced**: any `app_config->dirty()` saves on the GUI thread during idle. On Windows `AppConfig::write_config_file` (`AppConfig.cpp:1428-1453`) takes a cross-process `InstanceLock` and writes atomically **twice** (`.conf` + `.conf.bak`, from #15861). Not changed in our first pass — measure first (pure tab switches do not write `app_config`, preset switches do). Keep config dir on a local SSD (network drives cause 5–10 s stalls, #5432).

### D. Machine-side multipliers to check if Windows delays stay >300 ms

- **#16760** (closed): on one Win11 machine, clean boot cut filament page build from **1155 ms → 126 ms** (external overlay/hook software multiplying native HWND creation cost 10×). If our switch times stay ~500 ms+ while upstream Linux bot sees 150–250 ms, check running overlays/OSD/hooking tools (`tasklist /m` or clean boot).
- **#3899 / #997 comments:** Avast removal, Windows Exploit Protection ("Flow Control" rules) adjustment, disabling the Bambu network plugin (stealth mode) helped subsets of users.

### E. Switching Global ↔ Objects on the Process header pill (fixed 2026-12-27)

The control is a **pill-shaped two-state toggle switch**, not a tab bar: `ParamsPanel::m_mode_region`, class `SwitchButton` (`src/slic3r/GUI/Widgets/SwitchButton.cpp`), labels `"Global"` (off, left) and `"Objects"` (on, right). In `widget_list` its accessible name is `"Process"` (from `m_title_label` beside it) and its value is `"Global"` or `"Objects"`.

Baseline measured on Windows (`ORCA_PROFILE_TAB_SWITCH=1` + MCP `widget_click` roundtrip, Voron 2.4 / dark-mode user config copy, maximized 1934×1054 window, 20 mm box selected): **Global→Objects median 150 ms, Objects→Global median 274 ms** (fresh light config: 129 / 211 ms).

Root causes found by sub-phase timing:
1. `Tab::tree_sel_change_delayed` cross-tab branch (`!m_parent->is_active_and_shown_tab(this)`) called `current_tab->clear_pages()` on the outgoing Global `TabPrint`, destroying **every cached Process page's controls** so the return trip rebuilt them (`Page::activate` 130–190 ms + `toggle_options` ~20 ms per roundtrip).
2. `TabPrintModel` / `TabPrintPlate` (Object/Part/Layer/Plate) pages were not panel-backed, so visiting Objects also rebuilt their pages from scratch whenever a page other than 4-option Frequent was selected (`Quality` rebuild `Page::activate` ~310 ms, leaving `clear_pages` ~58 ms).
3. **Recursive `Freeze()`/`Thaw()` dominates on MSW:** `wxWindowBase::Freeze/Thaw` recursively walks `GetChildren()` of the window — including **hidden panels detached from sizers** because detaching a sizer item does not change the HWND parent. Measured: `Sidebar` `Freeze` ~54 ms / `Thaw` ~56 ms in `part_selection_changed`, and `m_page_view` `Freeze` ~51 ms / `Thaw` ~55 ms inside `Tab::OnActivate`. When the outer `Sidebar` was frozen, inner `m_page_view` Thaw was a no-op count decrement (hiding its cost); removing only one layer shifts the synchronous repaint to the other.
4. Smaller overheads: `wxWindowUpdateLocker` on `OnToggled`'s `GetParent()` (whole notebook), `m_tabctrl->Update()` synchronous strip redraw, and `unselect_tree_item()` emitting a nested `wxEVT_TAB_SEL_CHANGED` with selection `-1` ("can not find page with current selection" error log on every cross-tab switch).

---

## 4. Our C++ Implementation (What We Changed and Invariants)

All behavior is **Windows-only (`__WXMSW__`)** except preference defaults (harmless cross-platform) and the header-only `SettingsPageSwitch` class (used on all platforms just like upstream `m_page_switch_*` booleans).

### New / changed preference keys (`src/libslic3r/AppConfig.hpp`, `AppConfig.cpp`)
| Config key | Macro | Default | Where in Preferences UI |
|---|---|---|---|
| `win_process_page_cache` | `SETTING_WIN_PROCESS_PAGE_CACHE` | `true` | Preferences → General → **Settings sidebar** → *Reuse open Process pages when switching tabs* (takes effect live on next switch; turning off cleanly frees cached pages on next switch) |
| `win_settings_scroll_double_buffer` | `SETTING_WIN_SETTINGS_SCROLL_DOUBLE_BUFFER` | `false` | Same section → *Use double-buffering in the settings list* (`restart_needed = true`, read in `ParamsPanel::create_layout`) |

UI checkboxes are in `src/slic3r/GUI/Operations/PreferenceOps.cpp` under `#ifdef _WIN32` (`General > Settings sidebar`). Not in `canvas_preferences()` (that list is for live 3D canvas refreshes).

### Process page cache (`Tab.cpp`, `Tab.hpp`, `ParamsPanel.cpp`)
**Scope:**
- `can_reuse_process_pages()` (idle prebuild, `m_settings_version` skip-refresh) still requires `!m_publish_host` and `this == wxGetApp().get_tab(Preset::TYPE_PRINT)` and `win_process_page_cache=true`.
- Per-page container panels (`use_page_panel` in `Page` ctor) are also used on `__WXMSW__` by the four sidebar model/plate tabs (`is_sidebar_object_tab`: `!m_publish_host` and `m_type` is `TYPE_MODEL` or `TYPE_PLATE`) and reused by `sidebar_object_cache_enabled()` (also reads `win_process_page_cache`). They are **lazily built on first visit** (never idle-prebuilt — `cached_pages_prebuild_pending()` stays `TYPE_PRINT`-only). `TabFilament`, `TabPrinter` (in the separate `ParamsDialog` panel) keep upstream destroy/rebuild behavior.

**Panel-container invariant (critical):** once a `Page` has `m_page_panel` (its `m_vsizer` is the panel's sizer, and all panels remain `wxWindow` children of `m_page_view` even when detached from a sizer), `page->panel()` must always be attached and shown when that page is activated — regardless of whether the reuse preference is ON or OFF. The preference only controls whether built controls are **kept** (`show_cached_page_panel`/`detach_cached_page_panels` instead of `clear_pages`) or **rebuilt**. `ParamsPanel::clear_page()` detaches panels/sizers from **all five** main sidebar tabs (`m_tab_print`, `m_tab_print_plate`, `m_tab_print_object`, `m_tab_print_part`, `m_tab_print_layer`) before `m_page_sizer->Clear(true)`; `~ParamsPanel()` calls `clear_pages()` on all of them. Never let `m_page_sizer->Clear(true)` run while a cached panel is still attached unless it was detached first.

**Global ↔ Objects switch path (`__WXMSW__`):**
- `ParamsPanel::OnToggled` no longer creates `wxWindowUpdateLocker` on `GetParent()`.
- Cross-tab branch of `tree_sel_change_delayed`: `keep_outgoing_cache` is true for Process and (when `sidebar_object_cache_enabled()`) model/plate outgoing tabs; it preserves `current_tab->m_active_page` across `unselect_tree_item()` and calls `detach_cached_page_panels()` (hides & detaches page panels from `m_page_sizer` without touching controls or `applied_version`). `current_tab->unselect_tree_item()` is wrapped with `m_disable_tree_sel_changed_event = true` (RAII `ScopeGuard`) so it cannot emit a nested `-1` selection event. `m_page_view` Freeze/Thaw in this branch is skipped when `keep_outgoing_cache || can_reuse_process_pages()`.
- `Tab::OnActivate()`:
  - Global cached skip-refresh fast path (built panel, `!visibility_pending()`, `applied_version() == m_settings_version`) shows only that panel and runs panel/view `Layout` + `FitInside`, no `activate_selected_page`/`reload_config`.
  - General `OnActivate()` path on MSW always attaches/shows `m_active_page->panel()` and hides the others; `activate_selected_page` skips groups that are already built; for `object_panel_page` it calls virtual `reload_config()` (which is `TabPrintModel::reload_config`, applying null keys on the target page). On MSW `OnActivate()` **never calls `m_page_view->Freeze()/Thaw()`** (non-MSW keeps upstream Freeze/Thaw).
- Inner tab switch inside an Object tab (`tree_sel_change_delayed` main branch): `reuse_pages` on MSW is true when `can_reuse_process_pages() || (sidebar_object_cache_enabled() && is_sidebar_object_tab(this))` and `outgoing_page != nullptr`. `skip_refresh` remains `can_reuse_process_pages()`-only, so Object pages always run `activate_selected_page` (skips built groups) + `reload_config` after panel swap.
- `ObjectList::part_selection_changed()` on MSW does **not** call `panel.Freeze()/Thaw()` on `Sidebar` (still calls `panel.Layout()`). `TabPrintModel::update_model_config()` on MSW only runs `toggle_options()` and `m_active_page->update_visibility()` when `IsShown()` (hidden cached object tabs get both in `OnActivate`).
- Cross-tab selection inside `wxEVT_TAB_SEL_CHANGED` uses `m_tabctrl->Refresh()` instead of synchronous `m_tabctrl->Update()` on MSW.
- `Tab::msw_rescale()` and `sys_color_changed()` also update built (`!build_pending()`) cached Object pages.

**Per-page container panels (the current design, `__WXMSW__`):**
`Tab::add_options_page()` gives each global Process page its own `wxPanel` (`Page::m_page_panel`) with a vertical sizer; all that page's option groups/controls are children of that panel, and the panel is added (initially hidden) to `ParamsPanel::m_page_sizer`. A page switch then:
- hides the outgoing panel and shows the incoming panel via `Tab::show_cached_page_panel()` — one `Show/Hide` per panel instead of recursively hiding/showing every group's native controls (measured 0.1 ms vs 20–70 ms for per-group `ShowItems`/detach);
- **does not call `Freeze()`/`Thaw()` on the scrolled window for a cached switch** — on MSW `wxScrolledWindow::Freeze()` and `Thaw()` each cost ~25 ms; hiding the old panel and showing the new one happen atomically inside the same handler, so there is no intermediate paint to lock out. Freeze/Thaw remains only on the rebuild (`clear_pages()`) path;
- skips `activate_selected_page()`/`page->reload_config()` entirely when the page is built, its visibility was applied, and its `Page::m_applied_version` equals `Tab::m_settings_version` (see below);
- lays out the panel and calls `m_page_view->Layout()` / `FitInside()` so the scrollbar tracks the new page height.

**Skip-refresh versioning:** `Tab::m_settings_version` is bumped by `mark_settings_changed()` from `reload_config()`, `update_mode()`, `update_visibility()`, `on_value_change()`, `load_key_value()`, `on_presets_changed()`, `update_extruder_variants()` and `TabPrint::update()`. A successful activation (reuse or rebuild) stores the version in `Page::m_applied_version`; `Page::clear()` resets it to 0. Any edit, preset switch, extruder variant switch or mode change therefore forces a full `activate_selected_page()` (which runs `toggle_options()`/`update_visibility()`/`update_changed_ui()`) plus `reload_config()` on the next visit to each stale page.

**Idle prebuild + preparation of inactive pages:** `ParamsPanel::SettingsPagePrebuild` drives `Tab::cached_pages_prebuild_pending()` / `Tab::prebuild_cached_pages_step()`. It first builds one group per idle unit for cached pages other than `m_active_page` (identified by having a `m_page_panel`, not by `can_reuse_process_pages()` — the latter needs the tab completed and returned false during early startup prebuild), then runs `Tab::prepare_cached_page(page)` one page per idle unit: temporarily sets `m_toggle_page = page` (so `get_field`/`get_line`/`toggle_option` and `TabPrint::toggle_options`'s `support_style`/`brim_type`/`wipe_tower_wall_type` lookups use `option_target_page()`), runs `toggle_options()`, `page->update_visibility(m_mode, true)`, `page->reload_config()`, `update_changed_ui()` and `page->refresh()`, then records `m_applied_version = m_settings_version` and `m_prebuild_prepared = true`. Result: **first clicks** on every cached page take the skip-refresh path too (~2–9 ms handler instead of 30–60 ms, and no 270–580 ms cold build).
`cached_pages_prebuild_pending()` treats an inactive page as pending when `build_pending() || !prebuild_prepared() || visibility_pending() || applied_version() != m_settings_version`. `Tab::mark_settings_changed()` calls `MainFrame::wake_idle_prebuild()` (restarts the idle timer if prebuild already started), so after edits, preset switches or mode changes the inactive cached pages are re-prepared in the background after the 500 ms idle quiet period. `Tab::update_mode()` marks the active cached page refreshed after it updates that page's rows. Successful activation (`tree_sel_change_delayed` / `OnActivate`) also sets `prebuild_prepared = true`.

**Ownership / cleanup invariants (still required):**
1. `Tab::clear_group_shells()` (used by `Tab::clear_pages()` on `__WXMSW__`): detaches every `group->sizer` shell into a local vector → runs `p->clear()` on all pages (nulls `group->sizer`, clears widget sizers / pools custom_ctrl windows) → calls `gs->Clear(true); delete gs;` on each detached shell. `~wxSizer()` alone does not `Destroy()` `Item_Window` label/staticline HWNDs; `Clear(true)` does.
2. `ParamsPanel::clear_page()` calls `print_tab->detach_sizers_from(m_page_sizer)` before `m_page_sizer->Clear(true)`. For panel-backed pages this detaches the **page panels** (marking `m_panel_attached=false`) so `Clear(true)` cannot destroy them; for non-panel pages it still detaches group sizers. `show_cached_page_panel()` re-adds a detached panel when the page is shown again.
3. `Tab::update_current_page_in_background()` uses `clear_group_shells()` and sets `m_active_page = nullptr` when `can_reuse_process_pages()`, avoiding shell leaks and stale `m_active_page`.
4. `Tab::OnActivate()` calls `show_cached_page_panel(m_active_page, true)` before `activate_selected_page()`, then `reload_config()` and records `m_applied_version` (handles returning to Process from Filament/Printer tabs, since `m_active_page` stays non-null across outer tab switches).
5. `Tab::msw_rescale()` and `sys_color_changed()` also update cached built pages (`p == m_active_page || !p->build_pending()`) so hidden cached pages pick up DPI changes and dark-mode theme updates.
6. `ParamsPanel::~ParamsPanel()` calls `clear_pages()` on `m_tab_print` too (not only `m_current_tab`) so detached cached group shells are freed before wx destroys `m_page_view`.
7. The old `detach_page_groups()` / `attach_cached_page_groups()` helpers remain as fallbacks for a cached page without a panel (not expected for the global Process tab).

### Rapid-click race fix (`SettingsPageSwitch.hpp`, from upstream PR #18264 by `UshMask`)
Replaces `m_page_switch_running` / `m_page_switch_planned` booleans on `Tab` with `SettingsPageSwitch m_page_switch`.
- `run()` tracks `m_running` via `ScopeGuard` (exception-safe) and `m_pending`; re-entrant calls set `m_pending = true` and return.
- Outer loop runs until `!canceled && !m_pending`; on `canceled` (our `tree_sel_change_delayed` returns `true` after catching `UIBuildCanceled`) it sets `active` (`m_active_page`) = `nullptr` so the next iteration cannot early-return on a cleared page.
- `throw_if_canceled` checks `m_page_switch.pending()` instead of `m_page_switch_planned`.
- Catch block in `tree_sel_change_delayed`: when `can_reuse_process_pages()` it calls `clear_pages()` (cleanly frees partial/cached shells) instead of `m_active_page->clear()`.

### Timing instrumentation
Set environment variable `ORCA_PROFILE_TAB_SWITCH=1` before launching `orca-slicer.exe` to log per-switch wall time and whether the page cache was used:
`Settings page switch title="Speed" reuse=1 ms=...` via `BOOST_LOG_TRIVIAL(info)` (check log file via Help → Show Configuration Folder / debug logs, or console when launched with log-to-console if applicable).
Additional `Settings page switch subphase=<name> ms=...` lines break down freeze/invalidate/hide_panel/show_panel, `activate`/`update_changed_ui`/`update_description_lines`/`toggle_options`/`update_visibility`/`activate_selected`, `reload_config`, `parent_layout`/`panel_layout`/`view_layout`/`fit_inside`, and `thaw`; on a skipped warm switch only the panel hide/show and layout lines appear.

### Scrolling change (`ParamsPanel.cpp`)
`m_page_view->SetDoubleBuffered(...)` now reads `SETTING_WIN_SETTINGS_SCROLL_DOUBLE_BUFFER` (default `false`) instead of hardcoded `true`.

---

## 5. Upstream Sync / Merge Procedure (Default = Merge, Not Rebase)

We **merge** `upstream/main` into `win-ui-perf` rather than rebasing (keeps pushed SHAs stable, preserves merge history showing when upstream touched `Tab.cpp`/`ParamsPanel.cpp`, and keeps `main` clean for clean A/B builds).

```powershell
cd D:\8G_Project\OrcaSlicer
git status                  # clean tree first

git switch main
git fetch upstream
git merge --ff-only upstream/main
git push origin main

# Review upstream changes to our hot files BEFORE merging (replace OLD_BASE with last merged base SHA from Section 2):
git log --oneline OLD_BASE..main -- src/slic3r/GUI/Tab.cpp src/slic3r/GUI/Tab.hpp src/slic3r/GUI/ParamsPanel.cpp src/libslic3r/AppConfig.cpp src/libslic3r/AppConfig.hpp src/slic3r/GUI/Operations/PreferenceOps.cpp

git switch win-ui-perf
git merge --no-ff main -m "Merge upstream/main into win-ui-perf (YYYY-MM-DD)"
```

### Conflict triage by file
- **`src/slic3r/GUI/Tab.cpp` — `tree_sel_change_delayed`:** our main hunk sits right after `if (m_active_page == page) return false;` and wraps `m_page_view->Freeze()` / `clear_pages()` / `activate_selected_page` in a `reuse_pages` branch. **Always preserve `m_publish_host || (...)` in the `activate_selected_page` condition** (an upstream change #18133 missed when patch context shifted). Keep `m_page_switch.pending()` in `throw_if_canceled`.
- **`Tab.cpp` — `clear_pages()` / `clear_group_shells()`:** our `clear_pages()` on `__WXMSW__` detaches group sizers before `p->clear()` and explicitly runs `gs->Clear(true); delete gs;`. If upstream changes `OptionsGroup::clear()` so it deletes its own `sizer` (check `OptionsGroup.cpp` in `git diff OLD_BASE..main -- src/slic3r/GUI/OptionsGroup.cpp`), **reconcile ownership immediately** so we never double-delete or leak `gs` shells.
- **`Tab.cpp` — `msw_rescale` / `sys_color_changed` / `OnActivate` / `update_current_page_in_background`:** keep our `can_reuse_process_pages()` branches alongside upstream's logic.
- **`Tab.cpp` `m_page_switch` vs `SettingsPageSwitch.hpp`:** if upstream merges PR #18264 officially, drop our duplicate local files/hunks cleanly in favor of upstream's identical implementation (`SettingsPageSwitch.hpp` and `test_settings_page_switch.cpp` can then be removed from our fork diff if upstream versions are identical).
- **`ParamsPanel.cpp` — `clear_page` / `~ParamsPanel` / `create_layout`:** preserve `detach_sizers_from(m_page_sizer)` for all five main sidebar tabs in `clear_page`, all five tabs' cleanup in destructor, and preference-driven `SetDoubleBuffered`. Keep `FromDIP(20)` scroll rate from upstream #15902.
- **`GUI_ObjectList.cpp` — `part_selection_changed` / `Tab.cpp` — `update_model_config` / `OnActivate`:** keep `panel.Freeze()/Thaw()` off on `__WXMSW__` (still `panel.Layout()`), `IsShown()` guard on `toggle_options`/`update_visibility` in `TabPrintModel::update_model_config` (`IsShown()` may have changed upstream — preserve intent: hidden cached pages refresh visibility in `OnActivate`), and never reintroduce `m_page_view->Freeze/Thaw` in `OnActivate` on MSW. If upstream changes `Page` to parent `m_page_panel` somewhere else than `m_page_view`, re-check the HWND parent invariant behind cross-tab Freeze cost.
- **`AppConfig` / `PreferenceOps.cpp`:** pure append conflicts — keep both sets of keys/checkboxes. Our keys start with `win_` and live under `SETTING_WIN_*` macros so name collisions are unlikely.
- **`deps/` changed in merge?** Rebuild deps (see Section 6) before testing so stale libraries don't cause link/runtime failures.

After every merge:
1. Update Section 2 base SHA, Section 6 merge ledger row, and any line numbers mentioned in this doc.
2. Build and run the Section 7 verification checks (unit tests + sidebar regression checklist + timing A/B).
3. Push `win-ui-perf` to `origin`.

---

## 6. Change Ledger

| Date | Commit / merge | Files touched | What changed & why | Merge / conflict strategy | Status & test result |
|---|---|---|---|---|---|
| 2026-12-25 | `docs: add personal fork maintenance ledger and agent pointer` (`573ae67`) + `4ed2b7e` | `FORK_MAINTENANCE.md`, `AGENTS.md` | Initial fork setup (MPO focus — superseded). | Keep pointer block at top of `AGENTS.md`; exclude both from upstream PRs. | Done. |
| 2026-12-25 | `3f16a9c5b4` — `perf: cache Windows Process settings pages and make sidebar scroll unbuffered` | `src/libslic3r/AppConfig.hpp`, `src/libslic3r/AppConfig.cpp`, `src/slic3r/GUI/Operations/PreferenceOps.cpp`, `src/slic3r/GUI/Tab.hpp`, `src/slic3r/GUI/Tab.cpp`, `src/slic3r/GUI/ParamsPanel.cpp`, new `src/slic3r/GUI/SettingsPageSwitch.hpp`, new `tests/slic3rutils/test_settings_page_switch.cpp`, `tests/slic3rutils/CMakeLists.txt` | Process page caching via detach/re-attach (`win_process_page_cache` default true); scroll double-buffer off by default (`win_settings_scroll_double_buffer` default false); `SettingsPageSwitch` rapid-click race fix (ported from open upstream PR #18264 by `UshMask`, inspired by unmerged #18133 with sizer lifetime & `Show(true)` fixes). `ORCA_PROFILE_TAB_SWITCH=1` timing log. | Follow Section 5 conflict triage; exclude `FORK_MAINTENANCE.md`/`AGENTS.md` fork block from upstream PRs. | Built & installed; cache active (`reuse=true`) but warm switches still 100–580 ms (per-group Show/Hide + Freeze/Thaw dominated) — superseded by `7bb8576751`. |
| 2026-12-26 | `7bb8576751` — `perf: show cached Process pages via container panels and skip redundant refresh` | `src/slic3r/GUI/Tab.hpp`, `src/slic3r/GUI/Tab.cpp`, `src/slic3r/GUI/ParamsPanel.cpp` | Per-page `wxPanel` containers for the global Process tab (hide/show one panel instead of hiding/showing every group's controls); skip `activate_selected_page()`/`reload_config()` when `Page::m_applied_version == Tab::m_settings_version`; no `Freeze()/Thaw()` on cached switches; idle prebuild of inactive cached pages; sub-phase timing logs. | Workflow: squash of diagnostic/perf commits into this single commit; no upstream conflict points touched beyond previous cache helpers. | Measured with MCP on fresh datadir (`ORCA_PROFILE_TAB_SWITCH=1`): before ~100–580 ms handler; after warm switch handler **1.8–12.5 ms** (advanced mode) / **1.7–5.5 ms** (simple), MCP click roundtrip 11–41 ms; first visit per page 30–60 ms (one-time toggle/reload), cold build eliminated by idle prebuild. Verified: edited value persists across switches, preset switch refreshes cached pages, simple/advanced mode switch, Global↔Objects toggle, rapid clicking ends on selected page, screenshots show correct layout/scrollbar. |
| 2026-12-26 | `18a0b76e7c` — `perf: make first page visits fast and coalesce sidebar wheel scrolling` | `src/slic3r/GUI/Tab.hpp`, `src/slic3r/GUI/Tab.cpp`, `src/slic3r/GUI/ParamsPanel.cpp`, `src/slic3r/GUI/MainFrame.hpp`, `src/slic3r/GUI/MainFrame.cpp` | Idle prebuild now prepares inactive cached pages (`prepare_cached_page` with `m_toggle_page`/`option_target_page`), `mark_settings_changed()` wakes `MainFrame::wake_idle_prebuild()` so edits/presets/modes re-prepare in idle, `update_mode()` marks the active cached page refreshed. `PageScrolledWindow` handles `wxEVT_MOUSEWHEEL` itself, accumulates wheel rotation and scrolls once per burst via a 1 ms timer instead of wx's per-line `Update()+ScrollWindow()` events; `ORCA_PROFILE_SCROLL=1` logs scroll cost. | Squash of the three follow-up perf commits into one; no upstream-conflict hotspots beyond the cache helpers. | Verified with MCP fresh datadir: first click on every page after launch **8–17 ms** click roundtrip (handler 2–7 ms, no toggle_options), after mode switch first clicks **9–25 ms** (handler 2–9 ms); scroll: 12 rapid notches coalesced into 9 `Scroll` calls, each **0.9–2.0 ms** (~12 ms total), logs `Settings scroll lines=… from=… to=… ms=…`. |
| 2026-12-27 | `6c2c8f844d`..`47eb15e558` — `perf: keep Global Process pages alive across Global-Objects switches`, `perf: trim cross-tab tree events...`, `perf: skip recursive sidebar freeze...`, `perf: skip recursive page view freeze/thaw...`, `perf: reuse object settings page panels...`, `perf: skip visibility work for hidden object tabs` | `src/slic3r/GUI/Tab.hpp`, `src/slic3r/GUI/Tab.cpp`, `src/slic3r/GUI/ParamsPanel.cpp`, `src/slic3r/GUI/GUI_ObjectList.cpp`, `src/slic3r/GUI/GUI_ObjectSettings.cpp`, `src/slic3r/GUI/Plater.cpp` | Global ↔ Objects pill optimization: keep Process and sidebar Object/Part/Layer/Plate page container panels alive across cross-tab switches (lazy build on visit for object pages, no clear_pages on outgoing); non-recursive, freeze-free `OnActivate` on MSW; remove `Sidebar` recursive Freeze/Thaw in `part_selection_changed` on MSW; guard `toggle_options`/`update_visibility` on `IsShown()` in `update_model_config`; suppress nested `-1` tree sel events and cross-tab `m_tabctrl->Update()`; panel visibility invariant independent of `win_process_page_cache` toggle (also fixes preference-OFF blank-panel latent bug); `ORCA_PROFILE_TAB_SWITCH` logs for cross-tab / `OnActivate` / `part_selection_changed` / `show_object_list` subphases. | Only `.cpp` files except `Tab.hpp` addition of `detach_cached_page_panels()`; preserve Section 5 triage invariants (no `Freeze` in MSW `OnActivate`, no `clear_pages` on `keep_outgoing_cache`, `clear_page` detaches all 5 tabs). | Verified on final commit `47eb15e558` via MCP: dark-mode user config copy (Voron 2.4, max 1934×1054, exact user `warning` log level, machine under concurrent user load) click roundtrip medians Global→Objects **150 → 69 ms** (min 39 ms), Objects→Global **274 → 57 ms** (min 32 ms); light fresh datadir **129 → 28 ms** and **211 → 18 ms**; heavy Objects `Quality` page G→O **115 → 47 ms**, O→G **405 → 93 ms** (C++ handler itself ~20–35 ms, remainder is first full-page repaint + MCP roundtrip). Regression suites all passed: global/object value persistence, inner tab switches after roundtrips, Simple/Advanced mode switches, preset switch while on Objects (unsaved-changes dialog `preset_changes` handled), 6 rapid pill clicks, multi-object selection + heavy pages, and live `win_process_page_cache` false→true toggling with screenshots checked for layout/overlap. |
| 2026-12-25 | CI: `ci: rewrite baked-in dependency prefix...` (`69a3a3b4e2`), `ci: add temporary clang-cl + Ninja + ccache probe` (`5f9151c254`), then switch to clang-cl + Ninja + ccache + cached deps | `.github/workflows/fork_win_build.yml`, temporary `.github/workflows/fork_win_probe.yml` (deleted after probe passed), `FORK_MAINTENANCE.md` | First MSVC cloud build failed at link (`jpeg-static.lib`) because dep `.pc`/`.cmake`/`.h` files baked in the local `D:/8G_Project/OrcaSlicer/deps/build` prefix; rewrite prefix to runner path on extraction. Probe verified clang-cl + Ninja + ccache links the local MSVC v145 deps (`OrcaSlicerUpdater` + `libslic3r` built in 22m50s), and saved both the `actions/cache` deps tree (`win-deps-v145-v1`) and ccache (`ccache-windows-x64-clang-*`). Main workflow now uses `build_win.bat -s -l -x --cache ccache --no-gettext -j 4 -i`, restores deps cache, restores/saves ccache, and queues pushes (`cancel-in-progress: false`). | Workflow-only; no C++ change. | Probe succeeded 2026-12-25; first clang-cl + ccache full build queued after the in-progress MSVC build. |

---

## 7. Build on This Windows Machine and Verify

### Toolchain & environment (verified 2026-12-25)
- **Visual Studio Build Tools 2026** (`D:\Program Files (x86)\Microsoft Visual Studio\18\BuildTools`, generator `Visual Studio 18 2026` auto-detected by `vswhere`).
- **CMake 4.5.2** at `D:\BuildTools\CMake\bin\cmake.exe` (first on PATH). `build_win.bat` sets `CMAKE_POLICY_VERSION_MINIMUM=3.5` itself.
- **Strawberry Perl (required for `dep_OpenSSL`!)**: installed portable at `D:\BuildTools\StrawberryPerl` (`perl.exe` at `D:\BuildTools\StrawberryPerl\perl\bin\perl.exe`). It is **not** on global PATH — prepend its `perl\bin` (and `perl\site\bin`) to `$env:PATH` for build sessions, or OpenSSL's configure step fails with `MSB8066` and `no such file or directory`.
- **Proxy:** `HTTP_PROXY`/`HTTPS_PROXY` = `http://127.0.0.1:2080` and git `http.proxy` set globally. `wxWidgets` dep clones via git — proxy works.
- **Build locations (all on D:):** deps build in `D:\8G_Project\OrcaSlicer\deps\build` (prefix `deps\build\OrcaSlicer_dep\usr\local`), downloads cached in `deps\DL_CACHE`, slicer build in `D:\8G_Project\OrcaSlicer\build`. `core.longpaths=true` set in this repo's git config.
- **Shell safety rule for agents:** `cmd /c ...` is **blocked** by this environment's Shell tool. Run `build_win.bat` directly in PowerShell via `& .\build_win.bat ...` (PowerShell executes batch files natively).

### Cloud builds on GitHub Actions (preferred for full builds — keeps user's PC free)

The user does **not** want long local compilations hogging their PC. Full Release builds run on GitHub Actions on `LeHungryBoi/OrcaSlicer`:

- **Workflow:** `.github/workflows/fork_win_build.yml` — runs automatically on pushes to `win-ui-perf` touching `src/`, `resources/`, `localization/`, `CMakeLists.txt`, `version.inc`, or the workflow itself (or manually via `workflow_dispatch`).
- **Toolchain (matches upstream's shipping Windows build):** `clang-cl` + `Ninja Multi-Config` via `build_win.bat -s -l -x --cache ccache --no-gettext ... -j 4 -i` on `windows-2025-vs2026`, PCH off, staged portable folder at `build/OrcaSlicer/`. `-i` runs `cmake --build --target install`, which stages to `build/OrcaSlicer` (`CMAKE_INSTALL_PREFIX` defaults there).
- **Prebuilt deps cache:** local deps were uploaded as release asset `OrcaSlicer_dep_v145.zip` (~242 MB) on tag `win-deps-cache-v1` (built locally with MSVC v145; clang-cl links them fine — verified by the probe workflow on 2026-12-25, which built `OrcaSlicerUpdater` + `libslic3r`). The workflow restores the extracted tree via `actions/cache@v6` key `win-deps-v145-v1` (path `deps/build/OrcaSlicer_dep`); only on a cache miss does it download the zip, extract, and rewrite the baked-in `D:/8G_Project/OrcaSlicer/deps/build` prefix in dep `.pc`/`.cmake`/`.h` files to the runner's deps path. **If `deps/` or the compiler toolset major family changes, rebuild local deps, re-upload the asset and bump the cache key (`win-deps-v145-v1` → next version).**
- **Compiler cache:** upstream-style ccache. `hendrikmuhs/ccache-action` installs ccache; `.ccache` is restored/saved with `actions/cache` under leg `ccache-windows-x64-clang-<run_id>-<attempt>` with restore prefix `ccache-windows-x64-clang-`, max 3G, `CCACHE_SLOPPINESS=pch_defines,time_macros,include_file_mtime,include_file_ctime`, `CCACHE_DEPEND=1`, older entries dropped after a successful save. Failed/cancelled builds still save what they compiled.
- **Where to get the built app:** rolling release on fork: `https://github.com/LeHungryBoi/OrcaSlicer/releases/tag/win-ui-perf-latest` (`OrcaSlicer_Windows_x64_win-ui-perf.zip`, overwritten each successful run) and Actions run artifact `OrcaSlicer_Windows_x64_win-ui-perf` (14-day retention). Extract anywhere and run `orca-slicer.exe` (uses own settings unless `--datadir` given — or use `tools/mcp/orca_mcp.py` for isolated runs).
- `main` stays clean so the workflow uses a `push` trigger on `win-ui-perf` (workflow_dispatch requires file on default branch for API listing, so trigger via `gh run rerun` or push to `win-ui-perf`).

### Local build commands (PowerShell from `D:\8G_Project\OrcaSlicer`)

```powershell
# Prepend Strawberry Perl (process-local PATH, does not modify user env):
$env:PATH = "D:\BuildTools\StrawberryPerl\perl\bin;D:\BuildTools\StrawberryPerl\perl\site\bin;" + $env:PATH

# Full deps + slicer + unit tests (Release, /MD deps shared with RelWithDebInfo):
& .\build_win.bat -d -s --config release --tests -j 16

# Slicer-only incremental rebuild after editing C++ (deps already built):
# WARNING on this 24 GB RAM machine (36 GB commit limit): build_win.bat with MSBuild passes
# NO -m count to MSBuild, so /m launches ~16 projects in parallel EACH with CL_MPCount cl.exe
# processes. That spawns ~250 cl.exe instances and fails with C3859 / C1076 (PCH virtual memory).
# Cap MSBuild project parallelism (-m:2) AND per-project cl.exe count (CL_MPCount=4):
$env:CL_MPCount = '4'
& D:\BuildTools\CMake\bin\cmake.exe --build build --config Release --target ALL_BUILD --parallel 2
$env:CL_MPCount = $null

# Stage a self-contained runnable folder (NO NSIS needed — runs cmake --install only):
& .\build_win.bat -s --config release -i -j 16
```

- **No installer and no debugger for now (user preference 2026-12-25):** Do **not** use `--installer` (NSIS not installed by choice) and do not install a debugger just yet. Run straight out of the build folder.
- Without `-i`, binary is `build\src\Release\orca-slicer.exe`. With `-i`, staged standalone folder is `build\OrcaSlicer\` (`orca-slicer.exe` inside). Keep big artifacts on D: (tools in `D:\BuildTools` or `D:\IDE`).
- Leave `ORCA_RELEASE_BUILD` unset for local builds.
- Unit tests: build with `--tests` (adds `-DBUILD_TESTS=ON`) then run:
  `ctest --test-dir build -C Release --output-on-failure` (or specific test exe filter). `test_settings_page_switch.cpp` is in `slic3rutils_tests` (build target `slic3rutils_tests`, run `ctest --test-dir build -C Release -R slic3rutils --output-on-failure` or run `slic3rutils_tests.exe "[SettingsPageSwitch]"` directly).
- Run `scripts\run_clang_tidy.ps1` on changed C++ lines if available before pushing big PRs.

### Isolated runs (do not overwrite user's daily OrcaSlicer or settings)

- Running `orca-slicer.exe` normally **shares `OrcaSlicer.conf` and presets with installed official OrcaSlicer**. Do not replace official `Program Files` install with experimental builds without a backup.
- Use the built-in MCP harness (`python tools\mcp\orca_mcp.py launch --bin ...`) — auto-finds `build\src\Release\orca-slicer.exe`, creates a fresh temporary config dir with setup wizard skipped and gives it its own WebView2 profile on Windows. Commands: `launch`, `call TOOL '<json>' [--wait]`, `widgets`, `screenshot OUT`, `stop` (see `tools/mcp/README.md` and `docs/HLSD/mcp-tools.md`).
- For manual timing runs: set `$env:ORCA_PROFILE_TAB_SWITCH = '1'` before launching the exe, switch through Quality → Strength → Speed → Support → Multimaterial → Others in a loop (10+ warm cycles), then quit and inspect log lines `Settings page switch ...` (and `Settings cross-tab switch`, `Settings mode toggle handler`, `part_selection_changed` / `OnActivate detail` lines for Global↔Objects). Set `$env:ORCA_PROFILE_SCROLL = '1'` to log `Settings scroll lines=… from=… to=… ms=…` for wheel scrolling.

### Verification checklist (sidebar specific)

1. **Tab-switch timing:** With `win_process_page_cache=true`, the idle prebuild prepares every cached page in the background (after the 500 ms idle quiet period), so the first click on each page is also a fast skip-refresh switch (handler ~2–9 ms, MCP roundtrip ~8–25 ms); if a page is clicked before idle finishes it builds synchronously once. Warm switches Quality ↔ Strength ↔ Speed ↔ Support ↔ Others are ~2–12 ms handler. Compare ON vs OFF in the same binary via Preferences → General → Settings sidebar checkbox (or `AppConfig` key) + `ORCA_PROFILE_TAB_SWITCH=1` logs (sub-phase lines show whether `toggle_options`/`reload_config` ran). Target: warm switch cut by ≥50% and no visual glitches.
2. **Cached page correctness on revisit:** visit every Process page (Quality/Strength/Speed/Support/Multimaterial/Others), switch away and back, check:
   - **Single-row / custom groups are visible** (e.g. Speed → speed definition / `support_style` / `brim_type` dropdowns show correct labels like `Default (Grid)` or `Grid` — the classic bug from reloading config before `toggle_options`).
   - Changed values on page A, switching to B and back shows saved value; editing a field on A then preset-switching updates cached pages' displayed values on revisit.
   - Simple / Advanced / Expert mode switch hides/shows correct options on cached pages; hidden options stay hidden.
   - Cross-tab dependencies (e.g. `wall_loops = 0` disables related controls; Support on/off toggles dependent fields) reflected when revisiting a cached page.
   - Dark mode toggle / Windows dark-mode setting and DPI change (move window between monitors with different scaling or change scaling) keep cached pages styled/sized correctly.
3. **Outer tab switches:** switch Process ↔ Filament ↔ Printer ↔ Object/Part/Plate tabs repeatedly, also Global ↔ Objects mode toggle (`ParamsPanel` `set_active_tab` / `OnToggled`), and opening preset dialogs (`Compare presets`, publish dialog). No crash, no leftover overlapping controls from TabPrint on Filament pages, and returning to Process restores the last inner page (`m_last_select_item`) cleanly.
4. **Rapid clicking:** click rapidly across Quality → Speed → Strength → Quality while building; ensure no blank page, no stuck `Freeze()` (UI never stops repainting), and final displayed page matches selected tree item (`SettingsPageSwitch` contract).
5. **Scrolling:** wheel-scroll through Quality/Strength/Speed parameter lists over text fields, ComboBoxes, sliders and multiline G-code boxes (multiline wheel forwarding from #4218 still works — scrolling over a focused multiline G-code box should not trap wheel unexpectedly). Compare `Use double-buffering in the settings list` off (default) vs on (after restart): check scroll smoothness and absence of flicker. Test scrollbar thumb drag and Tab-key focus scrolling (`ShouldScrollToChildOnFocus`).
6. **Preset dropdowns:** switch printer presets and filament presets from the sidebar top comboboxes (including a 30+ filament preset list) — note timings and check filament colors/types/print presets stay consistent; verify `OrcaSlicer.conf` save behavior doesn't stall UI.
7. **Automated tests & static checks:** run `slic3rutils_tests` (`[SettingsPageSwitch]` cases) and `ctest --test-dir build -C Release --output-on-failure` (or affected suites). Run `scripts\run_clang_tidy.ps1` on changed C++ lines.

---

## 8. Retiring Our Patch If Upstream Ships Page Caching

1. Watch upstream PR **#18133** (page reuse) and **#18264** (`SettingsPageSwitch`) plus `Tab.cpp` commits on each merge.
2. If upstream merges official page caching or a control pool that passes Section 7's correctness + timing checklist on clean `main`:
   - Remove our page-cache path (`can_reuse_process_pages`, detach/attach helpers, `clear_group_shells` custom branch in `clear_pages`, `ParamsPanel` cache guards) or turn `win_process_page_cache` default off, and keep our `SettingsPageSwitch` only if upstream didn't merge #18264.
   - Keep our scroll double-buffer preference toggle only if users still prefer non-double-buffered scrolling over upstream's choice.
   - Record the retirement in Section 6 with upstream PR/commit SHA and measured timings.
