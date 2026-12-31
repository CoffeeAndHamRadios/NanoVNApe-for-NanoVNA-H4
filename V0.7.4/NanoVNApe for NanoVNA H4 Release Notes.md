# NanoVNApe release notes

NanoVNApe is a touch-friendly, task-based interface for the NanoVNA-H4, built on DiSlord's NanoVNA-D firmware 1.2.52 (commit `794c04b`). It is licensed under the GPL, version 3 or later.

The newest release is listed first. Each release includes everything before it, so you only need the latest files.

---

## V0.7.4 (30 December 2026)

### Fixed: infinite SWR on ZeeTK boards

- With **ZeeTK** selected, some sweeps could read infinite SWR across the whole band (reported on 900 to 950 MHz). V0.7.3 used the maker's ZeeTK settings but didn't wait as long as the maker's firmware for the synthesizer to settle at each step. It now does.
- **If you have a ZeeTK board:** update from V0.7.3 and recalibrate.
- **Si5351, MS5351 and SWC5351:** no change.

### Testing

The person who reported the problem confirmed the fix on a real ZeeTK board, using a test build with the same change. In an emulator, the synthesizer commands and waits on 900 to 950 MHz match the maker's ZK build.

### Files

| File | SHA-256 |
|---|---|
| `NanoVNApe for NanoVNA H4 V0.7.4.bin` | `2a6344b172dfdc2a69eba4d1bcb1dd913bc419123d5f5746c0f0638884130d6c` |
| `NanoVNApe for NanoVNA H4 V0.7.4.patch` | Applies to NanoVNA-D commit `794c04b`; also builds NanoVNApe for NanoVNA H V0.1.3 |
| `NanoVNApe for NanoVNA H4 V0.7.4 README.md` | Full manual |
| `NanoVNApe Companion for NanoVNA H and H4 V0.7.4.html` | Same page, renumbered |

Size: 130,776 B of flash (V0.7.3: 130,700 B). RAM unchanged.

---

## V0.7.3 (30 December 2026)

### New: ZeeTK boards

- **Settings → Synthesizer chip** has a fourth choice, **ZeeTK**, for H4 boards with the ZeeTK SJWCH5351 synthesizer and ZeeTK NE602A mixers (hardware revision 4.4_ZK, for example the Zeenko ZN401). It's also in Expert's MODE button.
- **Settings used:** the maker's own band table, from hugen79's NanoVNA-H firmware (GPL), including how it switches drive levels and sets the audio clock.
- **After flashing a ZeeTK board:** tap ZeeTK once, then recalibrate.
- **Going back is safe:** firmware without this choice reads it as SWC5351, and the maker's ZK firmware reads it as ZEETK.
- **Si5351, MS5351 and SWC5351:** same synthesizer settings as V0.7.2, and your saved choice is kept. Changing the chip now also sets the synthesizer up again at once, instead of at the next band change.

### Testing

Tested in an emulator running this firmware, not yet on a real ZeeTK board. Synthesizer frequencies, drive levels and receiver gain match the maker's ZK build from 600 Hz to 2.7 GHz.

### Files

| File | SHA-256 |
|---|---|
| `NanoVNApe for NanoVNA H4 V0.7.3.bin` | `2ea03f0715fa0fb9fecd9b6a50fdc5bad58f90c16d3f35c641f65a4dd46e30dc` |
| `NanoVNApe for NanoVNA H4 V0.7.3.patch` | Applies to NanoVNA-D commit `794c04b`; also builds NanoVNApe for NanoVNA H V0.1.2 (unchanged) |
| `NanoVNApe for NanoVNA H4 V0.7.3 README.md` | Full manual |
| `NanoVNApe Companion for NanoVNA H and H4 V0.7.3.html` | Same page, renumbered |

Size: 130,700 B of flash (V0.7.2: 130,468 B). RAM unchanged.

---

## V0.7.2 (30 December 2026)

### New: |Z| and its angle

