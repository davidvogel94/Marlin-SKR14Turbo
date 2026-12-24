# Handoff: Ender 3 V2 firmware update (Marlin 2.1.3)

A summary of the work so far, so a new session (or a person) can pick up from here. For the step-by-step calibration procedure, see [README_ENDER3V2.md](README_ENDER3V2.md).

## The printer
- **Frame:** Ender 3 V2, with an aftermarket rail mount that sets the extruder a few mm further out from the gantry extrusion.
- **Board:** BTT SKR 1.4 Turbo (LPC1769). PlatformIO env is `LPC1769`.
- **Drivers:** TMC2209 on X/Y, TMC2208 on Z/Z2/E0. **Dual Z with separate drivers:** the second Z motor is on the **E1** socket (`Z2_DRIVER_TYPE TMC2208`). Verified on the printer: both lead screws move together.
- **Extruder:** Creality Sprite Pro, direct drive, 300 °C hotend.
- **Probe:** CR Touch, mounted on the Sprite and configured as `BLTOUCH`. It is wired to the SKR's 5-pin BLTouch header: servo on `P2_00`, signal on `P0_10` (`Z_MIN_PROBE_PIN`). It is **not** on Z-STOP, so `Z_MIN_PROBE_USES_Z_MIN_ENDSTOP_PIN` is off. `M119` reports it as `z_probe`.
- **Screen:** BTT TFT35 E3 V3.0.
  - Its serial cable goes to the SKR's TFT header (`SERIAL_PORT_2 0`) at **115200**.
  - Its 12864 "Marlin mode" needs a separate ribbon cable (TFT EXP3 → SKR EXP1, `CR10_STOCKDISPLAY`).
  - Its firmware fork is `davidvogel94/BIGTREETECH-TouchScreenFirmware`.

## Repo and branches
- **`ender3v2-sprite-2.1.3`:** the current work, branched from upstream Marlin tag `2.1.3`. All config changes are in one commit on top.
- **`2.0.x`:** the old config, in commit `1a6a9c24f7`. It is a mix of 2.0.9.3 and newer Marlin files and does **not** build as it stands. To rebuild it, check out tag `2.0.9.3` and copy in that commit's `Configuration*.h` and `_Bootscreen.h`/`_Statusscreen.h`.
- **`skr14sprite`:** despite the name, plain upstream Marlin with no printer settings.

## What was wrong with the old config
It was written for a bowden Ender-3 Pro with a BLTouch on a different mount:
- The bed was set to 235×235 (the plate size), not the V2's 220×220 printable area.
- `X/Y_MIN_POS` was 0, so it didn't account for the rail-mount offset. This is the main cause of the bed-dimension problems.
- The probe offset `{-45, -8, 4.25}` was from the old mount.
- `MESH_BED_LEVELING` (manual leveling) was enabled, so the CR Touch never built the mesh.
- The E-steps (108.46), `EXTRUDE_MAXLENGTH` (450) and load/unload lengths (380/400 mm) were bowden values.

## What the new config does
See the commit diff for every change. The main points:
- **Bed (measured in session 2):** X 0–235 (full plate width), Y −20…200 (`Y_BED_SIZE 220`). The plate is 235 deep, but the back ~15 mm is out of reach: Y skips steps between 200 and 210. Set the slicer bed to 235 × 220.
- **Probe offset:** `{-31.8, -40.5, -4.4}`. XY is the Creality Sprite default. Z was found by paper test in session 2.
- **Leveling:** `AUTO_BED_LEVELING_BILINEAR` with a 5×5 grid and `RESTORE_LEVELING_AFTER_G28`.
- **Tramming:** `TRAMMING_POINT_XY` = (30,30) (200,30) (200,155) (30,155), limited by probe reach.
- **Dual Z / G34:** `Z2_DRIVER_TYPE TMC2208` (E1 socket), `Z_STEPPER_AUTO_ALIGN` with probe points (20,110) and (190,110).
- **Homing:** `SENSORLESS_HOMING` on X/Y, stall sensitivity 70 (as in the 2.1.1 build that printed). `STEALTHCHOP_E` is off because of `LIN_ADVANCE`.
- **Extruder:** E-steps 462.69 (calibrated value from the 2.1.1 build), short direct-drive load/unload lengths, `LIN_ADVANCE` K 0.05 as a starting value.
- **Hotend:** `HEATER_0_MAXTEMP 305`, the highest Marlin allows for thermistor type 1. The highest temperature you can set is 290 °C.
- **Carried over from the old config:** drivers and currents, speeds and accelerations, presets, TFT/host options, the custom boot screen, and `MIN_SOFTWARE_ENDSTOP_Z` disabled.
- **Dropped:** `PINS_DEBUGGING` and `TMC_DEBUG`.

