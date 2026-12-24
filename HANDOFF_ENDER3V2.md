# Handoff: Ender 3 V2 firmware update (Marlin 2.1.3)

A summary of the work so far, so a new session (or a person) can pick up from here. For the step-by-step calibration procedure, see [README_ENDER3V2.md](README_ENDER3V2.md).

## The printer
- **Frame:** Ender 3 V2, with an aftermarket rail mount that sets the extruder a few mm further out from the gantry extrusion.
- **Board:** BTT SKR 1.4 Turbo (LPC1769). PlatformIO env is `LPC1769`.
- **Drivers:** TMC2209 on X/Y, TMC2208 on Z/E0. The two Z motors share the Z driver through the board's parallel Z sockets, so there is no Z2 config.
- **Extruder:** Creality Sprite Pro, direct drive, 300 °C hotend.
- **Probe:** CR Touch, mounted on the Sprite and configured as `BLTOUCH`.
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
- **Bed:** 220×220, Z 250.
- **Probe offset:** `{-31.8, -40.5, 0}`, the Creality Sprite default. Verify it on the printer.
- **Leveling:** `AUTO_BED_LEVELING_BILINEAR` with a 5×5 grid and `RESTORE_LEVELING_AFTER_G28`.
- **Tramming:** `TRAMMING_POINT_XY` moved inward so the probe can reach all points.
- **Extruder:** E-steps 424.9, short direct-drive load/unload lengths, `LIN_ADVANCE` K 0.05 as a starting value.
- **Hotend:** `HEATER_0_MAXTEMP 305`, the highest Marlin allows for thermistor type 1. The highest temperature you can set is 290 °C.
- **Carried over from the old config:** drivers and currents, speeds and accelerations, presets, TFT/host options, the custom boot screen, and `MIN_SOFTWARE_ENDSTOP_Z` disabled.
- **Dropped:** `PINS_DEBUGGING` and `TMC_DEBUG`.

Build: `pio run -e LPC1769`. The output is `.pio/build/LPC1769/firmware.bin`, about 42% of flash.

## Status
- [x] Config ported to 2.1.3. It builds, is flashed, and the TFT connects.
- [ ] **Measure the bed limits.** `X_MIN_POS`, `Y_MIN_POS`, `X_MAX_POS` and `Y_MAX_POS` are marked `TODO measure` in `Configuration.h` and set to 0 / 0 / 220 / 220 for now. Y_MIN_POS is probably negative because of the rail mount. The procedure is in README §1: home, `M211 S0`, jog to the bed corners, `M114`. Rebuild and reflash afterwards.
- [ ] Set the probe Z offset (Probe Offset Wizard or `M851 Z`), and check the XY offset.
- [ ] `G29` then `M500` to save a mesh. Redo this after the bed limits change.
- [ ] PID tune the hotend and bed, calibrate E-steps (check extrusion direction, `INVERT_E0_DIR`), and calibrate Linear Advance K.
- [ ] Optional: set the TFT `config.ini` `size_min`/`size_max` to the measured limits. It currently says 0–235.

## Problems already solved
- **"No printer attached" on the TFT:** the TFT's stored baud rate didn't match Marlin's. Fixed by setting the TFT to 115200 under Settings → Connection → Baud rate. A blank Marlin mode was a red herring.
- **"Failed to enable bed leveling" at startup:** the TFT sends `M420 S1` at boot because `auto_load_leveling:1` is set, and no mesh has been saved yet. It goes away after `G29` + `M500`.
- **Build sanity-check errors:**
  - Tramming points out of probe reach. Fixed by moving the points inward.
  - `HEATER_0_MAXTEMP 315` too high for thermistor type 1. Fixed by setting 305.
- **Build warning to know about:** "Driver DIAG pins must be physically removed". With physical endstop switches, the DIAG pins on the X/Y TMC2209 modules must be removed or bent so they don't interfere with the endstops.
