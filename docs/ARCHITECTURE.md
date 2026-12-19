# Everest RGB Studio — Architecture Reference

Reference for agents working on this repository, porting it, or rewriting it in Rust. Describes the current working tree (including uncommitted protocol/preset coercion changes).

## 1. Mental Model

Single-process Linux desktop controller for one keyboard: **MOUNTAIN Everest 60** (USB descriptor product `MOUNTAIN EVEREST 360`), VID `0x3282`, PID `0x0005` (ANSI) / `0x0006` (ISO). The keyboard's lighting protocol is **write-only**: no query commands, no input reports read. All commands are 65-byte HID feature reports paced with fixed firmware-mandated delays.

Dependency direction (strict):

```text
UI (PySide6)
  → AppController        state owner, undo, presets, apply pipeline
     ├── Effects Engine  background render thread for host-side animations
     ├── HardwareService background HID worker thread
     │     → Everest60      high-level keyboard API (timing + sequences)
     │        → HidTransport  raw feature I/O, pacing, handshake, retries
     │           → protocol   pure 65-byte packet builders/validators
     │           → detection  hidapi enumeration + device selection
     └── PresetStore / StateStore / Settings   JSON on disk
```

Three global rules:

1. **No raw HID packet is built outside `protocol.py`.** UI and service speak in `LightingState`.
2. **All HID I/O happens on one worker thread** (`HardwareService`), and software rendering on one other thread (`EffectEngine`). The GUI thread never calls hidapi.
3. **The firmware is slow and lossy, not the USB link.** Timing and packet ordering are part of correctness. Port those rules, not just the packet layout.

## 2. Directory Map

```
src/everest_rgb/
├── main.py                  GUI entrypoint (everest-rgb-gui)
├── cli.py                   CLI entrypoint (everest-rgb)
├── hardware/
│   ├── detection.py         hid enumerate + select lighting interface
│   ├── led_map.py           logical key position → firmware LED address, side LED range
│   ├── protocol.py          packet constants/builders/validation/coercion (pure)
│   ├── hid_device.py        HidTransport: feature report I/O, pacing, retries, errors
│   ├── everest60.py         Everest60: high-level controller, sequences, timing
│   └── service.py           HardwareService: worker thread, coalescing, reconnect
├── models/
│   ├── lighting.py          LightingState + color helpers + permissive serialization
│   ├── keyboard.py          key layout geometry, labels, side LED positions
│   └── preset.py            Preset model, atomic JSON file I/O
├── effects/
│   ├── base.py              RenderContext, Effect base, color math
│   ├── standard.py          9 software effects + registry
│   └── engine.py            EffectEngine render thread, frame dedup
├── presets/
│   ├── store.py             built-in + user preset storage, import/export
│   └── builtin/*.json       27 packaged presets
├── ui/
│   ├── app_controller.py    central QObject controller, undo/redo, apply, preview
│   ├── main_window.py       sidebar, toolbar, stack, timers, shortcuts
│   ├── keyboard_widget.py   custom-painted interactive keyboard + side ring
│   ├── lighting_panel.py    mode/effect/color/brightness/speed/direction/paint
│   ├── effects_panel.py     software effect designer
│   ├── presets_panel.py     save/load/duplicate/delete/import/export
│   ├── settings_panel.py    app behaviour settings
│   ├── color_picker.py      swatch/HEX/RGB/HSV picker
│   └── theme.py             dark palette + QSS stylesheet
└── utils/
    ├── config.py            Settings + StateStore (XDG JSON, atomic writes)
    └── logging.py           console + rotating file handlers, XDG dirs

tests/                       unit tests (no hardware required)
tools/                       builtin preset generator, preset renderer, HID bench, protocol compat
packaging/                   udev rule, .desktop entry, SVG icon, Arch PKGBUILD
docs/PROTOCOL.md             wire-level protocol reference
```

## 3. Hardware Layer

### 3.1 `detection.py` — finding the device

- Enumerates `hid.enumerate(0x3282, pid)` for both PIDs.
- Builds `DeviceInfo(path, vendor_id, product_id, interface, usage_page, usage, product, manufacturer, serial, release)`.
- Selection preference (`select_lighting_device`):
  1. keyboard usage page `0x01`, usage `0x06`, interface `0`
  2. any keyboard-usage collection
  3. interface `0` as last resort
- Never selects the mouse/system collection (`0x01/0x02`).
- `/dev/hidrawN` paths are never hard-coded; resolved fresh per enumeration because numbering changes on replug.
- `find_lighting_device()` returns `None` when unplugged; raises `RuntimeError` if hidapi is missing.

### 3.2 `led_map.py` — hardware addressing

- `NUM_KEYS = 64`.
- `LED_INDEX_BY_POSITION` maps logical key position `0..63` → firmware LED index:

```text
Row 0:   0 22 23 24 25 26 27 28 29 30 31 32 33 34
Row 1:  42 43 44 45 46 47 48 49 50 51 52 53 54 55
Row 2:  63 64 65 66 67 68 69 70 71 72 73 74 76
Row 3:  84 85 86 87 88 89 90 91 92 93 94 97 99 56
Row 4: 105 106 107 110 113 115 119 120 121
```

- Side ring: `SIDE_LED_INDICES = 126..169` (44 LEDs, clockwise from above ESC), `NUM_SIDE_LEDS = 44`.
- Total streamed LEDs = 108.
- Must stay in sync with `models/keyboard.py` key order; tests assert counts, row widths, and ESC = LED 0.

### 3.3 `protocol.py` — pure packet construction and policy

No I/O, no device handles. Every builder validates before returning immutable bytes.

- Constants: `REPORT_SIZE = 65`, `REPORT_ID = 0x00`, `MAGIC = (0x46, 0x23, 0xEA)`.
- Packet layout:

```text
byte 0      0x00 report id
byte 1      command
bytes 2..4  magic 46 23 EA
byte 5+     payload
```

- Commands:

| Code | Name | Payload / purpose |
|---|---|---|
| `0x03` | Reset | Magic only. Mandatory lazy handshake, blanks LEDs. |
| `0x16` | SetMode | `[5]=0x01`, `[9]=effect code`. Activate firmware effect. |
| `0x17` | ModeDetails | `[5]=effect`, `[7]=speed×25`, `[8]=brightness×25`, `[9]=color mode`, `[10]=direction`, `[12..14]=color1 RGB`, `[15..17]=color2 RGB`. Colors omitted for rainbow; color2 only for dual. |
| `0x1A` | Commit | `[5]=effect`. Latch effect or freshly written custom map. |
| `0x34` | CustomBegin | `[5]=brightness×25`, `[6]=0xC0`. Start per-key map transfer. |
| `0x35` | CustomMap | `[5]=0x0E` more / `0x0A` last; from offset 9: 14 entries × `[led_index, R, G, B]`. |
| `0x36` | CustomEnd | End per-key map transfer. |

- Firmware effect codes:

| Code | Effect |
|---|---|
| `0x01` | Static |
| `0x02` | Wave |
| `0x03` | Tornado |
| `0x04` | Breathing |
| `0x05` | Reactive |
| `0x06` | Matrix |
| `0x07` | Custom (per-key) |
| `0x08` | Yeti |
| `0x09` | Off |

- Color modes: Single `0x00`, Rainbow `0x02`, Dual `0x10`.
- Direction bytes: L→R `0x00`, T→B `0x02`, R→L `0x04`, B→T `0x06`, CW `0x0A`, CCW `0x09`.
- Quantization: `quantize_step(pct)` snaps 0–100 to 0/25/50/75/100.
- Per-effect legality/coercion (current working tree behavior):
  - Wave accepts only linear directions; names `cw`/`ccw` alias to `0x00`/`0x04`.
  - Tornado accepts only spin directions (`0x0A`/`0x09`) and only Single/Rainbow; linear direction names alias to spin (L→R/T→B → CW, R→L/B→T → CCW); Dual coerces to Single.
  - Other effects ignore direction and accept all color modes.
  - `direction_value()` / `color_mode_value()` coerce invalid/unknown values to legal ones rather than raising, so stale presets never break Apply.
  - `build_mode_details()` always applies coercion.
- Custom map chunking: 14 entries per packet; stream padded to a multiple of 14 by **duplicating the last real entry** (zero padding would write index 0 = ESC black). `build_custom_map_packets()` returns all packets, last flagged `last=True`.
- Validation: length 65, report id `0x00`, magic, optional expected command, RGB ints 0–255, LED index 0–255, at most 14 map entries, non-empty map packet, known effect codes.
- Error type: `ProtocolError(ValueError)`.

### 3.4 `hid_device.py` — transport (`HidTransport`)

Owns exactly one open HID device. All raw feature report I/O lives here.

Error taxonomy (all subclass `TransportError`):

- `PermissionDenied` — udev missing / EACCES / EPERM
- `DeviceDisconnected` — ENODEV/ENOENT/ENXIO/EIO or node vanished
- `DeviceBusy` — EBUSY
- `TransientError` — EAGAIN/EWOULDBLOCK/EINTR or "read error"/"write error"/"try again"/"interrupted"
- `ReportFailed` — short write, `-1` write result, echo mismatch/failure

Key behavior:

- `open()` creates `hid.device()` and opens by path bytes; on error translates and raises.
- `_ensure_handshake()`: before the **first non-handshake command** after `open()`, send `0x03` and wait **200 ms** (`DEFAULT_RESET_SETTLE`; measured 60 ms sufficient, 20 ms fails silently). Handshake is **lazy**, not sent from `open()`, because `0x03` blanks the keyboard and probes/`status` must not darken it. Failed handshake resets the flag and raises `ReportFailed`. One handshake per open.
- `send_feature_report(packet, expected_cmd)`:
  - fails if not open; `_ensure_alive()` verifies the hidraw path still exists on disk (immediate disconnect if gone)
  - validates packet, sends, increments `tx_count`
  - bare `-1` write result → `TransientError`; short write → `ReportFailed`
  - debug logging: `TX <hex>`
- `read_feature_report(size=65)` reads feature report id `0x00`, increments `rx_count`, debug logs `RX <hex>`.
- `_pace()`: sleeps `DEFAULT_INTER_PACKET_DELAY = 0.020` (20 ms; 10 ms measured sufficient; back-to-back writes are ACKed then dropped).
- `exchange(packet, expected_cmd, retries=3, retry_delay=0.005, verify_echo=True)`:
  1. ensure handshake
  2. loop `max(retries, 6)` attempts:
     - send; `DeviceDisconnected`/`PermissionDenied` re-raise immediately; `TransientError` retries with `retry_delay × attempt`; other errors retry up to `retries`
     - if `verify_echo`: read response; if `response[1] == expected_cmd`, reset transient counter, pace 20 ms, return response
     - read errors: disconnect/permission re-raise; others retry with backoff
     - echo mismatch: log, sleep retry_delay, loop
  3. after exhausted attempts: increment `_consecutive_transient` for transient errors; three consecutive exhausted exchanges → `DeviceDisconnected`; otherwise raise last error / `ReportFailed`.
- `close()` sets `_closed`, clears handshake flag, closes handle.

### 3.5 `everest60.py` — high-level controller (`Everest60`)

Thread-confined: use one instance from one worker thread (has internal `RLock`). Only class CLI/GUI/engine should talk to.

- `DeviceStatus`: connected, name, vendor_id, product_id, interface, path, last_error, tx_count, rx_count.
- `connect(info=None)`: already connected returns status; otherwise detect, open `HidTransport`, reset `_active_effect = None`; translate transport failures to `Everest60Error` and mark status disconnected/error.
- `disconnect()`: closes transport, clears info and `_active_effect`, marks disconnected.
- `_exchange(packet, verify_echo=True)`:
  - sends through transport with `expected_cmd = packet[1]`
  - `DeviceDisconnected` → calls `disconnect()` then raises `Everest60Error` (frees stale fd for reconnect loop)
  - `PermissionDenied`/other `TransportError` → marks disconnected, raises `Everest60Error`
  - `TransientError` → logs debug, keeps connection, raises `Everest60Error` (next frame rewrites entire map)
  - syncs `tx_count`/`rx_count` into status