Build: `pio run -e LPC1769`. The output is `.pio/build/LPC1769/firmware.bin`, about 42% of flash.

## Status
- [x] Config ported to 2.1.3. It builds, is flashed, and the TFT connects.
- [x] Probe pin fixed (P0_10), dual Z (Z2 on E1) added and verified, EEPROM reset.
- [x] CR Touch deploys again: the cable had a bad connection. **It's still intermittent:** it dropped out once more during a G28 and the nozzle hit the bed. Replace or secure the cable. Until then, run a deploy/stow check (`M280 P0 S10` → `M119` should read `open`; `M280 P0 S90` → TRIGGERED) before homing.
- [x] Bed limits measured and flashed. G28 probes the bed centre, and X0 Y0 is the front-left corner.
- [x] G34: both Z sides aligned to 0.017 mm.
- [x] Probe Z offset −4.4 (paper test), saved.
- [x] `G29` 5×5 mesh saved (range 0.11 mm), leveling ON.
- [ ] Check the probe XY offset against the Sprite default (−31.8, −40.5). The old 2.1.1 build used (−25, −45).
- [ ] PID tune the hotend and bed, calibrate E-steps (check extrusion direction, `INVERT_E0_DIR`), and calibrate Linear Advance K.
- [ ] Optional: set the TFT `config.ini` `size_min`/`size_max` to the measured limits. It currently says 0–235.

## Problems already solved
- **"No printer attached" on the TFT:** the TFT's stored baud rate didn't match Marlin's. Fixed by setting the TFT to 115200 under Settings → Connection → Baud rate. A blank Marlin mode was a red herring.
- **"Failed to enable bed leveling" at startup:** the TFT sends `M420 S1` at boot because `auto_load_leveling:1` is set, and no mesh has been saved yet. It goes away after `G29` + `M500`.
- **Build sanity-check errors:**
  - Tramming points out of probe reach. Fixed by moving the points inward.
  - `HEATER_0_MAXTEMP 315` too high for thermistor type 1. Fixed by setting 305.
- **Build warning to know about:** "Driver DIAG pins must be physically removed". With physical endstop switches, the DIAG pins on the X/Y TMC2209 modules must be removed or bent so they don't interfere with the endstops.

## Session 2 (24 Dec 2026): on-printer findings
- **Reference firmware:** the SKR's SD card holds `FIRMWARE.old`, a Marlin **2.1.1** build from 8 Dec 2023. It is the last build that deployed the probe and homed. Its settings dump (`M503`) showed: dual Z on E1, probe on `P0_10`, probe offset `M851 X-25 Y-45 Z-5.85`, E-steps `462.69`, `M206 Z-1.25`, `M900 K0.22`. The 2.1.3 config now matches it for Z2 and the probe pin. The offset and E-steps have **not** been carried over yet; decide whether they still apply to the Sprite setup.
- **Flashing from the Mac:** the build now has `BINARY_FILE_TRANSFER` + `CUSTOM_FIRMWARE_UPLOAD`. Alternatively, send `M22` and the SD card appears on the Mac as `NO NAME`, but only if the USB enumerated while Marlin had the card released. Otherwise, replug the USB cable. Copy `firmware.bin`, eject, then `M997` to reboot and flash. The USB port name changes after replugging (`/dev/cu.usbmodem*`).
- **CR Touch not deploying:** this was a bad cable connection, not firmware. The old 2.1.1 build failed the same way until the user reseated it. A blue LED means it's connected; solid red means the servo signal is lost.
- **Serial flashing works:** `.pio/printer/flash.py` (git-ignored) uploads `firmware.bin` with Marlin's binary protocol and sends `M997`. No replug is needed. `.pio/printer/g.py` sends G-code.
- **Config differences from the 2.1.1 build that are intentional:** bilinear leveling instead of UBL, no firmware retraction or power-loss recovery, and the new bed limits.
- EEPROM reset with `M502`/`M500` on the 14:00 build.
