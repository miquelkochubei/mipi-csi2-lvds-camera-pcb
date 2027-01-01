# MIPI CSI-2 Camera PCB for the Arty A7 FPGA

I designed this four-layer PCB in KiCad to connect a Raspberry Pi Camera Module 3 (Sony IMX708) to the Digilent Arty A7-100T. It is part of my B.Sc. final project at Shenkar.

**Status** · REV2 has been manufactured and the surface-mount components are assembled.

## Assembled Boards

Both sides of REV2 as delivered by the assembly house, before the camera module and Pmod headers were installed.

<img src="images/imx708-camera-side.png" alt="Camera side of the assembled REV2 PCB" width="600">

<img src="images/imx708-fpga-side.png" alt="FPGA side of the assembled REV2 PCB" width="600">

Full schematic: [Diploma_Project_Camera_Module_REV2](Diploma_Project_Camera_Module_REV2.pdf)

## Specifications

| Parameter | Value |
| --- | --- |
| Host board | Digilent Arty A7-100T (Artix-7) |
| Camera | Raspberry Pi Camera Module 3 (IMX708), MIPI CSI-2, clock and two data lanes |
| PCB | Four layers, 48.5 × 64 mm, components on both sides |
| FPGA interface | LVDS over two Pmod connectors (JB and JC) |
| Power input | 3.3 V from the Pmod connectors |
| Revision | REV2 |

## Hardware Design

### MIPI to LVDS

The Artix-7 can't receive the camera's MIPI CSI-2 signals directly. An MC20901 converts the clock and the two data lanes to LVDS, which go to the FPGA through Pmod JB and JC.

### High-speed layout

The differential pairs run on F.Cu and B.Cu, and both inner layers are solid ground planes. I chose a 7628 prepreg stack-up and set the pair gap to 0.15 mm. I used JLCPCB's impedance calculator to size the traces for 100 Ω differential impedance. I matched the lane lengths using meanders near the Pmod headers.

<img src="images/PCB_Layout.png" alt="PCB layout with top-layer routing in red and bottom-layer routing in blue" width="500">

| Parameter | Value |
| --- | --- |
| Stack-up | JLC04161H-7628, 1.6 mm |
| Signal layers | F.Cu and B.Cu |
| Reference planes | In1.Cu and In2.Cu (solid ground) |
| Prepreg to the ground layer | 7628, 0.21 mm |
| Pair type | Edge-coupled microstrip |
| Target impedance | 100 Ω differential, ±10% |
| Gap | 0.15 mm |
| Trace width | 0.1826 mm |

### Impedance review

JLCPCB's engineers reviewed my impedance calculations and confirmed that the trace width and spacing needed no changes.

### Power

The board runs from the Pmod 3.3 V supply, filtered with ferrite beads and a π filter at the input.

| Rail | Regulator | Supplies |
| --- | --- | --- |
| 2.8 V | TLV75528 LDO | Camera analog |
| 1.8 V | TLV75518 LDO | Camera I/O, 24 MHz oscillator |
| 1.1 V | TLV62568 buck | Camera core |
| 2.5 V | TLV75525 LDO | MC20901 I/O |
| 1.2 V | TLV75512 LDO | MC20901 core |

### Other parts

An LSF0102 shifts the camera's I2C from 3.3 V to 1.8 V, and an SN74LVC1T45 does the same for the reset line. A 24 MHz oscillator drives the sensor clock. Four ground test points at the corners allow ground-noise measurements with a spectrum analyzer. A 3D-printed bracket holds the camera module on the back of the board.

## Revision history

| Revision | Notes |
| --- | --- |
| REV1 | First layout. I miscalculated the clearance below the Pmod headers. In the 3D model, the board extends 0.736 mm below the Arty A7's feet, so the assembly would tilt slightly on a flat surface. |
| REV2 | Replaced the I2C level shifter with an LSF0102. |

## 3D view, camera side

<img src="images/PCB_3D_Camera_Side.png" alt="3D render of the PCB with the IMX708 camera module mounted" width="500">

## 3D view, FPGA side

<img src="images/PCB_3D_FPGA_Side.png" alt="3D render of the side facing the Arty A7" width="500">

## License

© 2026 Michael Kochubey. All rights reserved.

The schematic and PCB layout are my own design. They are shared here for viewing only. Copying them, modifying them or using them in other designs needs my written permission.
