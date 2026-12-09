# Keychron K3 Max RGB (QMK/VIA, non-HE)

The K3 Max RGB is a QMK/VIA board, not a Hall-effect board: the `KC_HE` (`0xA9`)
group in `src/keychron/` does not apply to it. Launcher controls it with the
standard VIA protocol (protocol version 12) on the raw-HID collection, plus a
few Keychron `KC_*` identity queries in the same command byte space. This note
records what was observed from Launcher itself; the generic VIA codec/driver in
`src/` (`via-support.md`) is the implementation path, and the HE catalog in
`src/keychron/products.ts` deliberately does not claim this board (its PID
`0xd030` is absent there).

## Status

Observed through Keychron Launcher on real hardware (read-only triggers and
read-only queries only). Keymap/lighting/macro **writes were not exercised**;
their formats are traced from Launcher's call sites. Treat write behaviour as
unverified until a board has been written through this library and read back.

## Evidence

- Launcher `main.feac53d244a9d2a4.js` (SHA-256
  `b3c701c200f531249045fb75e0587490aee555a8c80f6066854ff4549ec10bc8`)
  defines one command enum mixing VIA commands `0x01`–`0x15` with Keychron
  extensions `0xA0`–`0xAC`, and sends all of them as 32-byte report-0 packets.
- Device definition fetched by Launcher:
  `launcher.keychron.com/static/device/875825712/json/v3.json` — "Keychron K3
  Max ANSI RGB", matrix 6×16, one Lighting menu (rgb_matrix, menu 3).
- Runtime capture (sendReport/inputreport logging around read-only navigation,
  plus direct read-only queries) confirmed the values in the tables below.
  Current-layer polling traffic interleaves with query responses, so one
  response (keyboard-value id 4) was not cleanly captured.

## Identity and transport

| Field | Value |
|---|---|
| USB device (dongle) | Keychron Link receiver, VID:PID `0x3434:0xD030` (shared tri-mode receiver PID; PnP `REV_=300`, `Port_#0001.Hub_#0002`) |
| Keyboard identity | `0x3434:0x0A30` (wired K3 Max ANSI RGB; reported in the VIA protocol-version reply bytes 3..6, and the reason the definition catalog id is `875825712` = `0x3434_0A30`) |
| Product name (WebHID) | `Keychron Link ` |
| VIA protocol | **12**, followed by keyboard VID/PID `0x3434:0x0A30` in the reply (`[01, 00, 12, 34, 34, 0A, 30, 01, 01, …]`) |
| KC protocol | **2** (cmd `0xA0` → `[A0, 02, 00, 00]`) |
| Firmware (cmd `0xA1`) | ASCII `v1.0.1 2024-08-02-14:23:14` |
| KC support-feature byte (cmd `0xA2`) | `0x07` (bit meanings not traced) |

Transport is one raw-HID collection: usage page `0xFF60`, usage `0x61`, report
ID 0, 32 bytes each way — the collection the VIA driver already matches. The
device also exposes a boot-keyboard collection and a usage-page `0x8C`
collection carrying the receiver firmware channel (see below); neither carries
keymap or lighting traffic. There is no transaction id: replies are paired by
command byte and echoed addressing bytes, with timeouts — and current-layer
polling (`0xA3`, below) runs concurrently on the same channel.

## Keymap and macros

- Matrix 6×16, **4 layers** (cmd `0x11` → `[11, 04]`), 768-byte keymap buffer.
  Launcher reads it with cmd `0x12` in 28-byte chunks: request
  `[12, offHi, offLo, size]` (big-endian u16 offset), payload of BE u16 keycodes
  from byte 4, layer stride 192 bytes. This matches the VIA driver's existing
  buffer read.
- Single-key write `0x05` is `[05, layer, row, col, codeHi, codeLo]`
  (bundle-traced; not exercised here).
- Macros: count **16** (cmd `0x0C`), buffer size **1239** bytes
  (cmd `0x0D` → BE u16 `[04, D7]`), buffer read in 28-byte chunks (cmd `0x0E`).
  The whole buffer read back as zeroes — no macro data is programmed.
- Keyboard value id 3 (layout-options bitmap: `rows × ceil(cols/8)` bytes,
  per-row byte and bit reversal; payload starts at byte 3 for protocol ≥ 12 in
  Launcher's parser) and id 4 (device-config version, used by Launcher to pick
  the `v3`/`v2` definition) are bundle-traced; clean responses for this board
  were captured cleanly with command-matched filtering and returned all-zero payloads (id 4 version 0; id 3 no layout-option bits set).

## Lighting (rgb_matrix custom menu)

Lighting uses only the VIA custom-menu channel, menu 3. Runtime values read
when the lighting view opened:

| Value | Control | Runtime value |
|---|---|---|
| 1 | Brightness (range) | 255 |
| 2 | Effect (dropdown) | 10 |
| 3 | Effect speed (range) | 127 |
| 4 | Color | bytes `[240, 255]` (encoding not traced) |