- `_set_mode(effect)`:
  - `switching = effect != _active_effect`
  - sends `0x16`; if switching, sets `_active_effect` and sleeps `EFFECT_SWITCH_SETTLE = 0.8` s (800 ms; 20 ms too soon: firmware drops following `0x17` and shows its own palette). Re-sending same effect skips wait (keeps sliders fast). Reconnect clears memory.
- `set_effect(effect, speed=50, brightness=100, color1=(255,255,255), color2=(0,0,0), color_mode=None, direction=0, commit=True)`:
  - resolves effect name/code
  - default color mode if `None`: Single for Static and Tornado, Dual for everything else
  - sequence: `0x16` → `0x17` → `0x1A` (commit optional)
- `set_off(brightness=100)`: `set_effect(EFFECT_OFF, ...)`.
- `set_static(color, brightness=100)`: Static + Single + color1.
- `set_brightness(value, state_applier=None)`: requires callback re-applying current state (brightness sits in different packets per mode); does not send itself.
- `apply_custom_map(key_colors[64], side_colors[44]|None, brightness=100)`:
  - clamps/pads key colors, maps via `LED_INDEX_BY_POSITION`
  - if side provided, clamps/pads 44, maps via `SIDE_LED_INDICES`
  - sequence:
    1. `0x16` Custom **without** `0x17` (stray `0x17` flashes default color over map)
    2. `0x1A` Commit(Custom)
    3. `0x34` Begin(brightness)
    4. all `0x35` map packets (8 for 108 entries)
    5. `0x36` End
    6. `0x1A` Commit(Custom)
- Helper `_clamp_color`, `_resolve_effect`.

### 3.6 `service.py` — background hardware service (`HardwareService`)

Serializes every hardware operation on one daemon worker thread named `everest-hw`.

- `ServiceSnapshot`: connected, connecting, name, path, interface, last_error, tx_count, rx_count, busy, message; `status_text` produces the sidebar text.
- Holds `settings`, `controller`, `desired_state: LightingState`, queue (`queue.Queue`), `_pending` dict keyed by coalesce key, locks, `_dirty_state`, `_dirty_frame`, reconnect timing, listener list.
- Lifecycle:
  - `start()`: spawn thread.
  - `stop(timeout=3.0)`: set stopping flag, enqueue `None` sentinel, join, disconnect controller.
- Observation:
  - `snapshot()` builds `ServiceSnapshot` from controller status + `_connect_failed` + settings + pending/queue state.
  - `add_listener(cb)` / `_notify()` call listeners with snapshot after each job; listener exceptions logged.
  - `set_message(msg)` stored for snapshot messages. (Quirk: `_snapshot_message` is a class attribute until first `set_message`.)
- Job submission:
  - `submit(func, *args, coalesce_key=None, **kwargs) -> Future`: under lock, if coalesce_key matches an old pending job, resolve old future `None`; store new job in `_pending[key]`, enqueue.
  - `connect_now()`: coalesced `"connect"`.
  - `apply_state(state=None) -> Future`: mutates `desired_state` under lock if given, sets `_dirty_state = True`, submits coalesced `"state"` job → `_flush_state`.
  - `push_frame(keys, side, brightness)`: under lock stores newest `_dirty_frame`; if a `"frame"` job is already pending, returns; else creates pending job and enqueues. Older frames are dropped.
  - `run_sync(func, ...)`: runs inline if worker not running (CLI), otherwise submits and blocks on future with timeout.
- Worker loop `_run()`:
  - `queue.get(timeout=0.25)`; run job if present; otherwise call `_maybe_reconnect()`.
  - `_run_job(job)`: check job still current in `_pending` (superseded jobs resolve `None`); remove from pending; if controller disconnected and job isn't `"connect"`/`"disconnect"`, fail future with `Everest60Error("Everest 60 is not connected")`; else run, set result/exception on future, notify listeners.
- Reconnect:
  - `_maybe_reconnect(pre_connect=True)`: skip if stopping or connected (resets `_connect_failed`); skip if `not auto_reconnect and not pre_connect`; rate-limit attempts to `max(1.0, reconnect_interval_s)` monotonic; call `_connect()`, logging first failure only, setting `_connect_failed`, notify.
  - `_connect()`: `controller.connect()`; clear `_connect_failed`; if `remember_last_state and restore_on_connect`, mark `_dirty_state` and `_flush_state()` (warn on failure); notify.
- Applying state:
  - `_flush_state()`: under lock, if not dirty return; copy state, clear `_dirty_state`, clear `_dirty_frame`; call `_apply(state)`.
  - `_flush_frame()`: under lock take `_dirty_frame`, clear; if `_dirty_state` pending, skip (frames wait for full apply); call `controller.apply_custom_map(keys, side, brightness)`.
  - `_apply(state)`:
    - `mode == "hardware"`: `off` → `set_off(brightness)`; else `set_effect` with `protocol.direction_value(effect_code, state.direction)` and all fields.
    - `mode == "software"`: `_render_frame(state)` renders one frame synchronously, then `_retry_custom_map`.
    - `mode == "custom"`: `_retry_custom_map(state.key_colors, state.side_colors, brightness)`.
  - `_retry_custom_map(keys, side, brightness, max_attempts=3)`: retries `apply_custom_map` on `TransientError` with 10 ms×attempt backoff; re-raises `Everest60Error` immediately. (Quirk: controller normally wraps transient transport errors in `Everest60Error`, so this retry path is mostly ineffective.)
  - `_render_frame(state)`: builds `RenderContext(state.copy(), t=monotonic, dt=0)` and renders `EFFECTS.get(state.effect) or EFFECTS["static"]`.

## 4. Domain Models

### 4.1 `models/lighting.py`

`LightingState` dataclass is the single state object; everything (presets, undo, reconnect, last state) serializes through it.

Fields:

| Field | Type / default |
|---|---|
| `brightness` | int 100 (0–100) |
| `speed` | int 50 (0–100) |
| `mode` | str `"hardware"` — `hardware` / `software` / `custom` |
| `effect` | str `"static"` — firmware effect name, software effect name, or `"static"` in custom |
| `color1` | RGB `(255,255,255)` |
| `color2` | RGB `(0,0,0)` |
| `color_mode` | int `0x00` (Single; `0x10` Dual, `0x02` Rainbow) |
| `direction` | str `"left_to_right"` |
| `key_colors` | list of 64 RGB, default black |
| `side_colors` | list of 44 RGB, default black |
| `selected_color` | RGB `(255,255,255)` (paint picker color) |

Helpers: `copy()` deep copy, `is_custom/is_hardware/is_software`, `key_color/set_key_color/set_key_colors/fill_keys/fill_side`, `update(**kwargs)` (raises on unknown attr), `clamp_color`, `hex_to_rgb` (accepts 3- or 6-digit with/without `#`), `rgb_to_hex` (uppercase `#RRGGBB`).

Serialization (`to_dict` / `from_dict`):

- `to_dict`: flat dict; colors hex; keys as `{"0": "#RRGGBB", ...}` (logical index strings); side as hex list; includes `selected_color`.
- `from_dict` is permissive:
  - missing fields default
  - `effect == "custom"` legacy normalizes to `mode="custom"`, `effect="static"`
  - unknown mode falls back to `"hardware"`
  - keys accepts dict with numeric index strings, dict with key names (`"W"` → `KEY_BY_NAME`), or list; invalid entries skipped
  - side accepts list or index-keyed dict
  - colors clamped; invalid string colors raise `ValueError`

### 4.2 `models/keyboard.py`