- **R + jX screen:** |Z| and its phase angle at the marker, at the bottom right of the plot (for example "|Z| 54.0Ω  16°").
- **Smith view:** the same, beside the Z label in the marker panel.
- |Z| = √(R² + X²); the angle = atan(X / R), positive for inductive and negative for capacitive. R and X stay the main readout, since for antennas they (and SWR) say more than |Z| alone.

### Files

| File | SHA-256 |
|---|---|
| `NanoVNApe for NanoVNA H4 V0.7.2.bin` | `a4f720c7d0a3f3869ba69ea7ac403c8912f9ea006106820904f2a9fec7616ef8` |
| `NanoVNApe for NanoVNA H4 V0.7.2.patch` | Applies to NanoVNA-D commit `794c04b`; also builds NanoVNApe for NanoVNA H V0.1.2 |
| `NanoVNApe for NanoVNA H4 V0.7.2 README.md` | Full manual |
| `NanoVNApe Companion for NanoVNA H and H4 V0.7.2.html` | Same page, renumbered |

Size: 130,468 B of flash (V0.7.1: 130,180 B). RAM unchanged.

---

## V0.7.1 (29 December 2026)

### Changed: which calibration a band uses

Same rule as NanoVNApe for SAA-2N V0.5.1, plus the fix proposed there for Expert and deleted slots.

- **The rule** (the first that covers the band wins):
  1. The calibration in use, if it isn't saved in a slot, such as one just made in the wizard or in Expert.
  2. The slot you loaded by hand with **Load** in Saved cals.
  3. The narrowest saved slot. On a tie, the slot in use wins, then the lowest slot number.
- **What changes:** being in use no longer keeps a saved slot. A wide calibration that got loaded along the way (All HF, or the cable range) used to block a narrower one; now picking 40 m after All HF switches to your 40 m calibration.
- **THRU:** Cable and Ins. loss use the same order, counting only calibrations with THRU. A hand-loaded slot without THRU is skipped for them and comes back for Antenna and R + jX.
- **The hand-loaded slot** is cleared by loading another slot, finishing the wizard, saving over or deleting that slot, or calibrating, saving or recalling in Expert. It's kept in memory only, so power-off clears it too.
- **Deleting the slot in use:** its calibration keeps running as unsaved, but a hand-loaded slot that covers the band now beats it.

### Files

| File | SHA-256 |
|---|---|
| `NanoVNApe for NanoVNA H4 V0.7.1.bin` | `2c7ee429afc75e1d836f7a6263795db906b46df86e76b0ad7bb7a4493fde9cad` |
| `NanoVNApe for NanoVNA H4 V0.7.1.patch` | Applies to NanoVNA-D commit `794c04b`; also builds NanoVNApe for NanoVNA H V0.1.1 |
| `NanoVNApe for NanoVNA H4 V0.7.1 README.md` | Full manual (calibration choice in section 9) |
| `NanoVNApe Companion for NanoVNA H and H4 V0.7.1.html` | Same page as V0.7, renumbered |

Size: 130,180 B of flash (V0.7: 129,992 B). RAM unchanged.

---

## V0.7 (18 December 2026)

### New: large, high-contrast keypads

Made for anyone who finds the stock keypads hard to read. They replace the number and text keypads everywhere on the H4: NanoVNApe's Custom range and slot names, and every entry in Expert.

- **Number keypad:** double-size digits on 120 × 60 keys, the value at double size in an entry box at the top, and the frequency units spelled out as **GHz**, **MHz**, **kHz** and **Hz** (were G, M, k and x1).
- **Text keypad:** triple-size letters on 48 × 60 keys, and the name at triple size with a cursor. Long names drop to double size, then show their end.
- **Clearer keys:** solid dividers, control keys in a different shade, unused keys left blank, and a jog-switch highlight you can actually see (it was 210 grey on 230 grey).
- **Dark and Light:** the keypads follow **Settings → Theme**, in Expert too. Dark is white on near-black with an amber jog highlight; Light is black on near-white with a black jog highlight.
- Key positions and entry rules are unchanged. The NanoVNA-H build is unchanged.

