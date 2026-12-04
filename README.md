# Klipper configuration for the Kywoo3D Tycoon Slim

A working [Klipper](https://www.klipper3d.org/) configuration for the Kywoo3D Tycoon Slim
(cartesian, BLTouch, 240 x 240 mm bed), used with Mainsail and Moonraker.

## What it fixes compared to the usual configs

- **Part cooling fan:** the part cooling fan is wired to `PB1`, the hotend fan to permanent 24 V.
  Configs that set `[fan]` to `PB0` and a `[heater_fan]` to `PB1` make the part cooling fan run at
  full speed whenever the nozzle is above 50 °C and leave M106/M107 without effect.
  Here `[fan]` is on `PB1` and there is no `[heater_fan]`.
- **Centred prints:** the X and Y origins are set so that a model centred in the slicer
  (bed 240 x 240 mm) is centred on the bed: X `-15 … 240`, Y `-5 … 245`.
- **Bed mesh always loaded:** current Klipper no longer loads the `default` mesh by itself.
  [`mesh.cfg`](mesh.cfg) loads it when Klipper starts and before every print started through
  Moonraker (Mainsail, or "upload and print" from the slicer).
- **Limits** match the printer: 250 mm/s, 4500 mm/s², Z 25 mm/s.

## Files

| File | Content |
|---|---|
| [`printer.cfg`](printer.cfg) | Printer configuration |
| [`mesh.cfg`](mesh.cfg) | Loads the bed mesh `default` at start and before every print |

`printer.cfg` includes `mainsail.cfg` from [mainsail-config](https://github.com/mainsail-crew/mainsail-config)
(`CANCEL_PRINT`, `PAUSE`, `RESUME`). If you use Fluidd, include its client macros instead.

## Firmware

The board has an STM32F103 (xE). Build Klipper with `make menuconfig`:

- Micro-controller architecture: STMicroelectronics STM32
- Processor model: STM32F103
- Bootloader offset: 28KiB bootloader
- Clock reference: 8 MHz crystal
- Communication interface: Serial (on USART3 PB11/PB10)
- Baud rate: 250000

Flash `out/klipper.bin` the way your board's bootloader expects it.

## Setup

1. Copy `printer.cfg` and `mesh.cfg` to `~/printer_data/config/`.
2. Set `serial:` in `[mcu]`. With one printer on the host, `/dev/serial/by-id/` is fine.
   With several printers using the same USB serial chip, use `/dev/serial/by-path/` instead,
   because they all have the same id.
3. Calibrate, then save everything with `SAVE_CONFIG`:
   - `PROBE_CALIBRATE` (the file starts with `z_offset: 0`, the nozzle stays above the bed until then)
   - `PID_CALIBRATE HEATER=extruder TARGET=220` with the part cooling fan at its usual speed
   - `PID_CALIBRATE HEATER=heater_bed TARGET=60`
   - heat the bed, then `BED_MESH_CALIBRATE` (saved as profile `default`)
4. Check the extruder: mark the filament, extrude 100 mm, adjust `rotation_distance` in `[extruder]`.
5. Print a test model centred in the slicer and measure the margins. If it is off by *d* mm,
   shift `position_endstop`, `position_min` and `position_max` of that axis together by *d*.
   Before using the full bed, move slowly to the edges (`G0 X240 F600`) and check for free travel.

## Slicer

Bed shape 240 x 240 mm, origin 0/0. The start G-code should home (`G28`); `mesh.cfg` has already
loaded the mesh by then, an extra `BED_MESH_PROFILE LOAD=default` after `G28` does no harm.
The limits in `printer.cfg` already apply, so the slicer does not need to send M201/M203/M204.

## License

[MIT](LICENSE)
