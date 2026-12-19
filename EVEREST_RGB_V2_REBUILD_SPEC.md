# Everest RGB Studio v2 — Rebuild Specification

**Audience:** coding agent. **Owner:** Muhammad Abdullah.
**Companion document:** `ARCHITECTURE.md` (current behaviour, wire protocol, invariants). Read it fully before anything else.

This file says **what to change and build**. If it conflicts with `ARCHITECTURE.md` about *hardware behaviour* (packets, timing, ordering, coercion), `ARCHITECTURE.md` and the current working tree win.

Work in the phases below, in order. Every phase ends with a **gate**: stop, report evidence (test output, numbers, screenshots), and wait for the owner before continuing past Gate 0, Gate 4 and the final cutover.

---

## 1. Goals and non-goals

**Goals**

1. **Faster**: quicker startup, lower UI latency, near-zero idle CPU, no wasted rendering.
2. **More optimized**: smarter use of the keyboard's slow USB/firmware path (see §3), smaller memory footprint, one fast binary.
3. **Crazy-beautiful**: a striking, glow-heavy UI and a new, curated preset pack (§6).
4. **Safe**: zero regression in hardware behaviour, full rollback path (§2).

**Non-goals (v2.0)**

- No support for other keyboards.
- No telemetry, analytics or runtime network access. Fonts and assets are bundled.
- No hardware-reactive lighting via key capture (evdev). The firmware's own Reactive effect stays; the dead software `reactive` effect is removed.
- No changes to file names, JSON field names or directories (drop-in compatibility, see §4.4).

---

## 2. Phase 0 — Safety net (MANDATORY, before touching any code)

Goal: the current working app can always be restored from GitHub **and** from the local machine. `ARCHITECTURE.md` notes that the working tree contains uncommitted protocol/preset coercion changes and is the source of truth, so the snapshot must include them.

Assumed repo path (confirm it): `~/3-Projects/04-Python-Tools/everest-rgb-studio`.

### 2.1 Inspect

```bash
cd ~/3-Projects/04-Python-Tools/everest-rgb-studio
ORIG=$(git branch --show-current); echo "current branch: $ORIG"
git status --short
git remote -v
grep -nE "venv|__pycache__|\.log" .gitignore   # .venv, caches and logs MUST be ignored
```

If `.venv`, `__pycache__` or logs are not ignored, fix `.gitignore` first. Do not commit a virtualenv or any secrets.

### 2.2 Snapshot to a GitHub branch with tags

```bash
# Tag the last real commit, exactly as it exists today
git tag -a v1-last-commit -m "Last commit before working-tree snapshot"

# Snapshot the working tree (uncommitted changes carry over to the new branch)
git switch -c backup/python-v1-final
git add -A
git status --short            # review the list before committing
git commit -m "Snapshot: Python/PySide6 v1 working tree before Rust rewrite"
git tag -a v1-python-final -m "Final working Python v1 (includes coercion changes)"

# Push branch and tags
git push -u origin backup/python-v1-final
git push origin v1-last-commit v1-python-final
```

If there is nothing to commit, skip the commit and tag the current HEAD as `v1-python-final`.

### 2.3 Local copies (after the commit, so they include it)

```bash
STAMP=$(date +%F)
mkdir -p ~/Backups
cp -a ~/3-Projects/04-Python-Tools/everest-rgb-studio ~/Backups/everest-rgb-studio-v1-$STAMP
git -C ~/3-Projects/04-Python-Tools/everest-rgb-studio bundle create ~/Backups/everest-rgb-studio-v1-$STAMP.bundle --all
cp -a ~/.local/share/everest-rgb-studio ~/Backups/everest-rgb-studio-userdata-$STAMP   # presets, last_state, logs
cp -a ~/.config/everest-rgb-studio      ~/Backups/everest-rgb-studio-config-$STAMP     # settings.json
```

Notes:

- **Copy, never move** the original repo. The launcher `~/.local/bin/everest-rgb-gui` points into the repo's `.venv`; moving it breaks the symlink and the generated shebang.
- The `cp -a` copy is a source backup. Its `.venv` has path-bound shebangs, so recreate the venv if you ever run it from there.
- The user-data copy protects the owner's own presets.

### 2.4 Verify (Gate 0)