### Companion

- NanoVNApe Companion now carries the release version: `NanoVNApe Companion for NanoVNA H and H4 V0.7.html`, with V0.7 in its title, footer and the header of saved S1P/S2P files. It works the same as before, and the new keypads show and respond on the computer as on the H4. From now on the Companion is numbered with each H4 release.

### Size

| | V0.6.1 | V0.7 |
|---|---|---|
| Flash (142 KB available) | 129,060 B | 129,992 B |
| RAM (data + bss) | 41,376 B | 41,376 B |

### Files

| File | SHA-256 |
|---|---|
| `NanoVNApe for NanoVNA H4 V0.7.bin` | `b88f16406b6a8abdaf09b413b9da07d8cbf1ca7f1454f43c7041779f72102e38` |
| `NanoVNApe for NanoVNA H4 V0.7.patch` | Applies to NanoVNA-D commit `794c04b`; also builds NanoVNApe for NanoVNA H V0.1 |
| `NanoVNApe for NanoVNA H4 V0.7 README.md` | Full manual (keypads in section 4) |
| `NanoVNApe Companion for NanoVNA H and H4 V0.7.html` | Same page as V0.6.1, now named with the release version (V0.7 in its title, footer and saved files) |

---

## V0.6.1 (15 December 2026)

### New: Save S1P and S2P in NanoVNApe Companion

- **Save S1P** (key P) and **Save S2P** (key T) save the sweep the H4 is showing as a Touchstone file on the computer, with the calibration applied. No SD card needed.
- S2P holds S11 and S21, with S12 and S22 written as 0, the same layout as the H4's own S2P files.
- The page pauses live updates for about a second while it reads the sweep, then fetches the screen again. It waits for the sweep in progress to finish, so a file never mixes two sweeps, and it leaves Hold or Run as it was.
- The Companion is now one page for the NanoVNA-H and H4: `NanoVNApe Companion for NanoVNA H and H4.html`. It replaces `NanoVNApe Companion for NanoVNA H4.html`.

### Fixed

- The settings flash write (coax type, start screen, theme) now reads its data byte by byte. It read the settings record as 16-bit words, which the compiler is allowed to optimise wrongly; the H's compiler warned about it. No change in behaviour was seen on the H4.

### Size

| | V0.6 | V0.6.1 |
|---|---|---|
| Flash (142 KB available) | 128,960 B | 129,060 B |
| RAM (data + bss) | 41,376 B | 41,376 B |

### Files

| File | SHA-256 |
|---|---|
| `NanoVNApe for NanoVNA H4 V0.6.1.bin` | `a7f2498c23eefb282d28892b6009ceb83a92a3ed0728ba9a2fad345f2b61917f` |
| `NanoVNApe for NanoVNA H4 V0.6.1.patch` | Applies to NanoVNA-D commit `794c04b` |
| `NanoVNApe for NanoVNA H4 V0.6.1 README.md` | Full manual |
| `NanoVNApe Companion for NanoVNA H and H4.html` | Updated: Save S1P and S2P; works with the H and H4 |

---

## V0.6 (14 December 2026)

### New: Light theme

- **Settings → Theme** switches every NanoVNApe screen between **Dark** and **Light**. It applies at once and is saved, so it comes back at power-on.
- Light uses a light grey screen with white panels, near-black text, and deeper versions of the accent colours so traces and readings stay clear on white: burnt amber for the SWR trace and main readings, deep blue for the marker and 2:1 bar, and darker green and red for good and bad readings.
- Light is easier to read in bright light or sunlight.
- Expert mode keeps DiSlord's own colours. NanoVNApe Companion shows whichever theme is on the screen.
- In Settings, the coax row is narrower and the Theme button sits beside it. With the jog switch, Theme is the last item.
- Stored in a spare byte of the existing settings record: settings saved by V0.4 to V0.5.4 read as Dark, and Expert's SAVE CONFIG keeps the theme.

### Size

