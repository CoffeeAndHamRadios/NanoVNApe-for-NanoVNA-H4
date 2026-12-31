# NanoVNApe V0.7.4

NanoVNApe is a more user-friendly interface for the NanoVNA-H4, added on top of DiSlord's NanoVNA-D firmware.

The H4 boots into a touch-friendly home screen. Each common job (antenna check, cable test, insertion loss, impedance, calibration) is a guided task. The full NanoVNA-D interface is still one tap away as **Expert**.

| | |
|---|---|
| Version | V0.7.4 |
| Firmware file | `NanoVNApe for NanoVNA H4 V0.7.4.bin` |
| Source patch | `NanoVNApe for NanoVNA H4 V0.7.4.patch` |
| This manual | `NanoVNApe for NanoVNA H4 V0.7.4 README.md` |
| Release notes | `NanoVNApe for NanoVNA H4 Release Notes.md` |
| Computer screen | `NanoVNApe Companion for NanoVNA H and H4 V0.7.4.html` (section 14) |
| Based on | DiSlord NanoVNA-D, commit `794c04b` (9 Jul 2026), firmware 1.2.52 |
| Hardware | NanoVNA-H4 only (STM32F303, 480×320). It is not built into firmware for the NanoVNA-H (F072). |
| License | GPL version 3 or later, the same as NanoVNA-D |

---

## Contents