```bash
git ls-remote --heads --tags origin | grep -E "backup/python-v1-final|v1-python-final|v1-last-commit"
git bundle verify ~/Backups/everest-rgb-studio-v1-$STAMP.bundle
git -C ~/Backups/everest-rgb-studio-v1-$STAMP log --oneline -1
.venv/bin/python -m pytest -q   # tests must pass on the snapshot; report the result
```

**Gate 0 report must contain:** the GitHub URLs of the branch and both tags, the backup folder paths, and the pytest result. Then create the working branch and proceed:

```bash
git switch -c rewrite/v2     # branched from backup/python-v1-final
```

### 2.5 Rollback recipes (put these in `docs/ROLLBACK.md`)

| Need | Command |
|---|---|
| Go back to the Python app in place | `git switch backup/python-v1-final` (or `git checkout v1-python-final`) |
| Fresh clone of the backup | `git clone ~/Backups/everest-rgb-studio-v1-<date>.bundle everest-rgb-v1` |
| Restore user presets/settings | copy the `userdata` / `config` backup folders back to `~/.local/share/...` and `~/.config/...` |
| Jump to any rewrite milestone | `git checkout v2-phaseN-ok` |

**Dev rules that keep rollback cheap**

- Leave the installed v1 launcher (`~/.local/bin/everest-rgb-gui`) untouched until the owner accepts v2.
- Install v2 under a different binary name during development, e.g. `everest-rgb-v2`.
- v2 must never rewrite existing user files in a form v1 cannot read (§4.4). v2 may add optional keys; v1 ignores unknown keys.
- Tag and push `v2-phase1-ok … v2-phase6-ok` as each gate passes.
- Never force-push, never `git reset --hard` or `git clean` on any branch holding backups, never delete `backup/*` or `v1-*` refs.

---

## 3. Performance analysis (read before designing)

**The bottleneck is the keyboard firmware, not the CPU or USB.** Writes are write-only HID feature reports with firmware-mandated pacing (`ARCHITECTURE.md` §1 rule 3, §10).

Cost of one full per-key frame (used by every software animation):

`0x16` + `0x1A` + `0x34` + 8 × `0x35` + `0x36` + `0x1A` = **13 exchanges**.

| Pacing | Minimum frame time | Max wire rate |
|---|---|---|
| 20 ms per exchange (current default) | ≥ 260 ms | ≈ 3.8 fps |
| 10 ms (documented as "measured sufficient") | ≥ 130 ms | ≈ 7.7 fps |

Echo-read latency comes on top. The v1 default `frame_rate = 25` is therefore far above what the wire can carry. Anything rendered beyond the wire rate is wasted CPU, and animations must be designed for **low wire fps** (a few frames per second). Smooth motion should come from firmware-native effects, which cost no bandwidth.

### 3.1 Optimizations (priority order)

| # | Optimization | Expected gain | Status |
|---|---|---|---|
| 1 | **Pull-based frame pacing**: the HID worker requests the next frame when it is idle; the engine renders only then. No push queue, no wasted renders. | Large CPU saving; accurate fps | Safe — implement |
| 2 | **Time-based animation** (use wall-clock `t`, not frame counts). Animations look right at any wire rate. | Visual correctness | Safe — implement |
| 3 | **Event-driven UI**: remove the 40 ms preview and 500 ms status polling timers; push events through channels; render the preview only when state changes or the window is visible/focused. | Idle CPU ≈ 0 | Safe — implement |
| 4 | **Non-blocking apply with optimistic preview**: the UI updates instantly; the 800 ms effect-switch settle runs on the worker and shows a "switching" state. Replace the fixed 160 ms slider debounce with leading + trailing ~50 ms coalescing. | Snappier controls | Safe — implement |
| 5 | **Lazy startup**: show the window first, connect and restore state in the background. | Faster cold start | Safe — implement |
| 6 | **Configurable timing constants** (`reset_settle`, `inter_packet_delay`, `effect_switch_settle`) plus a calibration tool (see Phase 1). Defaults stay at 200 / 20 / 800 ms. | Lets us find real limits | Safe — implement |
| 7 | **Skip the `0x16`/`0x1A` preamble on streaming frames** after the first full sequence (saves 3 of 13 exchanges, about 23%). | Higher fps | **HYPOTHESIS** — unverified; experimental flag only |
| 8 | **Delta frames**: send only the `0x35` packets whose 14 entries changed. | Large fps gain for sparse changes | **HYPOTHESIS** — firmware may not accept partial maps; experimental flag only |
| 9 | Release profile: `lto = "fat"`, `codegen-units = 1`, `opt-level = 3`, `strip = true`, `panic = "abort"` (core/CLI). | Smaller, faster binary | Safe — implement |