| | V0.5.4 | V0.6 |
|---|---|---|
| Flash (142 KB available) | 128,388 B | 128,960 B |
| RAM (data + bss) | 41,372 B | 41,376 B |

### Files

| File | SHA-256 |
|---|---|
| `NanoVNApe for NanoVNA H4 V0.6.bin` | `d3b5e973b7850cc3e479e9474eb8a96d13ab9786db829281f3515e6be0584fe2` |
| `NanoVNApe for NanoVNA H4 V0.6.patch` | Applies to NanoVNA-D commit `794c04b` |
| `NanoVNApe for NanoVNA H4 V0.6 README.md` | Full manual |
| `NanoVNApe Companion for NanoVNA H4.html` | Unchanged from V0.5.1 |

---

## V0.5.4 (14 December 2026)

### Changed

- **SWR, marker** on the Antenna screen is back to the normal tile size, the same as the other tiles. It stays cyan. Everything else is as in V0.5.3.

### Size

| | V0.5.3 | V0.5.4 |
|---|---|---|
| Flash (142 KB available) | 128,512 B | 128,388 B |
| RAM (data + bss) | 41,372 B | 41,372 B |

### Files

| File | SHA-256 |
|---|---|
| `NanoVNApe for NanoVNA H4 V0.5.4.bin` | `6e8944e0d4993fb48648b23be79ce54540c83c2c2960cf5dcb10d4d69086d47a` |
| `NanoVNApe for NanoVNA H4 V0.5.4.patch` | Applies to NanoVNA-D commit `794c04b` |
| `NanoVNApe for NanoVNA H4 V0.5.4 README.md` | Full manual |
| `NanoVNApe Companion for NanoVNA H4.html` | Unchanged from V0.5.1 |

---

## V0.5.3 (14 December 2026)

### New: movable marker on the Antenna screen

- **◀ ▶** buttons on the Antenna SWR screen. The marker still starts on the dip and follows it every sweep; pressing either button moves it one point and stops the following, so it stays where you put it.
- While the marker is off the dip, the two right-hand tiles show **SWR, marker** (in large figures; back to normal size in V0.5.4) and **Z marker, ohm**. **SWR min** and **Dip at** stay as the band summary.
- Tap the **Dip at** tile (it shows a small "tap") to put the marker back on the dip and follow it again.
- The marker is shared with the Smith view: Smith opens where you left it, moving it on Smith carries back, and Smith's **Dip** turns following back on.
- Bottom row: Back, ◀, ▶, Smith, Hold, Save S1P, all at full-size labels.
- Z on the Antenna tiles drops its decimals when it would otherwise switch to the small font (for example 52+j37 instead of a tiny 52.0+j36.6).

### Changed: All HF

- The "Tap a band to zoom in" hint between the buttons is gone; it looked like a button. Smith, Hold and Save S1P are wider. Tapping a band cell still zooms in.

### Size

| | V0.5.2 | V0.5.3 |
|---|---|---|
| Flash (142 KB available) | 127,436 B | 128,512 B |
| RAM (data + bss) | 41,372 B | 41,372 B |

### Files

| File | SHA-256 |
|---|---|
| `NanoVNApe for NanoVNA H4 V0.5.3.bin` | `deefb0da6ca9b5e413ee34d5de545d44902e070276ef17b4a64db8a5b4134d84` |
| `NanoVNApe for NanoVNA H4 V0.5.3.patch` | Applies to NanoVNA-D commit `794c04b` |
| `NanoVNApe for NanoVNA H4 V0.5.3 README.md` | Full manual |
| `NanoVNApe Companion for NanoVNA H4.html` | Unchanged from V0.5.1 |

---

## V0.5.2 (14 December 2026)

### Fixed: Custom range under Calibrate and Antenna

