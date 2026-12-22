# NanoVNApe for NanoVNA H4
USE AT YOUR OWN RISK & MAKE SURE YOU INSTALL THE CORRECT VERSION

<img width="475" height="311" alt="image" src="https://github.com/user-attachments/assets/f4d5be55-62a2-4ac9-af8f-4e14df4feae9" />


# NanoVNApe for NanoVNA H4

NanoVNApe is a touch-friendly, task-based interface for the NanoVNA-H4. It is added on top of DiSlord's NanoVNA-D firmware (1.2.52), so all of the stock firmware is still there in Expert mode.

Instead of menus, traces and formats, the H4 starts on a home screen with one tile per job. Each tile walks you through that measurement and shows the results in large, labeled numbers.

## What it does

- **Antenna:** SWR plot with the dip frequency, 2:1 bandwidth and impedance. Includes a movable marker, a Smith chart, and an **All HF** view that shows the best SWR on every HF band at once.
- **Cable:** loss at common frequencies, length and delay, and distance to fault, with a built-in coax list for velocity factor.
- **Insertion loss:** loss through filters, attenuators and other two-port devices, with minimum loss and 3 dB bandwidth.
- **R + jX:** resistance, reactance, equivalent L or C, and S11 phase, with a jump to X = 0.
- **Calibrate:** a step-by-step OPEN, SHORT, LOAD and THRU wizard for any amateur band or a custom range. Calibrations save to seven named slots.
- **Settings:** synthesizer chip (Si5351, MS5351 or SWC5351), coax type, Dark or Light theme, and start screen.
- **Large, high-contrast keypads** for numbers and names, used in NanoVNApe and in Expert.
- **Expert mode:** the complete stock NanoVNA-D interface, one tap away.
- **SD card:** saves S1P and S2P files from any measurement screen.

## Files

| File | What it's for |
|---|---|
| `NanoVNApe for NanoVNA H4 V0.7.bin` | The firmware. Flash this to your H4. |
| `NanoVNApe for NanoVNA H4 V0.7 README.md` | The full manual: flashing, every screen, settings, building, known limits and a hardware test checklist. |
| `NanoVNApe for NanoVNA H4 Release Notes.md` | What changed in each version, with file checksums. |
| `NanoVNApe Companion for NanoVNA H and H4 V0.7.html` | NanoVNApe Companion: shows the H4's screen live on a computer over USB. Click to tap the screen, save screenshots, and save S1P or S2P files. Open it from your disk in Chrome or Edge; nothing to install. Also works with the NanoVNA-H build. |
| `NanoVNApe for NanoVNA H4 V0.7.patch` | The source code, as a patch to NanoVNA-D. Only needed to build the firmware yourself. |
| `NanoVNApe for NanoVNA H4 V0.7.zip` | All of the above in one download. |

## Flashing

1. Put the H4 in DFU mode: hold the jog switch in while turning it on. The screen stays dark.
2. With `dfu-util` installed, run:

   dfu-util -d 0483:df11 -a 0 -s 0x08000000:leave -D "NanoVNApe for NanoVNA H4 V0.7.bin"

3. The H4 restarts into NanoVNApe.

On Windows, the H4's DFU mode first needs the WinUSB driver (one time, with Zadig), or you can use STM32CubeProgrammer. To go back to stock, flash DiSlord's NanoVNA-D release for the H4 the same way. Saved calibrations survive flashing in both directions.

**This firmware is for the NanoVNA-H4 only.** For the 2.8" NanoVNA-H, use NanoVNApe for NanoVNA H.

## Building from source

    git clone https://github.com/DiSlord/NanoVNA-D.git
    cd NanoVNA-D
    git checkout 794c04b
    git submodule update --init --recursive
    git apply "NanoVNApe for NanoVNA H4 V0.7.patch"
    export TARGET=F303
    make

The result is `build/H4.bin`.

## License and credits

GPL version 3 or later, the same as NanoVNA-D. Built on DiSlord's NanoVNA-D, which is based on edy555's original NanoVNA.