Items 7 and 8 must be proven on the real keyboard with the pattern test (a known checkerboard the owner confirms visually, since the device cannot be read back) before they become defaults. Include the result in `docs/PERF_NOTES.md`. If a hypothesis fails, document it and keep the full sequence.

### 3.2 Targets (measure on v1 first, then v2, same machine)

| Metric | Target |
|---|---|
| Cold start to visible window | < 500 ms |
| Idle CPU, static effect, window open | ≤ 1 % |
| Idle CPU, minimized | ≈ 0 % |
| UI input → first HID byte (excluding firmware settle) | < 30 ms |
| UI preview animation | 60 fps, independent of wire rate |
| Memory (RSS) idle | reported, no worse than v1 + 50 MB |

If a target is missed, explain why and what was tried. Do not hide it.

---

## 4. Architecture (v2)

### 4.1 Stack decision

- **Core: Rust**, as in `ARCHITECTURE.md` §11 (crate layout, enums with serde names matching existing JSON, `hidapi`, `thiserror`, `tracing`, `clap`).
- **GUI: Tauri 2 + React + TypeScript** with Canvas 2D / WebGL for the keyboard. Rationale: the glow/blur/gradient aesthetic in §5 is far easier on the web stack, and the owner already works in React/TypeScript.
- **Risk to check early:** WebKitGTK performance on Wayland/Hyprland (known quirks with DMA-BUF rendering on some GPUs). The Phase 4 spike must hit the §3.2 targets on the owner's machine. If it cannot, fall back to a native Rust toolkit (Slint or egui/wgpu) reusing the same `everest-core`. The core must therefore stay free of GUI dependencies.
- The owner can veto this stack choice before Phase 4. Ask once.

### 4.2 Workspace layout

```text
everest-rgb-studio/
  crates/
    everest-core/     protocol, led_map, layout, state, preset, config, effects, engine, service, hid
    everest-cli/      clap commands mirroring cli.py
  app/                Tauri 2 shell + React/TS frontend
  tools/ or xtask/    gen-presets, render-presets (headless contact sheet), hid-bench, golden-dump
  packaging/          udev rule, .desktop, icon, PKGBUILD
  docs/               PROTOCOL.md, PERF_NOTES.md, ROLLBACK.md
  legacy-python/      v1 sources kept on the rewrite branch for porting reference; removed at cutover
```

### 4.3 Core ↔ UI contract

- The UI never builds packets. It sends `LightingState` patches and gets events (same rule as v1).
- Commands: `get_state`, `update_state(patch)`, `paint_keys`, `fill_keys`, `fill_side`, `paint_side_leds`, `undo`, `redo`, preset list/load/save/duplicate/delete/rename/import/export, `get_settings`, `save_settings`.
- Events: `state_changed`, `status_changed`, `message(level, text)`, `presets_changed`.
- **Preview frames** go over a Tauri channel as a packed binary payload: 108 LEDs × 3 bytes (64 keys + 44 side), throttled to the UI refresh rate.
- Threading rules from `ARCHITECTURE.md` §10 stay exactly as written: one hardware worker thread owns the controller, all sleeps stay on it, state jobs are coalesced, only the newest frame is pushed, frames are skipped while a state apply is pending.

### 4.4 Compatibility (non-negotiable)

- Same paths: `~/.config/everest-rgb-studio/settings.json`, `~/.local/share/everest-rgb-studio/{last_state.json,presets/,logs/}`.
- Read every existing user and built-in preset, including legacy `effect: "custom"`, named-key or list key maps, and old illegal direction/colour combinations (coerce, never fail).
- Reject preset `schema` greater than the supported version. Keep schema v1.
- Atomic writes (tmp + rename) for settings, state and presets. Corrupt files are skipped with a warning.
- Add env overrides `EVEREST_RGB_CONFIG_DIR` and `EVEREST_RGB_DATA_DIR` so development and tests never touch the owner's real data.

