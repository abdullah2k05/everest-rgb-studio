# Everest 60 HID protocol reference

All values below were verified against real hardware
(`3282:0005 MOUNTAIN EVEREST 360`) unless marked otherwise.

## Transport

- HID **feature reports**, size **65 bytes**, report ID `0x00`
- Correct interface: **0**, usage page `0x01`, usage `0x06` (keyboard
  collection). Interface 1 (`0x01/0x02`, mouse/system control) must not be
  used; it does not accept the lighting protocol.
- Path is found per enumeration (`hid.enumerate`), never hard-coded:
  hidraw numbering changes across replugs.

### Packet header

| Offset | Value |
|---|---|
| `[0]` | `0x00` report ID |
| `[1]` | command |
| `[2..4]` | magic `46 23 EA` |
| `[5..]` | command payload |

Every packet is validated (`protocol.validate_packet`) before it is written:
size, report ID, magic, command byte, and payload ranges (RGB 0-255,
brightness/speed quantized, LED index 0-255).

### Round trip

The keyboard echoes the command byte at `response[1]`.

```python
dev.send_feature_report(packet)          # 65 bytes
resp = dev.get_feature_report(0x00, 65)  # resp[1] == packet[1]
```

Measured latency with `python-hidapi` 0.14: **~0.4 ms per round trip**
(20/20 echoes with zero artificial delay). Under sustained full-map streaming
(~1900 packets/s) occasional transient `read error`s occur; these are retried
with backoff and never treated as a disconnect.