- Row table of `(name, label, width)` for 5 rows; each row totals exactly **15u**; 64 keys total.
- `Key`: index, name (unique id, e.g. `LSHIFT`, `W`, `\`), label (drawn text), row, col, x, y, w, h, `led_index` from `LED_INDEX_BY_POSITION`.
- Derived: `KEYS`, `KEY_BY_NAME`, `KEYS_BY_ROW`, `key_index(name)`.
- Side ring geometry: `SideLed(index 0..43, led_index 126+i, x, y)` placed by walking outline perimeter clockwise in key units (-0.35 / width+0.35 offsets).
- Constants: `BOARD_WIDTH = 15.0`, `BOARD_HEIGHT = 5.0`, `KEY_GAP = 0.08`, `PADDING = 0.9`.

### 4.3 `models/preset.py`

- `SCHEMA_VERSION = 1`; loading schema > supported raises `ValueError`.
- `Preset`: name, description, state (`LightingState`), created/modified unix timestamps, `builtin` flag, `path`.
- `to_dict()` = `state.to_dict()` merged with `schema`, `name`, `description`, `created`, `modified`.
- `from_dict(data, path=None, builtin=False)`: rejects newer schema, defaults name to file stem or `"Unnamed"`, parses state.
- `load(path, builtin=False)`: reads JSON and requires object.
- `save(path=None)`: defaults to `_default_preset_path(name)`, creates parent dirs, updates `modified` (sets `created` if zero), writes JSON indent 2 to `<target>.tmp` then atomic rename, updates `self.path`.
- `summary`: human-readable mode/effect/brightness string.
- Default path: sanitize name to `[A-Za-z0-9_- ]` (others `_`), spaces → `_`, under `data_dir()/presets/<slug>.json`.

## 5. Effects Layer

### 5.1 `effects/base.py`

- `RenderContext`: `state`, `t` (monotonic seconds), `dt`, `pressed: Sequence[int]` logical key indices, `width=15.0`, `height=5.0`.
- Math helpers: `clamp8`, `scale(color, factor)`, `lerp_color(a, b, t)`, `hsv_to_rgb`, `key_progress(key, axis)` (center normalized along x/15 or y/5), `brightness_factor` (`brightness/100`), `speed_factor` (`speed/50`, clamped 0..2 via speed clamp 0..100 → 0..1.4 comment), `wave_phase(ctx, spatial, cycles=1.0)`.
- `Effect` base:
  - class metadata: `name`, `label`, `description`, `uses_secondary=True`, `editable=True`
  - `render(ctx) -> (list[RGB] keys, list[RGB] side)`
  - `base_keys(ctx, default=None)`: copy of `state.key_colors` (or flat color1 fallback)
  - `frame(ctx, keys, side=None)`: applies brightness scaling to keys and side; default side = `state.side_colors`.

### 5.2 `effects/standard.py`

Nine effect classes, registered in `EFFECT_CLASSES` → `EFFECTS` dict (name → singleton instance):

| Name | Label | Behavior |
|---|---|---|
| `static` | Static | Uses painted key map; `uses_secondary=False`, `editable=True` |
| `breathing` | Breathing | Sine brightness oscillation (0.15–1.0 multiplier) on painted map + side |
| `rainbow` | Rainbow | Flowing HSV gradient across x (or y) position; side ring hue sweep |
| `wave` | Wave | Soft travelling sine band lerping color2 → color1; side sweep |
| `gradient` | Gradient | Static lerp color1 → color2 along x or y (supports reverse); side gradient |
| `reactive` | Reactive | Dim (35%) base, pressed key indices become color1; `pressed` currently never populated by app |
| `fire` | Fire | Procedural flame flicker; red/orange/yellow palette; `uses_secondary=False` |
| `ocean` | Ocean | Rolling multi-sine blue/cyan swells |
| `matrix` | Matrix | Green digital rain columns; keeps internal `random.Random(0xE8E57)` + drops state mutated in `render` using `ctx.dt`; `uses_secondary=False` |

Unknown effect name falls back to `static` in engine/service.

### 5.3 `effects/engine.py`

`EffectEngine(on_frame, fps=25, state=None)` owns render thread `everest-fx`:

- FPS clamped 5–60.
- `set_state(state)` copies under RLock; `set_pressed(indices)` stores set; `invalidate()` clears last-frame signature so next frame emits even if unchanged.
- `render_once(state=None)` synchronous render with `dt=0`, current monotonic `t`, current pressed.
- `_run()`:
  1. snapshot state + pressed under lock
  2. build `RenderContext(t=started, dt=min(0.25, started-last))`
  3. render `EFFECTS.get(effect) or static`; on exception log and fall back to raw state colors
  4. increment `frames_rendered`; signature = (tuple(keys), tuple(side)); emit `on_frame(keys, side, brightness)` only if signature changed OR `not effect.editable`; increment `frames_sent`
  5. wait until interval elapsed or `_wake` event (stop/invalidate)
- Static maps are therefore sent once; animated frames dedup only if identical.
- `stop(timeout=2.0)` sets stopping + wake, joins thread.

## 6. Presets and Persistence

### 6.1 `presets/store.py`

`PresetStore(user_dir=None, builtin_dir=None)`:

- Defaults: `user_dir = data_dir()/presets`, `builtin_dir = src/everest_rgb/presets/builtin`.
- `list()`: loads built-in dir (builtin=True) then user dir, skipping broken files with warning, sorted by lowercase name within each group; built-ins first.
- `names()`, `load(name)`: case-insensitive name match across list, fallback user `<name>.json` file stem; returns `None`.
- `save(preset, name=None)`: if builtin, flips `builtin=False` (saving creates user copy); sets path to `user_dir/_slug(name).json`; delegates atomic save.
- `delete(preset|name)`: rejects built-ins (`ValueError`), unlinks path if present.
- `duplicate(preset, new_name)`: copies state/description, saves.
- `rename(preset, new_name)`: unlinks old non-builtin file, sets name/path/builtin=False, saves.
- `import_file(source)`: loads preset file; if name exists, appends unique suffix ` 2`, ` 3`, …; saves.
- `export(preset, target)`: if directory, appends slug `.json`; creates parent dirs; writes pretty JSON directly (not via tmp rename).
- Slug sanitization: alnum or `-_ ` kept, others `_`, strip, spaces → `_`, fallback `preset`.

### 6.2 `utils/config.py`

- `Settings` dataclass fields: `debug_logging=False`, `auto_reconnect=True`, `reconnect_interval_s=3.0`, `remember_last_state=True`, `restore_on_connect=True`, `launch_on_startup=False`, `start_minimized=False`, `frame_rate=25`, `show_side_ring=True`.
  - `load(path=None)`: reads JSON, missing/corrupt returns defaults with warning; ignores unknown keys; no type validation.
  - `save(path=None)`: atomic tmp rename, indent 2.
- `StateStore(path=None)`: default `data_dir()/last_state.json`; `load()` returns dict or None on missing/corrupt/non-object; `save(state_dict)` atomic tmp rename (logs on OSError); `clear()` unlink missing_ok.

### 6.3 `utils/logging.py`

- `config_dir()`: `$XDG_CONFIG_HOME` or `~/.config`, plus `/everest-rgb-studio`.
- `data_dir()`: `$XDG_DATA_HOME` or `~/.local/share`, plus `/everest-rgb-studio`.
- `setup_logging(debug=False, log_file=True)`: clears existing root handlers, console handler with normal/debug format, rotating file handler `logs/everest-rgb.log` (512 KB × 2 backups, DEBUG level), silences `hid` logger to WARNING. If file setup fails, logs warning and continues.

### 6.4 Files on disk

| What | Path | Notes |
|---|---|---|
| Settings | `$XDG_CONFIG_HOME/everest-rgb-studio/settings.json` (`~/.config/...`) | flat JSON, unknown keys ignored |
| Last lighting state | `$XDG_DATA_HOME/everest-rgb-studio/last_state.json` (`~/.local/share/...`) | `LightingState.to_dict()` |
| Logs | `$XDG_DATA_HOME/everest-rgb-studio/logs/everest-rgb.log` | rotating |
| User presets | `$XDG_DATA_HOME/everest-rgb-studio/presets/*.json` | preset schema v1 |
| Built-in presets | packaged `presets/builtin/*.json` | 27 files, same schema |

Preset JSON shape: flat `LightingState` dict (`brightness`, `speed`, `mode`, `effect`, `color1`, `color2`, `color_mode`, `direction`, `keys` object, `side` array, `selected_color`) plus `schema`, `name`, `description`, `created`, `modified`. `keys` values hex; side hex list. Compatibility requirement for a Rust rewrite: must still read existing user and built-in files, including legacy `effect: "custom"`, named-key or list key maps, and old illegal direction/color combinations (normalized/coerced).

## 7. UI Layer

### 7.1 `ui/app_controller.py`

`AppController(QObject)` owns `state`, `service`, `engine`, `store`, `state_store`, settings, preview lists, undo/redo deques (limit 100). Signals: `stateChanged()`, `presetsChanged()`, `message(str text, str level)` with levels `info|warn|error`.

Startup (`__init__`):
- load settings, create `StateStore`/`PresetStore`
- default `LightingState`; if `remember_last_state`, load `last_state.json` and parse (warn on failure)
- create `HardwareService(settings, debug)`, `EffectEngine(self._on_frame, fps=settings.frame_rate)`
- `preview_keys`/`preview_side` initialized from state
- `_last_status = None`, `_apply_future`, `_apply_was_preset_load`

Lifecycle:
- `start()`: `service.start()`, `engine.set_state(_preview_state())`, `engine.start()`, `engine.invalidate()`.
- `stop()`: stop engine, stop service.

Mutations:
- `update(apply=True, **kwargs)`: only changed fields mutate; emits `stateChanged`; calls `apply()` if requested.
- `set_selected_color(color)`: clamps, updates state, emits `stateChanged` only (no hardware apply).
- `paint_keys(indices, color=None)`: filter valid indices; color defaults to `selected_color`; push undo; set colors; if mode hardware → mode custom + effect static; clear redo; emit; apply. (Redo is cleared once more inside `_push_undo` too.)
- `fill_keys(color)` / `fill_side(color)`: push undo, fill, clear redo, hardware→custom, emit, apply.

Undo/redo:
- `_push_undo()` snapshots `key_colors`, `side_colors`, `mode`, `effect` (not brightness/speed/color1/color2).
- `undo()`/`redo()` move snapshot between deques and call `_restore()`.
- `_restore()` restores those four fields, emits, applies.

Applying:
- `apply()`: `engine.set_state(_preview_state())`, `engine.invalidate()`, `service.apply_state(state.copy())`; attach `_on_apply_done`; if `remember_last_state`, `state_store.save(state.to_dict())`.
- `_on_apply_done(future)`: log success; if preset load, emit `Preset '<effect>' applied` info; on exception emit `Failed to apply to keyboard: ...` error.
- `_preview_state()` maps real state to on-screen preview state:
  - hardware `off` → software static, black keys/side
  - hardware `static` → software static, flat color1 on keys/side
  - hardware other → software `PREVIEW_EFFECT` (`wave`→wave, `tornado`→wave, `breathing`→breathing, `reactive`→reactive, `matrix`→matrix, `yeti`→rainbow, fallback static); for wave/breathing/matrix/reactive sets key_colors flat color1
  - custom → software static with stored key/side colors
- `_on_frame(keys, side, brightness)` (called on engine thread): copies into `preview_keys`/`preview_side`; if real state mode is `software` and controller connected, calls `service.push_frame(...)`.

Connection/status:
- `status()` returns `service.snapshot()`.
- `notify_status(snapshot)` called by UI timer; first call seeds `_last_status`; transitions emit disconnect warning or `"<name> connected (<path>)"` info.

Presets:
- list/load/save/delete/rename/duplicate/import/export delegate to `PresetStore`, emit `presetsChanged` and messages. `load_preset()` pushes undo, copies state, clears redo, emits, sets `_apply_was_preset_load = True`, applies.

Settings:
- `save_settings()`: saves JSON, sets `engine.fps = settings.frame_rate`, emits `"Settings saved"`.

### 7.2 `ui/main_window.py`

`MainWindow(QMainWindow)` 1240×860 (min 1000×680):
- left sidebar 168px: logo, 4 nav buttons (Lighting/Effects/Presets/Settings), status label, mode label
- main column: toolbar (title, Select/Paint toggle buttons, paint swatch, Undo/Redo), `KeyboardWidget` (stretch 3), `QStackedWidget` with 4 panels (stretch 2)
- status bar with permanent connection detail label
- timers:
  - 40 ms preview timer → copies controller preview colors to keyboard widget
  - 500 ms status timer → `controller.status()`, updates label color/text/detail, keyboard connected state, side visibility, calls `controller.notify_status`
- shortcuts: Ctrl+Z undo, Ctrl+Shift+Z/Ctrl+Y redo, Ctrl+A select all, Esc clear selection, Ctrl+S focus preset name, Ctrl+1..4 pages, Ctrl+B toggle paint
- `_state_changed()` updates paint swatch color, keyboard paint color, undo/redo enabled state, side ring visibility
- `_on_message(text, level)` shows status bar message (6 s info, 12 s otherwise) and logs
- `closeEvent()` stops timers and `controller.stop()`

### 7.3 `ui/keyboard_widget.py`

Self-contained painted widget (no bitmap):

- State: key/side colors, selection set, side-selected flag, mode (`select`/`paint`), paint color, drag origin/current, dragging, pressed key, painted-this-gesture set, hover key, last anchor, connected flag, show-side flag.
- Signals: `selectionChanged(list[int])`, `sideSelectionChanged(bool)`, `keysPainted(list[int])`.
- Public API: `set_colors`, `set_connected`, `set_show_side`, `selection()`, `set_selection`, `select_all`, `select_row`, `clear_selection`, `side_selected`, `set_mode`, `mode`, `set_paint_color`, `key_at(pos)`.
- Geometry: content rect `(-1.3, -1.3, 17.6, 7.6)` including side ring padding; uniform scale + centering transform; pixel ↔ unit conversion.
- `paintEvent`:
  - draws 44 side LED circles (optional), selection border when side selected
  - rubber-band rectangle while dragging empty area
  - each key: rounded rect with vertical top-light gradient, dimmed to 35% when disconnected, border highlight for selected/hover, centered label with contrast-aware color
  - board frame border
- Mouse:
  - right-click context menu: Select all, Clear selection, Select row 1–5, Fill selection with current color
  - click key: paint mode emits `keysPainted([index])`; Ctrl toggles selection; Shift rect-selects from anchor; normal replaces selection
  - click side ring: selects side ring, emits side selection + empty key selection
  - click empty space: starts rubber-band; release selects keys intersecting band (Ctrl adds)
  - drag in paint mode paints each newly entered key once per gesture; drag in select mode rect-selects from anchor
  - double-click key selects its row

### 7.4 Panels

**`lighting_panel.py`**
- Mode combo (`hardware`, `custom`, `software`), effect combo rebuilt per mode:
  - hardware: Static, Wave, Tornado, Breathing, Reactive, Matrix, Yeti, Off
  - software: `EFFECTS` registry labels
  - custom: single "Per-key colors" (`static`)
- Primary `ColorPicker`; secondary color button + color-mode combo; brightness/speed sliders with 160 ms debounce → `_apply`; direction combo; hint label showing quantized step (`Brightness X% → hardware step Y%`).
- Direction/color-mode combo items are filtered per hardware effect through `protocol.legal_direction_names` / `protocol.legal_color_modes`.
- `refresh()` (on `stateChanged`): guarded by `_guard` flag to prevent feedback loops; first `_coerce_state_to_effect()` pushes illegal stored hardware direction/color mode back through controller; then rebuilds combos/sliders/controls and selection label.
- Actions: Apply to selected keys (`paint_keys`), Fill all keys, Set side ring, Apply (updates brightness/speed), Reset (replaces state with fresh `LightingState` and applies).
- Color picker in hardware static mode also updates `color1`; otherwise only `selected_color`.

**`effects_panel.py`**
- Software effect list (left), Stop effect (back to custom) button.
- Designer: effect name label field (no-op), description, primary `ColorPicker`, secondary button + color mode combo, speed/brightness sliders (apply on `sliderReleased`), pattern/direction combo.
- `refresh()` syncs from controller state under guard; selecting effect sets `mode="software"`.

**`presets_panel.py`**
- List with built-in/user origin and tooltip summary; double-click loads.
- Name field, Load, Save current as… (overwrite confirmation if name exists), Duplicate, Delete (built-ins rejected with warn; confirmation), Import…, Export… (file dialogs, errors via `QMessageBox.warning`).

**`settings_panel.py`**
- Connection: auto reconnect checkbox, reconnect interval (1–60 s), remember last lighting state, restore after reconnect.
- Behaviour: debug logging, FPS 5–60, start minimized, launch on startup (checkbox only; not actually wired to autostart), show side ring in preview.
- Writes directly into `controller.settings` fields; Save button calls `controller.save_settings()`. Paths hint label.

**`color_picker.py`**
- Swatch, HEX / RGB / HSV tabs, copy/paste, native `QColorDialog`; emits `colorChanged((r,g,b))` on any edit; `set_color` updates under guard.

**`theme.py`**
- Palette constants: BG `#141619`, panel `#1B1E23`, input `#22262C`, border `#2E333A`, FG `#D7DCE2`, dim `#8A929C`, accent `#00A8FF`, danger `#E5484D`, success `#46C86E`, selected border `#FFB020`.
- `palette()` + large QSS `STYLESHEET`; `apply_theme(app)` sets Fusion style, palette, stylesheet. Custom dark theme independent of desktop theme.

## 8. CLI and Entrypoints

- Console scripts: `everest-rgb = everest_rgb.cli:main`, `everest-rgb-gui = everest_rgb.main:main`.
- `main.py`: argparse flags `--debug`, `--minimized`, `--version`; load `Settings`; setup logging; import PySide6 (friendly error if missing); create `QApplication`, set app/desktop names (`everest-rgb-studio`); `apply_theme`; create `AppController` + `MainWindow`; `show()` or `showMinimized()`; run event loop; stop controller in `finally`.
- `cli.py` commands:
  - `detect` — list enumerated collections, mark selected; prints device info; exit 1 if none
  - `status` — connect and print connection info
  - `test` — opens device, sends Static `0x16/0x17/0x1A` raw exchanges and prints echo results
  - `static --color --brightness`
  - `off`
  - `effect <name> --color1 --color2 --speed --brightness --direction --color-mode` (Tornado defaults Single, others Dual; coercion applied)
  - `brightness <value> [--color]` (applies static color at value)
  - `color [--color] [--keys W,A,S,D] [--side] [--brightness]` (no `--keys` = all keys; when keys given others get dim `(25,25,25)`)
  - `side --color [--brightness]` (all keys black + side color)
  - `preset list | load <name> | save <name> --from-state file.json` (software preset load renders single frame; notes animation is GUI-only)
  - `gui`
- CLI is synchronous one-shot: construct `Everest60`, connect, run, disconnect; no service/engine. `--debug` enables packet traces on console.

**Packaging**
- `packaging/99-everest-rgb-studio.rules`: hidraw rules for VID `3282`, PIDs `0005`/`0006`; `TAG+="uaccess"`, `MODE="0660"`, `GROUP="input"`.
- `packaging/everest-rgb-studio.desktop`: Name `Everest RGB Studio`, `Exec=everest-rgb-gui`, icon `everest-rgb-studio`, Categories Settings/HardwareSettings.
- `packaging/PKGBUILD`: Arch package installing Python wheel, udev rule, desktop entry, icon, license; depends `python`, `python-hidapi`; optdepends `pyside6`.
- Icon `packaging/icons/everest-rgb-studio.svg`.

## 9. End-to-End Data Flows

**Slider change on hardware effect**
`LightingPanel` → 160 ms debounce → `controller.update(brightness=...)` → mutate `LightingState` → `stateChanged` (panels refresh) → `apply()`:
1. preview engine gets preview state and invalidates
2. `service.apply_state(copy)` stores `desired_state`, marks dirty, coalesces `"state"` job
3. worker `_apply` → `Everest60.set_effect`
4. `_set_mode`: `0x16`, then 800 ms only if effect changed
5. `0x17` → `0x1A`
6. Every `exchange` sleeps 20 ms after echo; first exchange of connection starts with `0x03` + 200 ms.

**Painting keys**
`KeyboardWidget.keysPainted` → `controller.paint_keys(indices)` → undo snapshot → set key colors → if hardware, mode becomes custom/static → `apply()` → worker `apply_custom_map`:
`0x16 Custom` → `0x1A` → `0x34` → 8 × `0x35` → `0x36` → `0x1A`.

**Software effect animation**
Engine thread at configured FPS renders `(keys, side)` → skips unchanged frames → `_on_frame` updates preview arrays and calls `service.push_frame` (newest-only) → worker applies full custom-map sequence. UI preview timer copies arrays into `KeyboardWidget` every 40 ms.

**Unplug / replug**
Transport error or missing hidraw path → `DeviceDisconnected` → controller closes transport, status disconnected → worker idle loop `_maybe_reconnect()` every interval → reconnect and restore `desired_state` when enabled → UI status timer reports transition message.

**Preset load**
`PresetsPanel` → `controller.load_preset` → undo snapshot → replace state → apply → save last state → pipeline runs and emits applied/failure message.

**App restart**
`MainWindow` starts → `AppController` loads `settings.json` and `last_state.json` → service connects when keyboard found → if `remember_last_state && restore_on_connect`, flushes restored state.

## 10. Invariants and Gotchas to Preserve in a Rust Rewrite

1. **Timing is protocol.** After `0x03`: 200 ms. Between exchanges: 20 ms. Effect switch via `0x16`: 800 ms only when effect differs. Reconnect forgets remembered active effect.
2. **Lazy handshake.** Opening/probing the device must not send `0x03`; only first command does, otherwise merely opening the app blanks the keyboard. Handshake failure aborts before color traffic.
3. **Custom map ordering.** Never send `0x17` before custom map (flash); commit before begin and after end; duplicate last entry for padding; chunk 14 entries/packet.
4. **Coercion before wire.** Tornado direction + Single/Rainbow only; Wave linear directions; brightness/speed quantize to 25 steps; RGB clamp 0–255.
5. **All HID I/O on one thread.** `Everest60` is thread-confined; coalesce state jobs; stream only latest animation frame; drop frames while a full state apply is pending.
6. **Write-only device.** No query/input reports; `pressed` in software effects is currently never populated (reactive effect effectively stays unpressed). Don't promise hardware-reactive lighting without a separate input source (e.g. evdev).
7. **Static frames deduplicated** by signature in the engine; state changes invalidate signature.
8. **Reconnect restore** uses in-memory `desired_state` plus `last_state.json` across process restarts.
9. **Backward compatibility.** Preset parser accepts numeric/named/list key maps, legacy custom mode, old illegal direction/color combos; reject newer schema. Keep JSON field names and paths compatible for drop-in use.
10. **Error handling at trust boundaries.** Packet validation before writes; hidraw path existence check; atomic preset/settings/state writes; corrupted files skipped/warned not fatal.
11. **Known quirks in current Python code (don't blindly reproduce):**
    - `HardwareService._retry_custom_map` catches `TransientError`, but `Everest60` normally wraps it in `Everest60Error`, making that retry path mostly dead.
    - `ServiceSnapshot` message uses a class attribute `_snapshot_message` until `set_message()` is called.
    - `launch_on_startup` setting is not wired to autostart.
    - `start_minimized` is honored in `main.py`.
    - Side-ring selection is view-only; the "Set side ring" button colors the whole ring.
    - `LightingPanel._reset()` assigns `controller.state` directly instead of going through `update()`.
    - Matrix effect holds mutable drop state in a module-level singleton, relying on engine being sole renderer.

## 11. Suggested Rust Architecture

Preserve layers; replace dynamic strings with enums; keep core free of GUI toolkit dependency.

```text
crates/
  everest-core/
    src/
      protocol.rs        constants, builders, validation, coercion (pure)
      led_map.rs         LED index tables
      layout.rs          key rows, Key/SideLed geometry
      state.rs           LightingState, Mode/HardwareEffect/ColorMode/Direction enums
      preset.rs          Preset, schema versioning, PresetStore
      config.rs          Settings, StateStore, XDG paths
      error.rs           TransportError / ProtocolError / ControllerError enums
      hid/
        detection.rs     hidapi enumeration + selection
        transport.rs     feature I/O, lazy handshake, pacing, retries, errno mapping
        controller.rs    Everest60 equivalent (sequences, 800 ms switch settle)
      effects/
        base.rs          RenderContext, color math, Effect trait
        standard.rs      nine effects (Matrix owns its RNG/drop state)
        engine.rs        render thread, frame dedup
      service.rs         worker thread, job coalescing, reconnect, snapshots
  everest-cli/           clap commands mirroring cli.py
  everest-gui/           toolkit-specific UI + interactive keyboard widget
```

Crate suggestions (not mandatory, match existing behavior):
- HID: `hidapi` crate (system hidapi, same enumeration/feature-report semantics). Keep fresh-path enumeration and path-exists check.
- Serde: `serde`, `serde_json`; `directories` or `dirs` for XDG; custom `Deserialize` for legacy `LightingState`/preset formats.
- CLI: `clap`.
- Logging: `tracing`, `tracing-subscriber`, `tracing-appender` for rotating file + console; silence chatty HID crate logs except debug traces.
- Threads: `std::sync::mpsc` or `crossbeam-channel`; worker owns controller; render thread for software effects; shared preview snapshot via `Arc<RwLock<_>>` or channel to UI.
- Errors: `thiserror`; user-facing strings matching current messages and udev hint on `PermissionDenied`.
- GUI: any toolkit with a custom canvas for the keyboard widget. `slint`, `iced`, or `egui` are natural; `cxx-qt` if staying on Qt. The existing UI is custom dark-styled (not native Adwaita/Arc), so no need to match a system theme.

Porting guidance:
- Represent modes/effects/directions as enums with serde names matching existing JSON (`"hardware"`, `"software"`, `"custom"`, `"static"`, `"left_to_right"`, etc.).
- Keep `protocol` pure functions returning `[u8; 65]`; port golden packet tests from `tests/test_protocol.py`.
- Keep all sleeps (`200 ms`, `20 ms`, `800 ms`) on the hardware worker, never UI thread.
- Use current working-tree coercion rules (not older git HEAD) for Wave/Tornado and preset legality.
- Mirror worker semantics: coalesced state job, latest-frame-only push, skip frames during dirty state, reconnect interval + restore-on-connect.
- Port tests before/with implementation:
  - `tests/test_protocol.py` — packet bytes, quantization, legality/coercion, preset normalization
  - `tests/test_transport.py` — handshake laziness/timing, pacing, retries, transient escalation, reconnect state
  - `tests/test_service.py` — routing, worker behavior, reconnect restore, frame coalescing
  - `tests/test_state.py` — serialization, legacy presets, user preset lifecycle, schema rejection
  - `tests/test_effects.py` — registry, full frames, brightness, animation, reactive
  - `tests/test_led_map.py`, `tests/test_detection.py` — layout/addressing and device selection
- The hardware timing/packet-order tests are the highest-value regression net; keep them hardware-free via a mock transport.

## 12. Local Project Notes

- Project path: `~/3-Projects/04-Python-Tools/everest-rgb-studio`.
- Earlier Codex/working-tree changes touch `protocol.py`, `everest60.py`, `service.py`, `lighting_panel.py`, `cli.py`, `Vortex.json`, `tests/test_protocol.py`, docs, and preset generator. Treat the working tree as source of truth.
- Built-in presets are regenerated with `tools/gen_builtin_presets.py`; showcase image via `tools/render_presets.py`.
- The app's existing desktop launcher points to `~/.local/bin/everest-rgb-gui` → repo `.venv/bin/everest-rgb-gui`; moving the repo breaks the symlink and generated shebang.