- **Calibrate → Custom** now opens the keypad for START, then STOP, and runs the wizard over exactly that range. Before, it calibrated whatever sweep happened to be set, with no way to choose one in NanoVNApe.
- **Antenna → Custom** now does the same and opens the normal Antenna SWR screen over exactly that range. Before, it left NanoVNApe for Expert's sweep menu.
- Custom now works the same on all four grids (Calibrate, Antenna, Ins. loss, R + jX), and the cell reads "enter range" on each.
- A custom range picks a saved calibration like a band does. With none covering it you get the usual prompt: **Calibrate** runs the wizard over the same range, **Measure anyway** sweeps it uncorrected.
- Also fixed: on the Antenna "no calibration" prompt, **Measure anyway** for a custom range would have read past the end of the band table. It couldn't be reached before, because Antenna's Custom never got that far.
- After calibrating a custom range and saving it, you land on the Antenna screen for that range, the same as after calibrating a band. Before, you landed in Expert mode.
- Screen text: "Calibrate range" on the wizard, "Custom" on the save screen.

### Size

| | V0.5.1 | V0.5.2 |
|---|---|---|
| Flash (142 KB available) | 127,408 B | 127,436 B |
| RAM (data + bss) | 41,372 B | 41,372 B |

### Files

| File | SHA-256 |
|---|---|
| `NanoVNApe for NanoVNA H4 V0.5.2.bin` | `a14846b494516bbab435e8d9a4582298e16e2c7dca6a2d99dd245cc1708e43ce` |
| `NanoVNApe for NanoVNA H4 V0.5.2.patch` | Applies to NanoVNA-D commit `794c04b` |
| `NanoVNApe for NanoVNA H4 V0.5.2 README.md` | Full manual |
| `NanoVNApe Companion for NanoVNA H4.html` | Unchanged from V0.5.1 |

---

## V0.5.1 (13 December 2026)

### New: NanoVNApe Companion

- `NanoVNApe Companion for NanoVNA H4.html` shows the H4's screen live on a computer over USB, in Chrome or Edge on a Mac, Windows, Linux or ChromeOS computer. It's a single file you open from your disk; nothing to install.
- Click to tap the H4's screen, drag to move markers, save the screen as a PNG, zoom from 1× to fit-to-window.
- It uses NanoVNA-D's built-in remote desktop commands (`refresh`, `capture`, `touch`, `release`), so it also works on the Expert screens.
- Close NanoVNA-Saver first: only one program can use the H4's USB port at a time.
- Checked against a simulated stream in the H4's exact format, including a command echo mixed into the picture data. Not yet tested on a real H4.

### Changed

- NanoVNApe's 2 px lines (back arrows, the cancel cross and other icons) are now drawn as small filled squares. The remote desktop doesn't forward plain lines, so without this they were missing from the mirrored screen. On the H4 they look essentially the same.

### Size

| | V0.5 | V0.5.1 |
|---|---|---|
| Flash (142 KB available) | 127,284 B | 127,408 B |
| RAM (data + bss) | 41,372 B | 41,372 B |

### Files

| File | SHA-256 |
|---|---|
| `NanoVNApe for NanoVNA H4 V0.5.1.bin` | `7cdbf3b5a85d942d571ba7b5a6f6130ac6b9c0ad8c60180349a48f34f3e5f38a` |
| `NanoVNApe for NanoVNA H4 V0.5.1.patch` | Applies to NanoVNA-D commit `794c04b` |
| `NanoVNApe for NanoVNA H4 V0.5.1 README.md` | Full manual (Companion in section 14) |
| `NanoVNApe Companion for NanoVNA H4.html` | The computer screen page |

---

## V0.5 (13 December 2026)

### New: S11 phase view

- The R + jX screen has a **Phase** button. It switches the plot and tiles to the phase of S11, from -180 to +180 degrees; the button then reads **R + jX** and switches back. The choice stays until you change it.
- **Tiles at the marker:** phase in degrees, reflection coefficient (0 to 1), what the load looks like (open, short, inductive, capacitive, or matched below 0.1), and marker frequency.
- **Plot:** solid line at 0 degrees, dashed lines at ±90, inductive half on top. Where the phase wraps past ±180 the trace breaks cleanly instead of drawing a vertical line across the plot.
- **0/180** jumps the marker to the next point that looks open (0 degrees) or short (±180). Handy for trimming stubs and phasing lines.
- The R + jX screen now has six buttons: Back, marker left and right, Phase, X = 0 (0/180 in the phase view), and Save. The marker buttons are slightly narrower (54 px) to make room.