The wire is fast, the firmware is not: see [Timing](#timing) below for the
delays the device requires regardless of how quickly a round trip completes.

## Commands

### `0x03` Reset (handshake)

```
[1]=0x03  [2..4]=magic   rest zero
```

Sent once per connection, immediately before the first lighting command.
Without it the keyboard acknowledges `0x17` and `0x35` but discards every
colour byte: effects still switch, while the requested colour never appears.
`0x03` blanks the LEDs, so the transport sends it lazily - merely opening the
device (`status`, a probe) must not turn the board dark.

### `0x16` SetMode (activate an effect)

```
[1]=0x16  [2..4]=magic  [5]=0x01  [9]=effect code
```

### `0x17` ModeDetails (colors / speed / brightness)

```
[1]=0x17  [2..4]=magic  [5]=effect
[7]=speed × 25   (0/25/50/75/100)
[8]=brightness × 25
[9]=color mode   0x00 single · 0x02 rainbow · 0x10 dual
[10]=direction
[12..14]=color1 RGB      [15..17]=color2 RGB
```

Colors are omitted when color mode is rainbow.

### `0x1A` Commit (latch)

```
[1]=0x1A  [2..4]=magic  [5]=effect code
```

Sent after mode changes and after every custom color map. Without it a freshly
written map may not latch.

## Timing

Every one of these delays is enforced by the firmware, not the USB link. Skipping
any of them fails *silently*: the command echoes, the write succeeds, and the
board just does not do what was asked.

| Wait | Where | Duration | If skipped |
|---|---|---|---|
| after `0x03` | `HidTransport._ensure_handshake` | 200 ms (60 ms measured sufficient, 20 ms is not) | lighting task still restarting; the next packets are ACKed then dropped, board stays dark |
| between packets | `HidTransport.exchange` | 20 ms (10 ms sufficient) | feature reports ACKed then dropped, colour payloads lost |
| after `0x16` to a *different* effect | `Everest60._set_mode` | 800 ms (20 ms is not) | effect restarts with its own palette, `0x17` colours ignored |

Re-sending the effect that is already running skips the 800 ms wait, so dragging
a brightness or speed slider stays responsive. Reconnecting clears the remembered
effect, because the firmware has forgotten it too.

`0x03` is sent lazily on the first command after `open()` rather than from
`open()` itself - see [Commands](#commands).

## Firmware effect codes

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

Direction values (per effect — the firmware only honours a subset per effect):

| Effect | Accepted directions |
|---|---|
| Wave (`0x02`) | `0x00` L→R, `0x02` T→B, `0x04` R→L, `0x06` B→T |
| Tornado (`0x03`) | `0x0A` clockwise, `0x09` counter-clockwise **only** |
| All other effects | direction byte is ignored |

Tornado additionally rejects `color_mode=0x10` (Dual); it accepts only
`0x00` (Single) and `0x02` (Rainbow). Sending Dual + a linear direction is
illegal and the firmware will not display the effect correctly — see
[BaseCamp-Linux PR #1 "Everest60 fixes"](https://github.com/ramisotti13-eng/BaseCamp-Linux/pull/1).
This project coerces every packet to a legal combination before writing
(`protocol.build_mode_details`), so **direct activation is reliable**.

### Fn+←/→ effect cycle is firmware-owned (known limitation)

The Fn+←/→ shortcut is handled entirely by the keyboard's microcontroller.
The host protocol is write-only and has **no command that can change which
effects the cycle visits, or move the cycle's position**:

- All seven commands (`0x03 0x16 0x17 0x1A 0x34 0x35 0x36`) name **one**
  effect and set its parameters; none carries a list, index, or membership
  mask.
- There is no query command, and this project never reads an input report —
  Fn keypresses are invisible to the host, so it cannot observe or track the
  cycle.

A host `0x16` write sets the *currently displayed* effect but does **not**
move the firmware's internal cycle pointer. So after activating Tornado from
the host, Fn+←/→ still advances from wherever the firmware's own pointer was,
and "returning" lands on that firmware position rather than Tornado. This is
a firmware limitation and cannot be fixed from host software.

**Workaround:** activate Tornado from the host (the GUI effect list, or
`everest-rgb effect tornado --direction cw --color-mode single`). Direct
activation is reliable and overrides whatever the cycle last selected.

## Per-key RGB (custom mode)

Sequence:

1. `0x16` SetMode with effect `0x07` — **without** `0x17` (a stray `0x17`
   flashes a default color over the map)
2. `0x1A` Commit
3. `0x34` Begin: `[5]=brightness×25`, `[6]=0xC0`
4. `0x35` Map packets (14 entries each)
5. `0x36` End
6. `0x1A` Commit (latches the map)

### Map entries

Each `0x35` packet carries 14 entries of 4 bytes starting at offset 9:

```
[led_index] [R] [G] [B]
```

- `[5]` = stream control: `0x0E` more, `0x0A` last
- 65 - 9 header bytes = 56 bytes = 14 × 4 entries
- **Index comes first.** Verified on hardware: entry `00 FF 00 00` lights
  LED 0 (ESC) red.

### Padding rule

108 LEDs (64 keys + 44 side) don't divide by 14; the final packet is padded by
**duplicating the last real entry**. Zero padding would be interpreted as
`index 0, black` and blank ESC.

## LED index map

Logical key order (row-major, matches `hardware/led_map.py`):

```
Row 0:   0 22 23 24 25 26 27 28 29 30 31 32 33 34
Row 1:  42 43 44 45 46 47 48 49 50 51 52 53 54 55
Row 2:  63 64 65 66 67 68 69 70 71 72 73 74 76
Row 3:  84 85 86 87 88 89 90 91 92 93 94 97 99 56
Row 4: 105 106 107 110 113 115 119 120 121
```

Side ring: `126..169` (44 LEDs), clockwise starting above ESC.

## Verified facts (do not re-derive)

```
VID 0x3282  PID 0x0005
keyboard HID: interface 0, usage 0x01/0x06
mouse HID:    interface 1, usage 0x01/0x02
python-hidapi works; send_feature_report() works
65-byte feature reports; command 0x16 echoes in response byte 1
static RGB control, per-key maps, firmware effects, side ring all confirmed
0x03 handshake is mandatory: without it every colour is ACKed then dropped
three enforced waits (200 ms / 20 ms / 800 ms) - see Timing
full 64-key map + headers: 10 packets, ~1.4 s wall end-to-end (incl. waits)
```
