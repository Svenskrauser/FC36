# FC36 V2 · External MinimOSD setup

**For the FC36 V2 prototype only.** The hardware files on the main branch describe the R12 board. Do not flash the V2 target or apply these parameters to an R12. This directory contains configuration for bench testing. Hardware and video operation have not yet been tested.

Use the official [ArduCopter 4.7.3 speedybeef4v3 build](https://firmware.ardupilot.org/Copter/stable-4.7.3/speedybeef4v3/) on the V2. The [target definition](https://github.com/ArduPilot/ardupilot/blob/d9c5097c3d8333435712ffed86bca8ce00c4bb46/libraries/AP_HAL_ChibiOS/hwdef/speedybeef4v3/hwdef.dat) selects an onboard MAX7456 over SPI2 by default. A classic [MinimOSD](https://ardupilot.org/copter/docs/common-minim-osd-quick-installation-guide.html) listens to MAVLink over a UART. Connecting it to J4 does not trigger automatic detection.

## Disable the onboard OSD

With propellers removed, back up your settings. Set `OSD_TYPE=0`, write the parameter and restart the controller. If you do not use an external OSD, stop here. This setting leaves the SPI2 microSD interface available.

## Connect the optional module

Disconnect power. J4 is an optional 1.00 mm four-pin vertical header on the V2. Pin 1 is marked with a dot. Check the module pinout and supply requirements before wiring.

| J4 | Signal | Module connection |
|---|---|---|
| 1 | GND | Common ground |
| 2 | +5 V from the BEC | Digital supply only if the module accepts 5 V |
| 3 | T3 / PC10 | RX accepting 3.3 V logic |
| 4 | R3 / PC11 | Leave disconnected in listen-only mode |

P35 and P36 share UART3. Keep other peripherals off that port. Route analog video from the camera through the MinimOSD to the video transmitter. Follow the module's instructions for video-side power. Never connect a 6S battery directly to the module.

## Configure telemetry

1. Load [01_minimosd.param](01_minimosd.param) in Mission Planner. Review, write, reboot and reload the parameters. This also sets `OSD_TYPE=0`. Configure the module for MAVLink 1 at 57,600 baud.
2. Check the [MAVLink channel order](https://ardupilot.org/copter/docs/common-telemetry-port-setup.html). With USB as MAV1 and the standard DJI and RC assignments on SERIAL1 and SERIAL2, UART3 is MAV2. The number indicates the channel index. The wire protocol is still MAVLink 1. If the channel order differs, adapt the rate parameter prefix before applying the next file.
3. Once the MAV2 group is visible, load [02_minimosd_mav2.param](02_minimosd_mav2.param), review, write and reboot. This requests data streams for a receiver that cannot request messages itself.
4. Check attitude, battery and GPS on screen. Check microSD logging, restart with the module unplugged and verify operation after reconnecting it with power off. A factory reset requires restoring the profile.

The eight parameter names were checked against the official 4.7.3 application image for board ID 1082. Verify the rates and supported messages with your module firmware.