### Changed

- **X = 0** looks for the sign change in the imaginary part of the reflection coefficient rather than in X. The sign change happens at the same place, but at sharp high-impedance resonances X is very steep, and this picks the nearer sweep point more reliably. The phase view's 0/180 uses the same search.

### Size

| | V0.4 | V0.5 |
|---|---|---|
| Flash (142 KB available) | 126,176 B | 127,284 B |
| RAM (data + bss) | 41,376 B | 41,372 B |

### Files

| File | SHA-256 |
|---|---|
| `NanoVNApe for NanoVNA H4 V0.5.bin` | `a555cfb618e7ed5f72c224a6fa04789935193b2afb603c69eae4582d975a8f0a` |
| `NanoVNApe for NanoVNA H4 V0.5.patch` | Applies to NanoVNA-D commit `794c04b` |
| `NanoVNApe for NanoVNA H4 V0.5 README.md` | Full manual |

---

## V0.4 (13 December 2026)

### New: Settings screen

- The home screen's last tile is split into **Expert** and **Settings**. Each half is 156 × 63 px.
- **Synthesizer chip:** Si5351, MS5351 or SWC5351. A tap applies it and saves it immediately, replacing Expert's MODE button plus SAVE CONFIG. A note then reminds you to recalibrate.
- **Coax for cable tests:** opens the coax picker. The choice, including a custom VF, is now kept across power cycles. It's saved once when you leave the picker, not on every − or + tap, to spare the flash.
- **Start screen at power-on:** NanoVNApe or Expert.

### How settings are stored

- The chip is the firmware's own configuration setting.
- The coax type, custom VF and start screen sit in spare bytes at the end of the configuration's flash page, which stock firmware never reads.
- Saving the configuration erases that page, so NanoVNApe writes its settings back straight afterwards. That covers saves from Settings, from Expert's SAVE CONFIG, and from the `saveconfig` USB command.
- The `saveconfig` command runs outside the screen code, so that write-back programs the bytes directly and doesn't use the drawing buffer.
- `data_storage.c` gets a two-line hook after `config_save()`.

### Fixed known issues

- The coax type and custom VF are now kept across power cycles.
- The start screen can now be chosen.

### Known issues

- If stock NanoVNA-D firmware saves its configuration, the coax type and start screen go back to the defaults (RG-8X, NanoVNApe).
- Everything else listed under earlier releases still applies.

### Size

| | V0.3 | V0.4 |
|---|---|---|
| Flash (142 KB available) | 124,396 B | 126,176 B |
| RAM (data + bss) | 41,376 B | 41,376 B |

### Files

| File | SHA-256 |
|---|---|
| `NanoVNApe for NanoVNA H4 V0.4.bin` | `cdaf2471bcbfd6fd9ebc10982010ee4ad191571df9fda0ee15e67797371f6422` |
| `NanoVNApe for NanoVNA H4 V0.4.patch` | Applies to NanoVNA-D commit `794c04b` |
| `NanoVNApe for NanoVNA H4 V0.4 README.md` | Full manual |

---

## V0.3 (13 December 2026)

### New: Smith chart on the All HF screen

- The All HF screen has a **Smith** button. It shows the whole 1.8 to 30 MHz sweep on the Smith chart, with the same marker readouts as the single-band Smith view: Z, series L or C, SWR, return loss and reflection coefficient.
- The marker starts on the lowest SWR across all of HF. The marker buttons step 4 points (about 280 kHz) at a time, and **Dip** returns the marker to the overall best match.
- On a multiband antenna the trace makes one loop per resonance. Each loop's closest approach to the centre is that resonance's best match.
- **SWR** on the Smith view now returns to whichever screen opened it, the All HF screen or a band's SWR view. Before this release it always went to the band SWR view.