Requests `[08, 03, 1..4]` are pipelined and replies can arrive out of order.
Effect options from the device definition: 0 None, 1 Solid Color, 2 Breathing,
3 Band Spiral Val, 4 Cycle All, 5 Cycle Left Right, 6 Cycle Up Down,
7 Rainbow Moving Chevron, 8 Cycle Out In, 9 Cycle Out In Dual, 10 Cycle
Pinwheel, 11 Cycle Spiral, 12 Dual Beacon, 13 Rainbow Beacon,
14 Jellybean Raindrops, 15 Pixel Rain, 16 Typing Heatmap, 17 Digital Rain,
18 Reactive Simple, 19 Reactive Multiwide, 20 Reactive Multinexus, 21 Splash,
22 Solid Splash, 23 Per Key RGB, 24 Mix PGB. Runtime effect 10 is therefore
Cycle Pinwheel. Writes would be cmd `0x07` `[07, 03, valueId, …]` plus save
(cmd `0x09`) — traced, not exercised.

## Keychron KC extensions

The `KC_*` commands share the VIA command byte space (same 32-byte report-0
channel). Identity queries answered on this board; the rest is bundle-traced
or absent:

| Cmd | Name | Behaviour |
|---|---|---|
| `0xA0` | KC_GET_PROTOCOL_VERSION | → `[A0, 02, 00, 00]` (KC protocol 2) |
| `0xA1` | KC_FIRMWARE_VERSION | → ASCII firmware string (above) |
| `0xA2` | KC_GET_SUPPORT_FEATURE | → byte 2 = `0x07` here (fake-device canned reply in the bundle uses `0x8F`) |
| `0xA3` | KC_GET_CURRENT_LAYER | Polled repeatedly while the keymap view is open (requests `[A3, 00, FF]`); direct query `[A3]` → `[A3, 00, 00]` (layer 0) |
| `0xA7` | KC_MISC_CMD_GROUP | Subcommand group (bundle-traced call sites); not observed on this board |
| `0xA8` | KC_RGB | Subcommands 1 Version, 2 SaveLedConf, 3 LedIndicationGet, 4 LedIndicationSet, 5 LedCount, 6 LedNumber, 7 GetEffect, 8 SetEffect, 9 GetLedColor, 10 SetLedColor; probe `[A8, 01]` with 500 ms timeout. **No `0xA8` traffic observed for the K3 Max** — lighting is the rgb_matrix custom menu above. The group belongs to other Keychron product lines in the same Launcher bundle |
| `0xA9` | KC_HE | Hall-effect group; not applicable (see `keychron-support.md`) |
| `0xAB` | KC_FACTORY | Subcommand 5 reads connection/DIP mode (reply byte 2: 1=USB, 2=BT, 4=2.4G), bundle-traced only |
| `0xAC` | KC_SCREEN | In enum; not observed |

## Receiver firmware channel (usage page 0x8C)

Separate from VIA. The `0x8C` collection exposes feature reports 81/82/83,
input reports 84/177, output report 178. When the settings view opened,
Launcher sent `[AA, 55, 03, FC, 01, 60, 60, …]` (magic `0xAA55`) on both the
raw report-0 channel and output report 178; report-177 replies contained ASCII
`KC NRFDM3` and a `0.0.0`-style version string. A `[B2, 00, …]` probe on the raw
channel answered `[B2, 01, '4', '4', '0', 0x0A, 01, …]`. Frame semantics beyond
the magic and ASCII strings were not traced; nothing on the keymap/lighting
path uses this channel. **Inferred:** 2.4 GHz receiver (Nordic dongle)
identification/firmware.

## Known gaps

- Writes (keycode, buffer, custom-menu set/save, macro set, keyboard-value set)
  are bundle-traced only; whether lighting writes need a following save
  (cmd `0x09`) on this firmware is untested.
- Custom-menu colour value encoding (menu 3, value 4 returned `[240, 255]`)
  was not traced to a byte-level packing.
- Keyboard-value id 3 and id 4 both returned all-zero payloads under command-matched capture; the layout-options bitmap therefore carries no set bits in the captured window (parser traced in the bundle).
- Firmware currency at observation time: keyboard `v1.0.1 2024-08-02-14:23:14` (Launcher product API lists 1.1.1 as latest for `3434:0A30`); dongle current V0.3.0 (PnP `REV_=300`), latest d.3.1 listed. No update was performed.
- Receiver-channel (`0x8C`) frames beyond the `0xAA55` magic and ASCII replies
  are unresolved, as is the `0xB2` probe reply.
- Connection-mode specifics (DIP read, Bluetooth transport) were not exercised;
  observation was over the USB composite device (`3434:D030`).
- Response buffers should only be trusted to their documented lengths: trailing
  bytes in replies contain remnants of earlier reports on this firmware.