### 4.5 Known v1 quirks: fix, do not port

| Quirk (see `ARCHITECTURE.md` §10) | v2 behaviour |
|---|---|
| `_retry_custom_map` catches the wrong error type, so retry is dead | Typed error enums; transient errors retry with backoff at the right layer |
| `_snapshot_message` is a class attribute | Plain per-instance state |
| `launch_on_startup` not wired | Implement an XDG autostart entry; document the Hyprland `exec-once` alternative; verify it actually launches on the owner's session |
| Side-ring selection is view-only | Allow painting individual side LEDs (44) |
| Reset bypasses `update()` | All mutations go through one state path (undo-aware) |
| Matrix effect keeps module-level mutable state | Each effect owns its state and seeded RNG |
| Software `reactive` never receives key presses | Remove it from the software list. Hardware Reactive stays |

### 4.6 Protocol rules that must survive (summary; the full list is in `ARCHITECTURE.md` §3.3–3.6 and §10)

Lazy `0x03` handshake + 200 ms; 20 ms pacing; 800 ms settle only when the effect changes; custom map ordering (`0x16` Custom, no `0x17`, `0x1A`, `0x34`, `0x35`×N, `0x36`, `0x1A`); 14 entries per packet padded by duplicating the last entry; coercion before the wire (Wave linear only; Tornado spin only, Single/Rainbow only); brightness/speed quantized to 25 steps; RGB clamped; hidraw path re-enumerated fresh; one HID thread.

**Safety rule:** use only the command codes listed in `ARCHITECTURE.md` §3.3. Never probe or send unknown opcodes to the real keyboard.

---

## 5. UI / UX design

Concept: **"Obsidian Neon"** — a near-black stage where the keyboard is the hero and everything else glows from its colours.

### 5.1 Design tokens

| Token | Value |
|---|---|
| Background | `#07080C` with a faint radial vignette |
| Glass panels | `rgba(255,255,255,0.05)` fill, `backdrop-filter: blur(24px)`, `1px` border `rgba(255,255,255,0.08)`, radius 16 px |
| Text / dim text | `#E8ECF4` / `#8B93A7` |
| Danger / success | `#FF4D5E` / `#3DDC84` |
| **Dynamic accent** | Computed live from the keyboard's dominant colour; the UI chrome (focus rings, active nav, slider fills) tints to match |
| Fonts | Inter (UI) + JetBrains Mono (values); bundled locally |
| Motion | 150–250 ms ease-out; honour `prefers-reduced-motion`; pause all decorative animation when the window is unfocused or minimized |

### 5.2 Keyboard hero (P0)

- Large custom-drawn board with **emissive keys**: radial core + additive bloom, soft shadow under each key, a lit side ring of 44 LEDs, subtle floor reflection.
- Full parity with v1 interactions: select/paint modes, click, Ctrl-toggle, Shift range, rubber-band, drag-paint (each key once per gesture), double-click selects a row, right-click menu (select all, clear, select row 1–5, fill selection), side-ring click.
- Keep v1 shortcuts: Ctrl+Z, Ctrl+Shift+Z / Ctrl+Y, Ctrl+A, Esc, Ctrl+S, Ctrl+1..4, Ctrl+B.
- Disconnected state dims keys to 35 % with a clear "Not connected" overlay.

### 5.3 Screens