### Changes

- The All HF buttons are now Back, Smith, Hold/Run and Save S1P. The "tap a band to zoom in" hint sits on two lines between Hold and Save.
- With the jog switch, Smith is the first item reached on the All HF screen. The band cells follow the buttons.

### Known issues

- Everything listed under V0.2 and V0.1 known issues still applies, apart from the coax type not being kept across a power cycle, which V0.4 fixes.

### Size

| | V0.2 | V0.3 |
|---|---|---|
| Flash (142 KB available) | 124,236 B | 124,396 B |
| RAM (data + bss) | 41,372 B | 41,376 B |

### Files

| File | SHA-256 |
|---|---|
| `NanoVNApe for NanoVNA H4 V0.3.bin` | `2ce860c2fa741e5b9b7e862390501f88c7ccd49787129ecceef74b19ed17d8e8` |
| `NanoVNApe for NanoVNA H4 V0.3.patch` | Applies to NanoVNA-D commit `794c04b` |
| `NanoVNApe for NanoVNA H4 V0.3 README.md` | Full manual |

---

## V0.2 (12 December 2026)

### Rebrand

- The project is now **NanoVNApe**. It was released as V0.1 under the name NanoVNA H4 Made Easy.
- **New file names:** `NanoVNApe for NanoVNA H4 V0.2.bin`, `NanoVNApe for NanoVNA H4 V0.2.patch` and `NanoVNApe for NanoVNA H4 V0.2 README.md`.
- **Version screen:** Expert, then CONFIG → VERSION, now shows "NanoVNApe V0.2 by TheSmokinApe".
- **Menu item:** the item that returns from Expert mode is now **NANOVNAPE**. It was MADE EASY.

### New: All HF

- **Band grid:** a full-width **All HF** row at the top sweeps 1.8 to 30 MHz in one go, at 401 points (70 kHz steps). The band cells below it are now 40 px tall to make room.
- **Antenna screen:**
  - An SWR plot across HF with each ham band shaded, and a dashed 2:1 line.
  - A table of the ten HF bands (160 m to 10 m) showing the lowest SWR inside each band and the frequency where it falls. Green means 2:1 or better, amber up to 3:1, red above 3:1.
  - Tapping a band cell opens that band's normal Antenna screen, with the SWR and Smith views.
- **Calibrate:** All HF calibrates 1.8 to 30 MHz at 401 points.
- **Ins. loss and R + jX:** both work across All HF as well.

### Changes

- Your usual sweep point count now comes back whenever you leave a 401-point screen for the band grid or the home screen. That covers All HF and the Cable screens, and before this release only the Cable screens did it. It also comes back when you zoom into a band from All HF.
- 30 m is narrower than one 70 kHz step, so the All HF table also checks the point nearest each band's centre. Every band always gets a reading.

### Known issues

- **Interpolated calibration after zooming in:** if no saved slot covers the band on its own, the All HF calibration stays in use, interpolated to fit. The status bar dot turns amber to show it. A calibration made for that band is more accurate.
- **All HF covers only the ten HF bands.** Use the individual band cells above 30 MHz.
- **Speed hasn't been timed on hardware** for the 401-point All HF and Cable sweeps.
- Everything listed under V0.1 known issues still applies.

### Compatibility

- Saved calibration slots and their names carry over from V0.1, from stock NanoVNA-D, and in the other direction.
- The NanoVNA-D version number stays 1.2.52, so PC software such as NanoVNA-Saver keeps working.
- The Si5351, MS5351 and SWC5351 synthesizer setting is unchanged and is kept through flashing.

### Size

| | Stock 1.2.52 | V0.1 | V0.2 |
|---|---|---|---|
| Flash (142 KB available) | 90,636 B | 121,572 B | 124,236 B |
| RAM (data + bss) | 41,372 B | 41,372 B | 41,372 B |

### Files

