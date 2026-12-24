# Ender 3 V2 — SKR 1.4 Turbo — Sprite Pro + CR Touch (Marlin 2.1.3)

Hardware: Ender 3 V2 frame with an aftermarket rail mount, BTT SKR 1.4 Turbo, TMC2209 on X/Y, TMC2208 on Z/E0. The two Z motors share the Z driver through the board's parallel Z sockets. The extruder is a Creality Sprite Pro (direct drive) with a CR Touch. A BTT TFT is on `SERIAL_PORT_2`, with the CR10 stock-display emulation also enabled.

Build: `pio run -e LPC1769`, then copy `.pio/build/LPC1769/firmware.bin` to the SKR's SD card.

## 1. Measure the bed geometry (`TODO measure` in Configuration.h)
The rail mount moves the nozzle relative to the endstops, so set these from measurements:

1. `G28`, then `M211 S0` (software endstops off).
2. Jog the nozzle to the front-left corner of the printable area and run `M114`. If it reads X = Xh, Y = Yh, set
   `X_MIN_POS -Xh` and `Y_MIN_POS -Yh`.
3. Jog to the farthest +X and +Y the carriage can safely reach. Convert those positions into the new coordinate system and set
   `X_MAX_POS` / `Y_MAX_POS`.
4. Keep `X_BED_SIZE` / `Y_BED_SIZE` at 220.
5. `M211 S1`, then rebuild. To test without reflashing, `M206 X<Xh> Y<Yh>` has the same effect as the MIN_POS change.

If the probe reach changes, adjust `TRAMMING_POINT_XY` in Configuration_adv.h. The build fails with a clear error if a point is out of reach.

## 2. After flashing
1. `M502`, then `M500` to reset EEPROM. This is required when coming from 2.0.9.3.
2. `M119` should show the endstops open. `M280 P0 S10` deploys the probe and `M280 P0 S90` stows it.
3. Run `G28` and check that Z homes in the bed center. `G1 X0 Y0 Z5` should land over the front-left corner of the printable area, and `G1 X220 Y220` over the back-right corner.
4. Check the probe XY offset by marking a spot with the nozzle, then moving the probe tip over the same spot. Set `M851 X.. Y..`. Then set Z with the Probe Offset Wizard (LCD) or `M851 Z..`. Finish with `M500`.
5. `G29`, then `M420 V` to check the 5×5 mesh. It is reloaded automatically after `G28`.
6. PID: `M303 E0 S220 C8 U1`, `M303 E-1 S60 C8 U1`, then `M500`.
7. E-steps: heat up and run `G1 E100 F100`. Check that filament feeds in (if it doesn't, flip `INVERT_E0_DIR`) and that it moved 100 mm. Set `M92 E..`, then `M500`.
8. Run a Linear Advance K test (starting value 0.05) and set it with `M900 K..` and `M500`.

## Notes
- The TFT's baud rate must match Marlin's `BAUDRATE` (115200). On the TFT, check Settings → Connection → Baud rate. If they don't match, the TFT shows "No printer attached".
- `HEATER_0_MAXTEMP` is 305, the highest Marlin allows for thermistor type 1 (table max 320 °C minus the 15 °C overshoot). The highest temperature you can set is 290 °C.
- `MIN_SOFTWARE_ENDSTOP_Z` is disabled, as in the previous config, so the nozzle can go below Z 0 while setting the probe offset.
- Set the BTT TFT's `config.ini` `size_min` / `size_max` to the same limits.