- **Lighting**: mode/effect, primary and secondary colour, colour mode, brightness/speed, direction. Show only legal direction and colour-mode choices per hardware effect (from the core's `legal_*` functions). Show the quantization hint ("Brightness 62 % → hardware step 50 %").
- **Effects**: software effect designer with live preview.
- **Presets (redesigned)**: a gallery of **live preview cards** rendered by the same engine in tiny canvases (animate on hover only). Search, tags (Static / Animated / Hardware), favourites, a "hide" toggle for built-ins the owner dislikes, and Save/Duplicate/Rename/Delete/Import/Export as in v1 (built-ins cannot be deleted).
- **Settings**: connection, behaviour, performance (frame cap, timing constants under "Advanced"), colour calibration (§6.3).

### 5.4 Paint tools (P1)

Multi-stop gradient brush (with angle), fill row/column, mirror left↔right, eyedropper, quick zone selectors (WASD, modifiers, number row, bottom row), per-LED side-ring paint.

### 5.5 Extras

| Priority | Feature |
|---|---|
| P1 | System tray with quick preset switch and brightness; minimize to tray |
| P1 | Autostart (fix from §4.5) |
| P2 | Command palette (Ctrl+K) to apply presets |
| P2 | Optional **Omarchy theme sync**: pick the preset whose palette matches the active Omarchy theme (verify where the active theme lives on the owner's system before building) |
| P2 | Preset pack import/export as a single zip |
| P2 | CLI examples for Hyprland keybinds, e.g. `everest-rgb preset load "Synthwave Sunset"` |

---

## 6. Preset pack v2

### 6.1 Process

1. Run the existing `tools/render_presets.py` to produce a contact sheet of all 27 current built-ins (name under each).
2. Put the list in `presets/KEEP.md` as a checklist. **The owner ticks the keepers** (he likes only a few). Build the rest of the pack while waiting; do not block on this.
3. Keepers are carried over **byte-for-byte**. Non-keepers are removed from the built-in set only. Never delete or alter user presets.
4. Add the new presets below via a deterministic generator (`xtask gen-presets`, seeded RNG) that writes schema v1 JSON into `presets/builtin/`.

### 6.2 Colour-science rules for the generator

- Interpolate gradients in **OKLab / OKLCH**, not sRGB or HSV. This avoids muddy midpoints and uneven brightness.
- RGB LEDs wash out toward pastel. Keep saturation high, avoid near-white pastels as primaries, and tune final RGB values on the real keyboard (generator constants, reviewed with the owner).
- Dark ends of gradients should stay visibly dim (≈ 6–10 % floor) on presets meant for daily use so key legends remain readable. Pure black is for "Stealth" style presets only.
- The 44-LED side ring is its own 1-D gradient channel. Each preset defines a ring treatment (mirror, complement, or contrast accent).
- Firmware quantizes brightness to 5 steps (0/25/50/75/100 %). Bake intensity into the colours, not into per-frame brightness.
- Hardware effects must respect coercion: Wave = linear directions only; Tornado = spin directions, Single or Rainbow only.

**Layout primitives for the generator:** `vertical(stops)`, `horizontal(stops)`, `diagonal(angle, stops)`, `radial(cx, cy, stops)`, `rows([colors])`, `sparkle(base, accents[(color, density)], seed)`, `zones(map)`, `noise_flow(palette, scale, speed)`.

**Zone map** (themes): letters + punctuation → *primary*; number row → *secondary*; modifiers (Tab, Caps, Shift, Ctrl, Alt, Win/Fn, Backspace, Enter, Esc) → *tertiary*; space bar and bottom-row keys → *quaternary*; ring = primary → secondary.

### 6.3 Optional colour calibration (P1)

A wire-stage setting (not saved inside presets): gamma 1.0–2.4 and per-channel R/G/B gain, default neutral. Lets the owner tune how colours look on this keyboard without editing presets.

### 6.4 New presets (≈ 34)

**A. Static per-key art** — sent once, zero ongoing bandwidth. These carry the visual weight.

| # | Name | Layout | Palette / notes |
|---|---|---|---|
| 1 | Synthwave Sunset | vertical | `#FF2E97 → #FF6A3D → #7A1CFF → #1B0B5E`; ring `#00E5FF → #FF2E97` |
| 2 | Aurora Borealis | diagonal 35° | `#00FFA3 → #00B8D9 → #7B2FFF → #FF3DCB`; ring mirrors keys |
| 3 | Tokyo Neon Rain | sparkle | base `#0A0F2C`; 14 % `#00E5FF`, 10 % `#FF2BD6`, 6 % `#FFE066`; ring `#3B82F6` |
| 4 | Deep Abyss | vertical + sparse bioluminescence | `#00131F → #003B5C → #00C2D1`; sparks `#7DFFEE`; ring `#0077B6` |
| 5 | Magma Core | radial from bottom centre | `#FFF3B0 → #FF9F1C → #E63946 → #3A0505`; ring `#E63946 → #FF9F1C` |
| 6 | Glacier | horizontal | `#E0FBFF → #7DD3FC → #2563EB → #1E1B4B` |
| 7 | Sakura Night | horizontal | `#1A0B1F → #FF8FB1`; accents `#FFC8DD` |
| 8 | Cyberpunk Split | split | left `#FFE600`, right `#00F0FF`, divider column `#FF003C`; ring alternating |
| 9 | Vaporwave Grid | rows | `#FF71CE / #01CDFE / #B967FF / #05FFA1 / #FFFB96` |
| 10 | Emerald & Gold | radial from centre | `#FFD166 → #06D6A0 → #073B3A`; ring `#FFD166` |
| 11 | Matrix Terminal | vertical | `#001A06 → #00FF41` |
| 12 | Stealth Ops | zones | everything off except WASD and modifiers at ~40 % `#FF1A1A` |
| 13 | Gamer Zones | zones | WASD `#FF2D2D`; neighbours (Q, E, Shift, Ctrl, Space, 1–4) `#FF8A00` dim; rest `#0B1020`; ring `#FF2D2D` |
| 14 | Code Focus | zones | letters `#1F2A44`; home row `#4CC9F0`; punctuation/brackets `#F72585`; modifiers `#FFD60A` |

**B. Editor-theme matches** (zone map from §6.2; the owner uses Omarchy, so these double as theme companions):

| # | Name | primary / secondary / tertiary / quaternary |
|---|---|---|
| 15 | Dracula | `#BD93F9` / `#FF79C6` / `#50FA7B` / `#8BE9FD` |
| 16 | Tokyo Night | `#7AA2F7` / `#BB9AF7` / `#7DCFFF` / `#E0AF68` |
| 17 | Catppuccin Mocha | `#CBA6F7` / `#F5C2E7` / `#94E2D5` / `#FAB387` |
| 18 | Gruvbox | `#FB4934` / `#FABD2F` / `#B8BB26` / `#FE8019` |
| 19 | Nord | `#88C0D0` / `#81A1C1` / `#5E81AC` / `#A3BE8C` |
| 20 | Rosé Pine | `#EBBCBA` / `#C4A7E7` / `#9CCFD8` / `#F6C177` |

**C. Animated software presets** — designed for a **low wire rate** (a few fps), time-based, slow, eased. No fast strobing.

| # | Name | Behaviour |
|---|---|---|
| 21 | Aurora Drift | 2D noise flow through the Aurora palette, period ≈ 20 s |
| 22 | Nebula | slow OKLab plasma: `#5B2A86`, `#FF3CAC`, `#1B1464` |
| 23 | Lava Lamp | slow metaballs using the Magma palette |
| 24 | Ocean Tide | layered sine bands, Deep Abyss body with Glacier crests |
| 25 | Starfield Twinkle | navy base, per-key random-phase eased twinkle, 2–4 s cycles, ice-white |
| 26 | Ember Glow | warm base with slow flicker and occasional sparks |
| 27 | Prism Sweep | diagonal hue sweep at constant OKLCH L/C, period ≈ 12 s |
| 28 | Heartbeat | double-pulse breathing in one hue, period ≈ 2.4 s |
| 29 | Neon Rain | slow falling vertical streaks over Tokyo Neon Rain base |
| 30 | Sunrise Cycle | ≈ 5-minute cycle night → sunrise → day; 1 frame per second is enough (very cheap) |

**D. Hardware-native presets** — smooth, zero bandwidth, legality enforced.

| # | Name | Effect |
|---|---|---|
| 31 | Neon Wave | Wave, Dual `#FF00E5` / `#00E5FF`, left→right, speed 50 |
| 32 | Midnight Wave | Wave, Dual `#4C1D95` / `#0EA5E9`, slow |
| 33 | Cyclone | Tornado, Rainbow, clockwise, speed 75 |
| 34 | Deep Breath | Breathing, Dual `#7C3AED` / `#06B6D4`, speed 25 |

### 6.5 Preset acceptance

- `gen-presets` is deterministic (same output every run) and every file round-trips through the v1 parser.
- Static presets: 64 key entries + 44 side entries; names unique; descriptions written.
- Animated presets run headless for 10 s in the engine without panics and without exceeding the frame budget.
- `render-presets` produces a contact-sheet PNG from the **same renderer** the app uses.
- Final look is judged by the owner on the real keyboard (Gate 5). Expect one or two tuning rounds on colours.

---

## 7. Phased plan and gates

| Phase | Work | Gate (evidence required) | Tag |
|---|---|---|---|
| **0** | Safety net (§2) | GitHub branch and tag URLs, local backup paths, pytest result | — |
| **1** | **Baseline**: run v1, record cold start, idle CPU, apply latency, RSS; run `tools/hid_bench` for real wire fps; build the calibration/pattern-test tool. Write `docs/PERF_BASELINE.md`. | Numbers in the doc | `v2-phase1-ok` |
| **2** | **Core port**: `everest-core` + CLI. Port tests first (`ARCHITECTURE.md` §11). Add a v1 **golden-dump** tool that writes packet bytes for a corpus of states, and require the Rust packets to be **byte-identical**. Mock-transport timing tests stay hardware-free. | All tests + golden fixtures green; CLI verified on the real keyboard: `detect`, `status`, `static`, `effect`, `color`, `side`, `preset load` | `v2-phase2-ok` |
| **3** | **Service/engine**: pull-based pacing, coalescing, reconnect + restore, event channels. | 10-minute animation soak on hardware with no dropped connection; unplug/replug recovery works; measured wire fps reported | `v2-phase3-ok` |
| **4** | **UI spike, then UI**: Tauri shell + keyboard hero first, measure against §3.2, then build the rest. | Spike numbers vs targets; owner confirms stack before the full UI | `v2-phase4-ok` |
| **5** | **Preset pack** (§6) + optional experiments from §3.1 items 7–8 (only with owner at the keyboard) | Contact sheet + owner visual sign-off | `v2-phase5-ok` |
| **6** | **Packaging**: udev rule, `.desktop`, icon, PKGBUILD, autostart; installs as `everest-rgb-v2` | Clean install and uninstall tested | `v2-phase6-ok` |
| **7** | **Cutover** (only on the owner's explicit approval): open a PR into the original branch, switch the launcher, keep all `v1-*` tags and `backup/*` branches forever. | Owner acceptance | `v2.0.0` |

Commit small and often. Each commit message says what changed and why.

---

## 8. Rules for the agent

1. Read `ARCHITECTURE.md` first; trust it over assumptions. Verify the repo state before acting.
2. Complete Phase 0 before any other change. Do not start Phase 1 until the owner has the Gate 0 report.
3. Do not touch real user data (`~/.local/share/everest-rgb-studio`, `~/.config/everest-rgb-studio`) in tests; use the env overrides.
4. No unproven packet sequences on the real keyboard without the `--experimental` flag and the owner present. No unknown opcodes, ever.
5. No new runtime network access, telemetry or analytics. Bundle fonts and assets.
6. Minimal dependencies; justify each new crate or npm package in the PR/commit message.
7. Do not invent hardware facts. Mark anything unverified as a hypothesis and test it.
8. Prefer the smallest safe change; do not refactor beyond what a phase requires.
9. Report at every gate with evidence, including failures and missed targets.
10. If something in this document looks wrong or conflicts with the hardware, stop and ask once with a concrete recommendation.

---

## 9. Final acceptance checklist

- [ ] Phase 0 backup exists on GitHub (branch + tags) and locally (copy + bundle + user-data copy), verified
- [ ] Hardware behaviour identical to v1 (golden packets, timing tests, real-keyboard check of every CLI command)
- [ ] Existing user presets and settings load unchanged; v1 can still read files v2 wrote
- [ ] Targets in §3.2 met or explained
- [ ] Keyboard hero and all interactions at parity with v1; new paint tools working
- [ ] Preset pack delivered, owner-approved on the real keyboard; keepers preserved byte-for-byte
- [ ] Known quirks in §4.5 fixed; software `reactive` removed
- [ ] Unplug/replug and permission-denied (udev hint) paths verified
- [ ] Packaging installs and uninstalls cleanly; v1 launcher untouched until cutover
- [ ] Docs written: `PROTOCOL.md` (updated), `PERF_BASELINE.md`, `PERF_NOTES.md`, `ROLLBACK.md`, README

## 10. Open decisions for the owner (agent: ask once, early)

1. Confirm **Rust core + Tauri/React GUI** (fallback: Slint or egui).
2. Tick the keepers in `presets/KEEP.md`.
3. Tray icon and minimize-to-tray: yes or no?
4. Omarchy theme sync: build it or skip?