| File | SHA-256 |
|---|---|
| `NanoVNApe for NanoVNA H4 V0.2.bin` | `3c54fb13e39452470b57dd5674743bb75f766dda985e73cac87dd252c2bc4d6d` |
| `NanoVNApe for NanoVNA H4 V0.2.patch` | Applies to NanoVNA-D commit `794c04b` |
| `NanoVNApe for NanoVNA H4 V0.2 README.md` | Full manual |

---

## V0.1 (11 December 2026)

This was the first named release, as **NanoVNA H4 Made Easy**. It gathered the seven development checkpoints into one build.

### Features

- **Home screen:** six tiles (Antenna, Cable, Calibrate, Ins. loss, R + jX, Expert), sized for the resistive touchscreen. The H4 boots straight into it.
- **Status bar:** calibration state (slot, interpolated, not saved, or none), the sweep range and the battery voltage, on every screen.
- **Band grid:**
  - 15 amateur band presets from 160 m to 23 cm (US allocations), plus Custom.
  - A green dot marks bands that already have a calibration.
  - Picking a band loads the calibration that covers it.
- **Antenna:**
  - SWR view with minimum SWR, dip frequency, 2:1 bandwidth and impedance at the dip.
  - Smith view with a marker readout: Z, series L or C, SWR, return loss and reflection coefficient.
- **Cable:**
  - Loss at 3.5, 14, 28, 50 and 146 MHz.
  - Length from the measured delay and a coax type list (nine types plus a custom VF).
  - Fault location by time-domain reflectometry: up to three events, typed as open, short, high Z or low Z.
- **Insertion loss:** minimum loss, its frequency, 3 dB bandwidth and loss at the marker.
- **R + jX:** R and X plotted against frequency, with a marker readout and a jump to the next X = 0 crossing.
- **Calibration wizard:** OPEN, SHORT, LOAD and THRU, one step at a time, with Back, Skip and Cancel. THRU is enforced where it's needed.
- **Save screen:** a slot picker that warns before replacing a different range.
- **Saved calibrations:**
  - Load, Save current, Rename and Delete for each slot.
  - Slot names are stored in spare flash, so slots stay compatible with stock firmware.
- **Missing calibration:** a prompt offering Calibrate or Measure anyway, with correction off rather than silently stretching a calibration made for another band.
- **Custom range:** the firmware's number keypad for START and STOP, returning to these screens afterwards.
- **Saving:** S1P and S2P files to the SD card with automatic names, staying on the same screen.
- **Navigation:** the jog switch works on every screen.
- **Expert:** opens the unchanged NanoVNA-D interface. The MADE EASY menu item comes back.
- **Version screen:** a version line.

### Fixes during development

- **The Cable tile didn't respond to taps (CP4).** It was still blocked by the "disabled tile" rule from CP1.
- **Fault location:** a one-sided transform gave long tails that hid nearby faults. It was replaced with a lowpass transform before release.
- **Slot names:** a different-range save now clears the old name explicitly, rather than relying on the save erasing the whole slot.
- **Layout:** fixed label text overflowing its space, a missing space in "Sweep 40m", mismatched font sizes on buttons, and marker buttons that looked like the Back button.

### Known issues

- **Not kept across a power cycle:** the coax type and custom VF.
- **Shared with Expert mode:** Antenna sets the global marker search mode to minimum.
- **Display:** the battery reading refreshes only when a screen redraws, and readout labels use the firmware's single small font.
- **Markers:** no hold-to-repeat on the step buttons.
- **Calibration:** no isolation step in the wizard. When every slot is full, the save screen defaults to slot 0.
- **Speed hasn't been timed on hardware** for the Smith view, the fault plot and the 401-point cable sweep.

### Files

| File | SHA-256 |
|---|---|
| `NanoVNA H4 Made Easy TheSmokinApe V0.1.bin` | `42edf00e34e452be480cd98d97f9d5d329988cf5915fb3a30c9943c9ab8d0303` |
| `NanoVNA H4 Made Easy TheSmokinApe V0.1.patch` | Applies to NanoVNA-D commit `794c04b` |
