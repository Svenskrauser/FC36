# FC36

<p align="center">
  <img src="assets/fc36-capa.webp" width="100%" alt="FC36 R12 in perspective. STM32F405 board for autonomous drones, 36 mm in diameter, designed for ArduPilot.">
</p>

<p align="center">
  <strong>36 mm circular STM32F405 flight controller for autonomous drones</strong><br>
  <a href="#open-in-kicad">KiCad project</a> ·
  <a href="#pinout">Pinout</a> ·
  <a href="#manufacturing-files">Manufacturing</a> ·
  <a href="LICENSE">AGPLv3</a>
</p>

The **FC36** combines flight control, inertial sensing, a barometer, flight logging, and analog OSD on a circular **36 mm PCB**. Four M2 mounting holes follow a **20 × 20 mm** pattern. An external 4-in-1 ESC connects through an 8-pin JST-SH connector or the corresponding solder pads.

> **R12 · First article.** In KiCad 10.0.7, the board had zero ERC findings, zero DRC errors, zero unconnected items, and zero PCB-to-schematic mismatches. DRC reported nine footprint library mismatch warnings. CAM approval and physical testing of power delivery, USB, and board functionality are pending.

## 3D views

<p align="center">
  <a href="assets/fc36-topo.webp"><img src="assets/fc36-topo.webp" width="48%" alt="Top view of the FC36, with USB-C and STM32F405."></a>
  <a href="assets/fc36-verso.webp"><img src="assets/fc36-verso.webp" width="48%" alt="Bottom view of the FC36, with regulators, OSD and ESC connector."></a>
</p>

<details>
<summary>See the board in motion</summary>

<p align="center">
  <img src="assets/fc36-perspectiva.gif" width="95%" alt="A loop of original KiCad renders of the FC36 R12 at different angles.">
</p>

</details>

## Hardware specifications

| Feature | R12 |
| --- | --- |
| Form factor | Circular, 36 mm in diameter, with four non-plated mounting holes, each 2.2 mm in diameter, on a 20 × 20 mm pattern |
| PCB | Six layers, 1.6 mm thick, ENIG finish, and double-sided assembly |
| Microcontroller | STM32F405RGT6 |
| Sensors | TDK IIM-42652 IMU and Infineon DPS368 barometer |
| Video and logging | AT7456E analog OSD and 16 MB of W25Q128JV SPI flash |
| Power | Input designed for 3–6S batteries, with 5 V and 9 V BECs |
| Interfaces | USB-C, SBUS, UART, I²C, and an ESC connection with four motor signals |
| Target firmware | [ArduCopter 4.7.3 for SpeedyBeeF405Mini](https://firmware.ardupilot.org/Copter/stable-4.7.3/SpeedyBeeF405Mini/), pending validation on the FC36 |

## Open in KiCad

1. Clone this repository or download the ZIP from the **Code** menu.
2. Open [hardware/FC36.kicad_pro](hardware/FC36.kicad_pro) in **KiCad 10** with the standard libraries and 3D models installed.
3. Open the [schematic](hardware/FC36.kicad_sch) or [PCB layout](hardware/FC36.kicad_pcb) from the project manager. To inspect the assembly, choose **View → 3D Viewer** in the PCB Editor.

The schematic is also available as a [PDF](docs/esquematico-r12.pdf). The [hardware](hardware) directory contains the project's local symbols, footprints, and 3D models.

## Pinout

The [R12 pinout diagram](docs/pinagem-r12.svg) shows all 40 pads, with the USB-C connector at the top in both views. ESC signals are available at connector J2 and the corresponding pads on the bottom side.

<details>
<summary>View the pinout diagram</summary>

<p align="center">
  <img src="docs/pinagem-r12.svg" width="100%" alt="FC36 R12 pinout diagram showing all 40 labeled pads on the top and bottom sides.">
</p>

</details>

## Manufacturing files

These files cover the **single R12 board** for CAM review and first-article fabrication.

| File | Contents |
| --- | --- |
| [Gerbers and drill files](fabricacao/FC36_R12_Gerbers.zip) | Six copper layers and fabrication data |
| [BOM with manufacturer part numbers](fabricacao/FC36_R12_BOM.csv) | Components and manufacturer part numbers |
| [JLCPCB BOM](fabricacao/FC36_R12_BOM_JLCPCB.csv) · [JLCPCB CPL](fabricacao/FC36_R12_CPL_JLCPCB.csv) | Assembly parts list, component positions, and orientations |

The CAM specification calls for six 35 µm copper layers and epoxy fill and cap for the 15 vias in the two BEC thermal pads. Confirm the stackup, tolerances, and assembly preview with your manufacturer before placing an order. First-article bench testing must still verify both BECs under load, USB, and board functionality.

## License

The FC36 project is licensed under the [GNU Affero General Public License v3.0](LICENSE). See [NOTICE](NOTICE.txt) for the KiCad library material notices.