1. [Flashing and rollback](#1-flashing-and-rollback)
2. [Home screen](#2-home-screen)
3. [Status bar](#3-status-bar)
4. [Choosing a band or range](#4-choosing-a-band-or-range)
5. [Antenna](#5-antenna)
6. [Cable: loss, length and faults](#6-cable-loss-length-and-faults)
7. [Insertion loss](#7-insertion-loss)
8. [R + jX](#8-r--jx)
9. [Calibration](#9-calibration)
10. [Saved calibrations](#10-saved-calibrations)
11. [Expert mode](#11-expert-mode)
12. [Jog switch](#12-jog-switch)
13. [Saving data to the SD card](#13-saving-data-to-the-sd-card)
14. [NanoVNApe Companion: the screen on a computer](#14-nanovnape-companion-the-screen-on-a-computer)
15. [Building from source](#15-building-from-source)
16. [How it works](#16-how-it-works)
17. [Known limits](#17-known-limits)
18. [Hardware test checklist](#18-hardware-test-checklist)
19. [Build history](#19-build-history)

---

## 1. Flashing and rollback

1. Hold the jog switch in while turning the H4 on. The screen stays dark: that means it's in DFU mode.
2. From a computer with `dfu-util` installed (for example `brew install dfu-util` on a Mac), run:

   ```
   dfu-util -d 0483:df11 -a 0 -s 0x08000000:leave -D "NanoVNApe for NanoVNA H4 V0.7.4.bin"
   ```

3. The H4 restarts into the NanoVNApe home screen.

The file name contains spaces, so keep the quotes around it in the command. To confirm what's installed, open Expert mode, then **CONFIG → VERSION**: the screen shows the line "NanoVNApe V0.7.4 by TheSmokinApe".

**Rollback.** Flash DiSlord's release `.bin` for the H4 the same way. On a ZeeTK board (revision 4.4_ZK), use the H4 file marked **ZK** from [hugen79's NanoVNA-H releases](https://github.com/hugen79/NanoVNA-H/releases) instead, and download it before you switch.

**Saved calibrations survive flashing in both directions.** They live in a separate flash area. Slot names (section 10) are ignored by the stock firmware.

DFU mode starts the STM32's built-in bootloader, so a bad flash can always be recovered by flashing again. Never flash firmware built for the NanoVNA-H onto an H4.

### Synthesizer chip: Si5351, MS5351, SWC5351 or ZeeTK

One build works with all four. Depending on the production batch, an H4 has one of several synthesizer chips generating the test signal. That is a different chip from the STM32F303 microcontroller, which runs the firmware and is what `TARGET=F303` refers to (section 15). Every H4 has the STM32F303.

The firmware handles the synthesizer with a setting rather than a separate build. The setting changes how the firmware switches frequency bands, how strongly it drives the outputs, and the receiver gain above about 300 MHz, where the chips behave differently.

| Choice | For |
|---|---|
| **Si5351** | Si5351 boards (the default) |
| **MS5351** | MS5351 boards |
| **SWC5351** | SWC5351 boards (H4 v4.3 and later) |
| **ZeeTK** | Boards with the ZeeTK SJWCH5351 synthesizer and ZeeTK NE602A mixers: hardware revision **4.4_ZK** (for example the Zeenko ZN401) |

- **Where:** **Settings** on the home screen (section 2): tap your chip. It applies and saves at once.
- **Or in Expert mode:** **CONFIG → EXPERT SETTINGS → MORE → MODE**, where each tap steps through the four, then **SAVE CONFIG** so the choice survives a power cycle.
- **Flashing keeps it:** the setting lives in the firmware's settings memory, which flashing doesn't erase. A ZeeTK board coming from its maker's firmware shows **SWC5351** at first, so tap **ZeeTK** once after flashing.
- **Going back:** firmware without the ZeeTK choice reads it as SWC5351, and the maker's ZK firmware reads it as its own ZEETK setting.
- **Recalibrate after changing it.** Calibrations made with another setting don't apply.
- **Not sure which chip you have?** The maker's firmware shows the hardware revision under **CONFIG → VERSION**, so look before you flash. If readings above about 300 MHz look noisy or jumpy, the setting may not match the chip; try another one.

**About ZeeTK.** The settings and settling times are the maker's own, from hugen79's NanoVNA-H firmware. In an emulator, the synthesizer frequencies, drive levels and receiver gain match the maker's ZK build from 600 Hz to 2.7 GHz. On a real ZeeTK board, the settling times fixed infinite SWR on a 900 to 950 MHz sweep. Other bands have not been checked in detail on that hardware. If you calibrated with V0.7.3, recalibrate.

---

## 2. Home screen

| Tile | Opens |
|---|---|
| **Antenna** | SWR, dip frequency, 2:1 bandwidth and impedance, plus a Smith chart (section 5) |
| **Cable** | Cable loss, length and distance to fault (section 6) |
| **Calibrate** | The step-by-step calibration wizard and the saved calibrations (sections 9 and 10) |
| **Ins. loss** | Loss through a device between CH0 and CH1 (section 7) |
| **R + jX** | Resistance and reactance against frequency (section 8) |
| **Expert** | The unchanged NanoVNA-D screen and menus (section 11). Half-height, sharing the last tile with Settings. |
| **Settings** | Synthesizer chip, coax type, theme and start screen (below). Half-height, under Expert. |

Every button and tile is at least 44 px, sized for the resistive touchscreen. The one exception is the band cells, which are 40 px tall (and 110 px wide) to make room for the All HF row. A tile or button highlights while it's pressed and acts when you release it.

---

### Settings

| Setting | Choices | Notes |
|---|---|---|
| **Synthesizer chip** | Si5351, MS5351, SWC5351, ZeeTK | The firmware's own chip setting (section 1). Tapping one applies it and saves it immediately. The note underneath turns amber after a change: recalibrate, because existing calibrations were made with the old setting. |
| **Coax for cable tests** | The coax list from section 6, or a custom VF | Opens the same coax picker as the Cable screens. The choice is saved when you leave the picker, not on every − or + tap. |
| **Theme** | Dark or Light | The button beside the coax row shows the current theme; tap it to switch. It changes every NanoVNApe screen at once and is saved straight away. Light is easier to read in bright light or sunlight. The number and text keypads follow it too, in Expert as well (section 4). Expert's other screens keep DiSlord's own colours. |
| **Start screen at power-on** | NanoVNApe or Expert | Expert starts on the stock NanoVNA-D screen. The **NANOVNAPE** menu item still brings you here. |

**Where they're stored.** The chip setting is part of the firmware's normal saved configuration. The coax type, theme and start screen are kept in spare bytes at the end of the same flash page, which stock firmware never reads. Each time the configuration is saved (from Settings, from Expert's SAVE CONFIG, or the `saveconfig` USB command), NanoVNApe writes its settings back straight afterwards. If stock firmware saves the configuration, they're lost and NanoVNApe goes back to its defaults: RG-8X, Dark theme and NanoVNApe start screen. Settings saved by V0.4 to V0.5.4 read as Dark.

---

## 3. Status bar

Every NanoVNApe screen has the same strip across the top.

- **Left: calibration state.**

  | Dot | Text | Meaning |
  |---|---|---|
  | Green | "CAL slot N" | Slot N is in use and covers the sweep exactly |
  | Amber | "CAL slot N" | The calibration covers the sweep, but its points are interpolated to fit |
  | Green or amber | "CAL not saved" | A calibration is in use but isn't stored in a slot |
  | Red | "NO CAL" | Correction is off |
  | (none) | "CAL in progress" | The wizard is running |

- **Middle:** the current sweep range.
- **Right:** battery voltage. It refreshes when the screen redraws (after each sweep on the measurement screens).

---

## 4. Choosing a band or range

Antenna, Calibrate, Ins. loss and R + jX all start from the **band grid**.

**All HF** is the full-width row at the top. It sweeps 1.8 to 30 MHz in one go, at 401 points. See section 5 for what the Antenna screen shows for it.

**The 15 bands**, below it:

| | | | |
|---|---|---|---|
| 160 m | 80 m | 60 m | 40 m |
| 30 m | 20 m | 17 m | 15 m |
| 12 m | 10 m | 6 m | 2 m |
| 1.25 m | 70 cm | 23 cm | **Custom** |

The band edges are US allocations; 60 m covers the channel block from 5.330 to 5.405 MHz.

**Sweep.** Picking a band sweeps the band plus a margin of one sixth of the band's width on each side. If the calibration doesn't extend that far, the margins are trimmed to stay inside the calibrated range. All HF has fixed edges, 1.8 and 30 MHz, with no margins.

**All HF and point count.** All HF always uses 401 points (70 kHz steps): at 101 points the steps would be wider than the whole 30 m band, and a dip could fall between points. Your usual point count comes back when you return to the band grid or home screen, or tap a band to zoom in.

**Green dot.** A band (or All HF) with a green dot already has a saved calibration that covers it. On the Ins. loss grid, the dot only appears when that calibration includes THRU.

**Custom** works the same on every grid. It opens the number keypad for **START**, then **STOP**, then carries on in NanoVNApe. Type the number and finish it with the unit key: **MHz** (3.5 then MHz is 3.5 MHz), **kHz**, **GHz** or **Hz**. Cancelling either keypad goes back to the grid. If STOP is below START the two are swapped; equal values go back to the grid.

### The keypads

The number keypad and the text keypad (slot and file names) are redrawn for easier reading. The same keypads are used everywhere they appear: NanoVNApe's Custom range and slot names, and every number or name entry in Expert.

- **Entry box at the top.** The label (START, NAME, and so on) sits above what you're typing. Numbers are shown at double size with the usual grouping gaps; all 12 characters fit. Names are shown at triple size with a cursor; a long name drops to double size, and past about 31 characters the box shows the end of the name.
- **Big keys.** Number keys are 120 × 60 pixels with double-size digits; text keys are 48 × 60 with triple-size letters. Solid 4 px dividers separate the keys.
- **Units spelled out** on the frequency keypad: **GHz**, **MHz**, **kHz**, **Hz** instead of G, M, k and x1. The other keypads keep their unit symbols (m, µ, n, p, %, Enter).
- **Control keys stand out:** unit keys, backspace and Enter use a slightly different shade. Unused keys have no face, so they don't look tappable.
- **Theme.** The keypads follow **Settings → Theme**. Dark: white on near-black, with the jog switch's key in amber. Light: black on near-white, with the jog switch's key in black with white text.
- Key positions and how entry works are unchanged.

| Grid | After STOP |
|---|---|
| Calibrate | The calibration wizard runs over exactly that range, then you save it to a slot like any band |
| Antenna | The Antenna SWR screen, swept over exactly that range (no margins) |
| Ins. loss, R + jX | Those screens, swept over exactly that range |

A custom range picks its calibration the same way a band does (below), and with none you get the usual prompt. The range is shown in the status bar and on the prompt; screens that name a band say "Range" or "Custom" instead.

**Picking a calibration automatically.** When you pick a band, a custom range, All HF or Cable, the first of these that covers it wins:

1. **The calibration in use, if it isn't saved in a slot:** for example one you've just made in the wizard or in Expert. It beats every slot, even a narrower one. A wizard calibration you've just saved is also used for the measurement that opens straight afterwards; after that it's an ordinary slot.
2. **The slot you loaded by hand** with **Load** in Saved cals (section 10).
3. **The saved slot with the narrowest range.** On a tie, the slot already in use wins, then the lowest slot number.

Being in use doesn't keep a saved slot on its own. So a wide calibration that got loaded along the way (All HF, or the cable range) no longer blocks a narrower one: pick 40 m after All HF and your 40 m calibration is used, if you have one.

**THRU.** Cable and Ins. loss follow the same order, but only calibrations with THRU count. A hand-loaded slot without THRU is skipped for them, and comes back for Antenna and R + jX.

**The hand-loaded slot** stays chosen until you load another slot, finish the wizard (even if you then tap Don't save), save over or delete that slot, or calibrate, save or recall in Expert. Picking a band it doesn't cover, or using Cable, doesn't clear it: it's used again on the next band it covers. It isn't kept through power-off, and nothing on screen marks it.

**No calibration covers the band.** You get a prompt with two choices:

- **Calibrate**, which runs the wizard for that band.
- **Measure anyway**, which turns correction off and shows NO CAL. It deliberately does not stretch a calibration made for another band. Insertion loss has no "Measure anyway" option, because it can't work without a THRU calibration.

---

## 5. Antenna

Connect the antenna (or its feedline) to **CH0** and pick a band. The calibration needs OPEN, SHORT and LOAD; THRU isn't needed.

### SWR view

**Readout tiles**

| Tile | Meaning |
|---|---|
| **SWR min** | The lowest SWR in the sweep |
| **Dip at, MHz** | Where that lowest SWR falls |
| **2:1 BW, kHz** | The bandwidth over which SWR is 2:1 or better. A ">" prefix means it runs off the edge of the sweep; "none" means SWR never gets down to 2:1. |
| **Z at dip, ohm** | Impedance at the dip, as R ± jX. Decimals are dropped when the value would otherwise need the small font. |

**Plot**

- The band itself is shaded. The margins on either side are not.
- A dashed line marks SWR 2:1. A cyan bar spans the 2:1 bandwidth; its ends are where the SWR curve crosses 2:1.
- A triangle marks the dip.
- The scale tops out at 3, 6 or 11, depending on the minimum SWR.

**Marker.** The screen opens with the marker on the dip, and it follows the dip on every sweep. Press **◀** or **▶** to move it yourself: each press moves one point (1% of the sweep when there are more than 100 points), and the marker then stays where you put it.

- The plot shows it as a dotted line with a ring on the SWR curve and its frequency at the top.
- **SWR min** and **Dip at** stay as the summary of the band, and the triangle still marks the dip.
- The other two tiles change to **SWR, marker** (in cyan) and **Z marker, ohm**.
- **Dip at** shows a small "tap": tap the tile to put the marker back on the dip and have it follow the dip again. With the jog switch, the tile is the last item in the focus order.
- **Smith** opens on the same marker. Moving the marker on the Smith chart also moves it here, and Smith's **Dip** button turns following back on.
- Picking a band again starts with the marker on the dip.

**Buttons:** Back (to the band grid), **◀**, **▶**, **Smith**, **Hold/Run** (pauses or resumes the sweep), **Save S1P**.

The tile says "Dip at", not "Resonant", on purpose. Through a feedline, the lowest-SWR point and the X = 0 point are generally not the same frequency. Use R + jX (section 8) to find X = 0.

### Smith view

- **Chart:** resistance circles at 0.2, 0.5, 1, 2 and 5, the matching reactance arcs, and a dashed cyan circle marking SWR 2:1.
- **Marker panel:** frequency, Z (with |Z| and its angle on the label line, for example "|Z| 54.0Ω 16°"), the equivalent series L or C ("Reactance: resistive" when |X| is under 0.5 ohm), SWR, return loss, and reflection coefficient as magnitude and angle.
- **Buttons:** Back, **SWR**, marker left and right (solid triangles), **Dip** (puts the marker back on the dip), **Save**.
- **SWR** returns to the screen you came from: a band's SWR view, or the All HF screen. From a band, the marker is shared with the SWR view (see above).
- **Marker steps:** one point per tap, or 1% of the sweep when there are more than 100 points.

**Reflection coefficient (Γ)** is the reflected wave divided by the incident wave. Its magnitude runs from 0 (a perfect 50 ohm match, at the centre of the chart) to 1 (total reflection, at the outer edge). The angle gives the position around the chart.

- SWR = (1 + |Γ|) / (1 − |Γ|)
- Return loss = −20·log₁₀|Γ|
- The 2:1 circle is |Γ| = 1/3.

---

### All HF view

Pick **All HF** on the Antenna grid. It needs a calibration covering 1.8 to 30 MHz; if there isn't one, the prompt offers **Calibrate**, which runs the wizard over that range at 401 points.

- **Plot:** SWR from 1.8 to 30 MHz on a fixed 1 to 4 scale. Each HF ham band is shaded, so you can see which dips land inside a band. A dashed line marks 2:1.
- **Band table:** ten cells, one for each HF band from 160 m to 10 m. Each shows the lowest SWR inside that band and the frequency where it falls.
  - The SWR is **green** at 2:1 or better, **amber** up to 3:1, and **red** above.
  - 30 m is narrower than one 70 kHz step, so it may contain no sweep point at all. Each band also checks the point nearest its centre, so it always gets a reading.
- **Tap a band cell** to zoom in (the screen used to print this as a hint between the buttons; V0.5.3 removed it): the normal Antenna screen (SWR and Smith views) opens for that band, at your usual point count. If no calibration covers that band on its own, the All HF calibration is used if it's still loaded, and the status bar dot turns amber because its points are interpolated.
- **Smith** shows the whole 1.8 to 30 MHz sweep on the Smith chart (the same Smith view as section 5). The marker starts on the lowest SWR across all of HF, and the marker buttons step 4 points (about 280 kHz) at a time. On a multiband antenna the trace makes a loop for each resonance; each loop's closest approach to the centre is that resonance's best match. **SWR** comes back to the All HF screen.
- **Buttons:** Back (to the band grid), **Smith**, Hold/Run, Save S1P.

All HF works on the Ins. loss and R + jX grids too: you get those screens across 1.8 to 30 MHz at 401 points.

---

## 6. Cable: loss, length and faults

### Calibration for cable tests

- The cable tests use a fixed sweep: **0.5 to 200.5 MHz with 401 points** (0.5 MHz steps). Your previous point count is restored when you leave the Cable screens.
- They need a saved calibration over that range that includes **THRU**.
  - If there isn't one, you get a prompt and **Calibrate** runs the wizard with that range and point count. THRU can't be skipped.
  - Have a short barrel or jumper ready.

### Coax type

Tap the **Coax** tile on either cable screen, or the coax row in Settings, to choose the cable. The choice is remembered across power cycles. The velocity factor (VF) sets how delay converts to length.

| Type | VF | | Type | VF |
|---|---|---|---|---|
| RG-58 | 0.66 | | LMR-240 | 0.84 |
| RG-8X | 0.78 | | LMR-400 | 0.85 |
| RG-213 | 0.66 | | Belden 9913 | 0.84 |
| RG-174 | 0.66 | | LDF4-50 (1/2" Heliax) | 0.88 |
| RG-316 | 0.70 | | **Custom** | 0.50 to 0.99, set with − and + |

### Loss and length (cable from CH0 to CH1)

**Readouts**

| Readout | Meaning |
|---|---|
| **Length** | In metres (large) and feet: delay × speed of light × VF |
| **Delay, ns** | Taken from the slope of the measured phase across the whole sweep |
| **Loss, dB** | At 3.5, 14, 28, 50 and 146 MHz, plus a loss plot across the sweep with faint guide lines at those five frequencies |

**Warnings**

- "No signal on CH1" appears when most points show more than 40 dB loss.
- The length reads **"too long"** when the phase changes too fast between points to measure reliably. That happens beyond about 1 µs of delay, roughly 200 m of solid-PE coax.

**Buttons:** Back, Hold/Run, **Faults**, **Save S2P**.

The length is only as accurate as the VF. Real cable often differs from the nominal figure by a few percent; use the custom VF to match a cable whose length you've measured. Loss figures include mismatch loss.

### Faults (cable on CH0 only)

Leave the far end open or shorted to see where the cable ends. Leave the antenna connected if you only want to look for faults along the line.

- **Plot:** reflection in dB (0 to −40) against distance in metres.
- **Events:** the three largest reflections above −30 dB are labelled on the plot with their distance.
  - The largest fills the tiles: distance, its type and its return loss.
  - The other two are listed under the plot.
- **Reflection types:**

  | Type | What it is |
  |---|---|
  | Open or short | A strong reflection: return loss under 10 dB |
  | High Z or low Z | A smaller bump: for example a poor connector, a crushed section or water ingress |

- **Range** steps through 10, 25, 50, 100 and 200 m. It stops at the longest distance this sweep can measure: about 198 m at VF 0.66, or 234 m at VF 0.78.
- **Resolution** is about 0.6 m at VF 0.66: two faults closer together than that merge into one peak.
- **Buttons:** Back (to Cable), Range, Hold/Run, **Save S1P**.

---

## 7. Insertion loss

Put the device under test between **CH0 and CH1**: for example a filter, attenuator, duplexer or cable. Pick a band, or Custom.

The calibration needs **THRU** over the range. If there isn't one, **Calibrate** runs the wizard with THRU required, then comes straight back to this screen.

**Readout tiles**

| Tile | Meaning |
|---|---|
| **Min loss, dB** | The lowest loss in the sweep |
| **At, MHz** | Where that lowest loss falls |
| **3 dB BW, kHz** | The width where loss is within 3 dB of the minimum. A ">" prefix means it runs off the edge of the sweep. |
| **At marker, dB** | Loss at the marker |

**Plot**

- Loss in dB, with 0 at the top. The scale is set automatically between 1 and 100 dB.
- A cyan bar marks the 3 dB bandwidth.
- A dotted line with a frequency label marks the marker.

**Buttons:** Back, marker left and right, **Hold/Run**, **Save S2P**.

---

## 8. R + jX

Connect to **CH0**. The calibration needs OPEN, SHORT and LOAD; without one you can calibrate first, or measure uncorrected.

**Readout tiles (at the marker)**

| Tile | Meaning |
|---|---|
| **R, ohm** | Resistance |
| **jX, ohm** | Reactance, always with its sign |
| **Series L or C** | The equivalent inductance or capacitance. It reads "Reactance ~0" near zero. |
| **Marker, MHz** | The marker frequency |

**Plot:** R (amber) and X (cyan) on one axis that is symmetric about zero. The scale steps through ±10, 25, 50, 100, 250, 500 and 1000 ohms. At the bottom right of the plot, **|Z|** and its **angle** at the marker, for example "|Z| 54.0Ω  16°".

**|Z| and angle.** |Z| = √(R² + X²) is the impedance magnitude, and the angle = atan(X / R) is its phase: positive for inductive, negative for capacitive, 0 when purely resistive. Handy for chokes, transformers and data sheets that quote |Z|. For antennas, R and X (and SWR) say more: 50 + j0, 30 + j40 and 0 + j50 ohm all have |Z| = 50 ohm, but their SWR on a 50 ohm line is 1.0, 3.0 and infinite.

**X = 0** moves the marker to the next frequency where the reactance crosses zero, and wraps back to the start of the sweep after the last one. That is the true resonance at the calibration plane.

**Buttons:** Back, marker left and right, **Phase**, **X = 0**, **Save** (an S1P file).

### Phase view

**Phase** switches the same screen to S11 phase; the button then reads **R + jX** and switches back. The view you pick stays chosen until you switch it, also when you change band.

| Tile | Meaning |
|---|---|
| **Phase, deg** | Phase of the reflection coefficient, from -180 to +180 degrees |
| **Refl. coeff** | Size of the reflection coefficient, 0 to 1 |
| **Looks like** | What the load looks like at the marker: **open** (within 20 degrees of 0), **short** (within 20 degrees of ±180), **inductive** (above 0), **capacitive** (below 0), or **matched** when the reflection coefficient is under 0.1 and the phase means little |
| **Marker, MHz** | The marker frequency |

**Plot:** phase from +180 (top) to -180 (bottom), with a solid line at 0 and dashed lines at ±90. The top half is inductive and the bottom half capacitive. Where the phase passes ±180 it wraps from the bottom edge to the top edge; the trace just breaks there, with no vertical line.

**0/180** moves the marker to the next point where the phase crosses 0 (looks open) or wraps at ±180 (looks short). These are the same frequencies as X = 0, because the reactance changes sign exactly where the phase does, so both buttons use the same search.

**Use: cutting a stub or phasing line.** With the far end open, a quarter-wave line looks like a short at the input, so the phase wraps through ±180 at the frequency it's cut for; a half-wave line looks open, 0 degrees. Trim until **0/180** lands where you want it.

---

## 9. Calibration

### Starting the wizard

- From the **Calibrate** tile, pick a band, **All HF** (1.8 to 30 MHz at 401 points), or **Custom** to type in a START and STOP frequency.
- Any prompt that offers **Calibrate** also starts it, already set up for that task.

### Steps

1. **OPEN** on CH0
2. **SHORT** on CH0
3. **LOAD** on CH0
4. **THRU**: CH0 joined to CH1 with a short barrel

Each step shows a connection sketch and one instruction.

- **Measure** shows "Measuring..." while it runs, then moves to the next step.
- **Back** goes back one step so you can redo it.
- **Skip** appears on THRU for antenna and R + jX work. It's hidden when THRU is required (Cable and Ins. loss).
- **Cancel (X)** leaves the wizard. If you had already measured something, it reloads the slot that was in use before you started.

The wizard measures with the same firmware routines as the Expert CALIBRATE menu, so the results are identical.

### Save screen

- It shows the band, range, number of points and which standards were measured.
- **Choosing a slot:** step through slots with the arrows.
  - The default is a slot that already holds this exact range; failing that, the first empty slot; failing that, slot 0.
  - Each slot is labelled **slot is empty**, **updates ...** (same range) or **replaces ...** in red (different range).
  - Updating a named slot keeps its name.
- **Save** stores the calibration and goes straight to the measurement it was made for.
- **Don't save** keeps the calibration in use without storing it; the status bar shows "CAL not saved".

---

## 10. Saved calibrations

On the Calibrate band grid, tap **Saved** (top right).

### The list

- One cell per slot, 0 to 6.
- Each cell shows the name (or "Slot N"), then the range, point count, and "THRU" if the calibration includes it.
- The slot in use has a green border and dot. The last cell shows what's in use now.

### Slot screen

- **Load:** makes this slot the calibration in use, and the one NanoVNApe picks for every band it covers, ahead of narrower slots (section 9).
- **Save current:** stores the calibration in use here.
  - Over a different range, you're asked to confirm first, and the name is cleared.
  - Over the same range, the name is kept.
- **Rename:** opens the text keypad, up to 18 characters.
- **Delete:** asks first, then erases just this slot. If it was the slot in use, that calibration stays loaded and shows as "not saved". If a slot you loaded by hand also covers the band, that one is used instead.
- Buttons that don't apply are greyed out. On an empty slot, only Save current works.

### Names and compatibility

- Names are stored in spare bytes at the end of each slot (32 of the 132 that are free). The stock firmware never reads them, so slots stay interchangeable with Expert mode and stock NanoVNA-D.
- A slot saved from Expert mode or stock firmware loses its name.
- Renaming rewrites the slot's last 2 KB flash page. If power is lost during those few milliseconds, that slot shows as empty; the other slots are unaffected.

---

## 11. Expert mode

The **Expert** tile drops into the normal NanoVNA-D screen with all its menus unchanged. To return, use **NANOVNAPE**, the first item in the main menu.

Settings that NanoVNApe changes show up in Expert mode too:

- the sweep range and points,
- the traces,
- the marker search mode (set to minimum by Antenna) and marker tracking.

Expert's number and text keypads use NanoVNApe's large keypads (section 4), in the colours of the NanoVNApe theme.

---

## 12. Jog switch

On every NanoVNApe screen:

- Up and down move a highlight between the buttons.
- Pressing in activates the highlighted button.
- The first move highlights the first item.
- Greyed-out buttons are skipped.

---

## 13. Saving data to the SD card

The Save buttons write a file with an automatic date-and-time name, `VNA_yymmdd_hhmmss`:

| Screen | Format |
|---|---|
| Antenna, R + jX, Faults | `.s1p` |
| Cable loss and length, Insertion loss | `.s2p` |

After saving you stay on the same screen. With no card inserted you get "Fail write", and the screen is redrawn.

---

## 14. NanoVNApe Companion: the screen on a computer

`NanoVNApe Companion for NanoVNA H and H4 V0.7.4.html` shows the H4's screen live on a computer, over the USB cable. Clicking the picture taps the H4's screen. It works on the NanoVNApe screens and on the Expert screens. The same page works with NanoVNApe for the NanoVNA-H and tells the two apart by screen size.

It's a single HTML file with nothing to install and no internet connection needed. Keep it anywhere, such as your Desktop, and copy it to other computers if you like.

### What you need

- **Browser:** Chrome or Edge, on a Mac, Windows, Linux or ChromeOS computer. Opera works too. Safari, Firefox and browsers on iPhone or iPad can't reach USB serial devices; the page says so if you open it in one. Android isn't supported yet.
- **Opening it:** double-click the file, or drag it into a Chrome window. Opened from your own disk it can use USB. It won't work inside a hosted preview or a sandboxed web page.
- **Windows 10 and 11:** no driver needed. **Linux:** your user may need to be in the `dialout` group.
- **Firmware:** NanoVNApe V0.5.1 or later for a complete picture. Older versions mirror too, but the back arrows and a few icons are missing.
- **USB cable:** one that carries data, not a charge-only cable.

### Using it

1. Plug in the H4 and turn it on.
2. Close NanoVNA-Saver or any other program using the H4. Only one program can use the port at a time.
3. Open the page in Chrome and click **Connect**. Pick the H4 from the list; it usually shows as "STM32 Virtual ComPort" or "ChibiOS/RT Virtual COM Port". If it isn't listed, Option-click (Mac) or Alt-click **Connect** to list every serial port.
4. The whole screen loads (about half a second), then follows the H4 live.
5. Click to tap. Dragging works too, for example to move a marker on the Expert screens.
6. Click **Disconnect** when you're done, before unplugging. That turns the live updates off on the H4.

| Control | What it does |
|---|---|
| **Connect / Disconnect** | Opens or closes the USB link |
| **Refresh screen** (`R`) | Fetches the whole screen again, if the picture ever looks wrong |
| **Save PNG** (`S`) | Saves the screen as a 480 × 320 PNG named with the date and time |
| **Save S1P** (`P`) | Saves the sweep the H4 is showing as a Touchstone S1P file (S11), calibration applied |
| **Save S2P** (`T`) | The same as an S2P file: S11 and S21, with S12 and S22 written as 0, as the H4's own S2P files do. S21 needs a THRU calibration, so use it on the Cable and Ins. loss screens. |
| **1× 1.5× 2× Fit** (`1`, `2`, `F`) | Zoom. Fit fills the window. The picture stays sharp at any size. |
| **Show taps** | Draws a ring where you click |

The side panel shows updates per second, data rate, taps sent, and resyncs (see below), plus an activity log.

### How it works

- It uses the remote desktop feature that's already in NanoVNA-D. The page sends `refresh on`, and from then on the H4 sends each piece of the screen it draws over USB as well as to its own display.
- At the start, and on **Refresh screen**, the page sends `capture`, the same command PC programs use to take a screenshot, to get the whole screen at once.
- **Save S1P / S2P** pauses the live updates for about a second, sends `cal` (it runs only between sweeps, so what follows is one whole sweep), then reads the sweep with the stock commands `frequencies`, `data 0` and `data 1`. It writes the file with the date and time in its name, fetches the whole screen again and resumes. It doesn't change Hold or Run. This is the same data as the H4's own Save buttons, but saved on the computer, so no SD card is needed. In Expert with time domain turned on, the file holds the transformed data, as in NanoVNA-Saver.
- A click sends `touch x y` and `release x y`. The H4 handles these exactly like a finger on the screen, in screen pixels, so touch calibration doesn't matter.
- **Resyncs:** while a tap is being processed, the H4 echoes the command into the stream. Occasionally that lands in the middle of a piece of screen. The page spots it and skips it. At worst one small area looks wrong until it's next redrawn, or until you press **Refresh screen**.
- **Why V0.5.1:** the remote desktop only forwards filled areas, text and bitmaps, not lines. V0.5.1 draws NanoVNApe's 2 px lines (back arrows, the cancel cross and other icons) as small filled squares so they're forwarded too. On the H4 they look essentially the same.

### Limits

- **The jog switch** has no remote command. Click the on-screen buttons instead.
- **Speed:** while connected, every screen update also goes out over USB, so the H4 redraws a little more slowly. Disconnect when you don't need the mirror.
- **Lost link:** if the cable is pulled while connected, live updates stay on in the H4 until it notices the USB link is gone. Reconnecting just carries on.
- **Not tested on an H4 yet:** the page has been checked against a simulated stream in the H4's exact format (picture, touch commands, a mixed-in echo, and a refresh while updates were running), but not on real hardware.

---

## 15. Building from source

```
git clone https://github.com/DiSlord/NanoVNA-D.git
cd NanoVNA-D
git checkout 794c04b
git submodule update --init --recursive
git apply "NanoVNApe for NanoVNA H4 V0.7.4.patch"
export TARGET=F303
make
```

The output is `build/H4.bin`. The same patch, built without `TARGET=F303`, gives NanoVNApe for NanoVNA H V0.1.2; the large keypads are H4 only.

- **`TARGET=F303`** selects the H4's STM32F303 microcontroller. It has nothing to do with the synthesizer chip, which is a setting (section 1). Leaving it out builds firmware for the NanoVNA-H, which won't run on an H4.
- **Toolchain:** arm-none-eabi-gcc 13.2.1.
- **Reproducibility:** I checked that the patch applies cleanly to a fresh clone at that commit. The build matches the delivered `.bin` byte for byte, except the build-time stamp on the version screen.
- **On a Mac:** the toolchain is available through Homebrew (`gcc-arm-embedded`), and Apple Silicon works natively.

### Files the patch changes

| File | Change |
|---|---|
| `simple_ui.c` | **New.** All NanoVNApe screens and logic. Included from `ui.c` so it can use that file's own functions. |
| `ui.c` | NanoVNApe registered as a UI mode, the **NANOVNAPE** menu item, the hook that brings the number keypad back to NanoVNApe, the text keypad entry for slot names, and the large keypads (H4) |
| `plot.c` | NanoVNApe is told after each completed sweep, so it can update its screens |
| `main.c` | Boots into NanoVNApe, and adds the NanoVNApe line to the version screen |
| `si5351.c`, `si5351.h` | The ZeeTK settings table and choice (`__BAND_MODE_ZEETK__`, H4 only). The other chips' code paths send the same commands as before |
| `nanovna.h` | The `__SIMPLE_UI__` feature switch (H4 only), `NANOVNAPE_VERSION`, and three function declarations |
| `data_storage.c` | After `config_save()`, calls NanoVNApe to write its settings back into the spare end of the config page |

All of it is enabled by `__SIMPLE_UI__`, which is defined for the F303 (H4) build only. Turning that switch off gives back the stock firmware. Inside the source, the code keeps its working name (`simple_ui.c`, `__SIMPLE_UI__`, functions starting `sui_`) so the patch stays small.

The NanoVNA-D version number (1.2.52) is left unchanged on purpose: PC programs such as NanoVNA-Saver read it to work out which commands the firmware supports. The NanoVNApe version is a separate line on the version screen.

### Size

| | Stock 1.2.52 | NanoVNApe V0.7.4 |
|---|---|---|
| Flash used by code (142 KB available) | 90,636 B | 130,776 B (about 14 KB left) |
| RAM, data + bss (40 KB) | 41,372 B | 41,376 B (+4 bytes) |

---

## 16. How it works

**Drawing**

- NanoVNApe takes over the whole screen by setting the stock plot area to zero. The sweep keeps running in the background.
- The plots are drawn in vertical strips through the firmware's existing 4 KB drawing buffer, so there's no frame buffer, no flicker and no extra RAM.
- Sweep updates repaint only the values and the plots, not the frames around them.

**Smith grid.** Each pixel's distance to every grid circle is worked out on the fly using a property of the Smith chart, with no square roots. That costs about one division per pixel.

**Cable delay.** A least-squares fit of the phase slope across the whole sweep, with the points spaced evenly in frequency.

**Fault location**

- A lowpass time-domain transform of the S11 data. The sweep's 0.5 MHz steps start at 0.5 MHz, so the readings line up in time.
- The firmware fills in the reading at 0 Hz by extrapolating from the first two points, and tapers the data smoothly to zero at the top frequency.
- Peaks are located more precisely than one plot column by fitting a curve across the top of each peak. Each peak is then labelled open or short (or high Z or low Z) by whether its reflection is positive or negative.
- Small bumps within 1.5 m of a much larger reflection, more than 20 dB weaker, are ignored: the processing itself creates those beside every big peak.
- The results for each plot column are kept in spare space at the end of the drawing buffer.

**Calibration.** The wizard calls the firmware's own routines for measuring each standard and for finishing the calibration. Saving uses the firmware's own save routine. Slot names are written to the spare bytes at the end of each slot.

---

## 17. Known limits

**Settings and stock firmware**

- The coax type, theme and start screen go back to their defaults (RG-8X, Dark, NanoVNApe) if stock NanoVNA-D firmware saves its configuration.

**Settings shared with Expert mode**

- Antenna sets the global marker search mode to minimum, and Expert mode sees that.

**Display**

- The battery reading only refreshes when the screen redraws.
- Readout labels use the firmware's one small bold font. A mid-size font would cost a few KB of flash.

**Markers**

- They step one tap at a time, with no hold-to-repeat.

**Bands and ranges**

- The band presets are US allocations only.
- The cable tests use a fixed 0.5 to 200.5 MHz range, and All HF a fixed 1.8 to 30 MHz range.
- The All HF table only covers the ten HF bands. Above 30 MHz, use the individual band cells.

**Calibration**

- The wizard doesn't offer isolation; use the Expert menu for that.
- When every slot is full and none matches, the save screen defaults to slot 0. The red "replaces" label is the safeguard.
- Calibrating, saving or recalling over USB (from a PC program) doesn't clear the hand-loaded slot; only NanoVNApe's own buttons and Expert's menus do.
- Nothing on screen shows which slot is the hand-loaded one.

**Measurement**

- The plots assume an evenly spaced (linear) frequency sweep, which is what every NanoVNApe screen sets.

**Speed (not yet timed on hardware)**

- The Smith view, fault plot, and the 401-point Cable and All HF sweeps do the most work. If any of them lag, it's straightforward to update them less often or plot fewer points.

---

## 18. Hardware test checklist

**Basics**

1. It boots to the home screen with calibration state, sweep span and battery voltage in the status bar.
2. All six tiles respond, and the jog switch moves through them.
3. Expert, then **NANOVNAPE** in the menu, comes back to the home screen.

**Calibration and slots**

4. Calibrate one band (OPEN, SHORT, LOAD, Skip THRU) and save it to an empty slot. That band now has a green dot.
5. Calibrate the same band again: the save screen defaults to the same slot and says "updates".
6. Cancel the wizard part-way through: the previous slot comes back.
7. Saved: rename a slot, power-cycle the H4, and check the name is still there.
8. Load a slot, pick a band it covers, and check the status bar shows that slot.
9. Delete a test slot, then check that Expert, RECALL shows it empty too.

**Antenna**

10. Readouts update live, and match Expert mode with a marker on the minimum.
11. In Smith view, Z and L or C at the marker match Expert mode's marker readout.
11a. Press ▶ a few times: the marker leaves the dip and stays there across sweeps, and the tiles show SWR and Z at the marker. Tap **Dip at**: it goes back to the dip and follows it again.
12. A band with no calibration gives the prompt, and **Measure anyway** shows NO CAL.

**Cable**

13. With no THRU calibration, Cable gives the prompt. Run the wizard and save.
14. A jumper of measured length reads correctly with its coax type selected.
15. Loss values look right against the datasheet for that length.
16. Faults: with the far end open, the open lands at the cable's length. Shorting the far end gives "short" at the same distance. A joint part-way along shows as a small high Z or low Z bump.

**Insertion loss, R + jX and phase**

17. An attenuator of known value reads flat at that value.
18. A 100 ohm resistor reads R near 100, with X rising with frequency from the lead inductance.
19. Phase view: an open-ended length of coax shows the phase wrapping through ±180 at its quarter-wave frequency and crossing 0 at the half-wave frequency, and **0/180** stops on each. A 50 ohm load reads "matched".
20. Custom range: START, then STOP, comes back to NanoVNApe. Cancelling either keypad returns to the band grid. Try it from Calibrate (the wizard covers exactly that range, and the Save screen says "Custom"), from Antenna (SWR screen over exactly that range), and from Ins. loss and R + jX.

**All HF**

21. With no calibration for 1.8 to 30 MHz, All HF gives the prompt. Calibrate and save; the All HF row then has a green dot.
22. On a multiband antenna, the table's best SWR and frequency for each band match what each band's own Antenna screen shows (within one 70 kHz step).
23. Tapping a cell opens that band's Antenna screen, and Back from the All HF screen leaves your usual point count in place.
24. **Smith** on the All HF screen shows the HF sweep with the marker on the best dip, and **SWR** comes back to All HF.

**Settings**

25. Pick each synthesizer chip in Settings, then check Expert's **CONFIG → EXPERT SETTINGS → MORE → MODE** shows the same one, also after a power cycle.
26. Pick a coax type, power-cycle, and check Cable and Settings still show it.
27. Set the start screen to Expert, power-cycle, and check it opens the stock screen. **NANOVNAPE** in the menu goes back; set it to NanoVNApe again.
28. Tap Expert's **SAVE CONFIG**, power-cycle, and check the coax type, theme and start screen are still kept.
28a. Tap **Theme** to switch to Light: every NanoVNApe screen changes at once. Power-cycle and check it's still Light, then check readability outdoors. Switch back to Dark the same way.
28b. Keypads: Calibrate > Custom shows the large number keypad. Type 3.5 and tap **MHz**: the wizard runs from 3.5 MHz. Every key responds where you tap it, and the jog switch moves a clearly visible highlight.
28c. In Expert, open a number entry (for example STIMULUS > START) and a name entry (for example SD card save with a file name): both use the large keypads and return to Expert normally. Check the keypads in Dark and Light.
28d. Saved cals > Rename: the text keypad shows the name at triple size with a cursor; an 18-character name stays at triple size.
28e. Calibration choice: save an All HF calibration and a 40 m one. Run All HF, go back and pick 40 m: the status bar shows the 40 m slot. Then **Load** the All HF slot by hand and pick 40 m: All HF stays in use. Cable switches to a THRU slot; Antenna on 40 m goes back to the hand-loaded All HF.
28f. With a slot loaded by hand, calibrate and save in Expert, then pick a band in NanoVNApe: the new calibration (or the narrowest slot) is used, not the old hand-loaded one.
28g. R + jX and Smith view: |Z| and the angle match √(R² + X²) and atan(X / R) for the R and jX shown (for example 52.0 + j14.7 gives |Z| 54.0Ω, 16°).
28h. ZeeTK boards (4.4_ZK) only: tap **ZeeTK** in Settings, power-cycle and check it's still selected. Calibrate, then check a 50 Ω load and a known antenna on HF, 2 m and 70 cm, and compare with the maker's ZK firmware if you can.

**General**

29. Save S1P and S2P create files on the SD card. With no card, you get "Fail write" and a clean redraw.
30. Note any screen that feels slow, especially Smith, Faults, and the 401-point Cable and All HF views.

**Companion**

31. In Chrome, Connect shows the whole screen within about a second, and it follows the H4 live.
32. Clicking each home tile and the back arrow works the same as tapping the H4. Back arrows show on the computer.
33. In Expert mode, dragging a marker on the computer moves it on the H4.
34. Save PNG writes a file that matches the H4's screen. Disconnect, then NanoVNA-Saver can connect again.
35. Save S1P on the Antenna screen and Save S2P on Ins. loss: the files open in NanoVNA-Saver and match the H4's readings. The live picture comes back after each save.

---

## 19. Build history

| Build | Added |
|---|---|
| CP1 | Home screen, band presets, automatic calibration recall, menu item to return from Expert |
| CP2 | Calibration wizard, save screen, missing-calibration prompt |
| CP3 | Antenna results: SWR view and Smith view |
| CP3.1 | Larger Smith readouts; "Gamma" renamed to "Reflection coefficient" |
| CP4 | Cable loss and length, coax picker |
| CP4.1 | Fix: the Cable tile didn't respond to taps |
| CP5 | Fault location |
| CP6 | Insertion loss, R + jX, custom range keypad, solid triangle marker buttons |
| CP7 | Saved calibrations: list, load, save, rename, delete |
| V0.1 | First named release, as NanoVNA H4 Made Easy: MADE EASY menu item, version line on the version screen |
| V0.2 | Rebranded NanoVNApe (files, version screen, NANOVNAPE menu item). All HF: 1.8 to 30 MHz sweep at 401 points, with the lowest SWR in each HF band and tap-to-zoom; also works for Calibrate, Ins. loss and R + jX. |
| V0.3 | Smith button on the All HF screen: the full 1.8 to 30 MHz sweep on a Smith chart, marker starting on the overall dip |
| V0.4 | Settings screen (synthesizer chip, coax type, start screen at power-on), all kept across power cycles. The Expert tile shares its space with Settings. |
| V0.5 | S11 phase view on the R + jX screen (**Phase** button), with a **0/180** marker jump. X = 0 now picks the nearer sweep point more accurately at sharp high-impedance resonances. |
| V0.5.1 | Lines are drawn as small fills so the USB screen mirror shows them. NanoVNApe Companion added: the H4 screen live in Chrome or Edge, with tap, drag and PNG save. |
| V0.5.2 | **Custom** asks for START and STOP under Calibrate and Antenna too, and stays in NanoVNApe: the wizard or Antenna screen runs over exactly that range. Antenna's Custom used to open the Expert sweep menu, and Calibrate's used whatever sweep happened to be set. |
| V0.5.3 | Movable marker on the Antenna screen (◀ ▶, SWR and Z at the marker, tap Dip at to go back to the dip), shared with the Smith view. All HF: the "Tap a band to zoom in" hint is gone and its space went to the buttons. |
| V0.5.4 | SWR at the marker back to the normal tile size (V0.5.3 had made it larger). |
| V0.6 | Light theme: Settings > Theme switches every NanoVNApe screen between Dark and Light, saved with the other settings. The coax row in Settings is narrower to make room. |

| V0.6.1 | NanoVNApe Companion: **Save S1P** and **Save S2P** save the sweep on the computer. The Companion is now one page for the H and the H4 (`NanoVNApe Companion for NanoVNA H and H4 V0.7.4.html`). Firmware: the settings flash write reads its data byte by byte (it read the settings as 16-bit words, which the compiler may optimise wrongly); no visible change. |

| V0.7 | Large, high-contrast number and text keypads, in NanoVNApe and Expert: entry box at the top, double-size digits, triple-size letters, GHz/MHz/kHz/Hz unit keys, solid dividers, a clear jog highlight, and Dark or Light from Settings > Theme. NanoVNApe Companion now carries the release version in its name and title (V0.7); the page itself is unchanged. |

| V0.7.1 | Calibration choice, same rule as NanoVNApe for SAA-2N: an unsaved calibration in use wins, then a slot loaded by hand, then the narrowest saved slot. A wide calibration loaded along the way (All HF, cable) no longer blocks a narrower one. Calibrating, saving or recalling in Expert clears the hand-loaded slot, and a hand-loaded slot beats one whose slot was deleted. |

| V0.7.2 | \|Z\| and its phase angle at the marker: on the R + jX plot (bottom right) and beside Z in the Smith view's marker panel. |

| V0.7.3 | ZeeTK synthesizer choice in Settings and Expert, for H4 boards marked 4.4_ZK. |

| **V0.7.4** | ZeeTK: waits as long as the maker's firmware for the synthesizer to settle, which fixes infinite SWR on some sweeps. |

Only the V0.7.4 files are needed: each build includes everything before it.
