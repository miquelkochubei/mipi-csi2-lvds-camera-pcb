# MIPI CSI-2 Camera PCB for the Arty A7 FPGA

A 4-layer PCB, designed in KiCad, that connects a Raspberry Pi Camera Module 3 (Sony IMX708) to the Arty A7-100T FPGA board. It is part of my B.Sc. final project at Shenkar.

<img src="images/PCB_Layout.png" alt="PCB layout, top layer in red and bottom in blue" width="500">

PCB layout, top layer in red and bottom layer in blue.

Full schematic: [Diploma_Project_Camera_Module_REV1.pdf](Diploma_Project_Camera_Module_REV1.pdf)

## Specifications

| Parameter | Value |
|---|---|
| Host board | Digilent Arty A7-100T (Artix-7) |
| Camera | Raspberry Pi Camera Module 3 (IMX708), MIPI CSI-2, clock + 2 data lanes |
| PCB | 4 layers, 48.5 x 64 mm, parts on both sides |
| Interface to the FPGA | LVDS over two Pmod connectors (JB, JC) |
| Power input | 3.3V from the Pmod connectors |

## Hardware Design

### MIPI to LVDS

The Artix-7 can't receive the camera's MIPI D-PHY signals directly. An MC20901 converts the clock and the two data lanes to LVDS, which go to the FPGA through Pmod JB and JC.

### High-speed layout

I chose a 7628 prepreg stack-up and set the gap of the differential pairs to 0.15 mm. The manufacturer's impedance calculator then gave the trace width for 100Ω. Both inner layers are solid ground. All lanes are length-matched, and the meanders near the Pmod headers make up the difference.

| Parameter | Value |
|---|---|
| Stack-up | JLC04161H-7628, 1.6 mm |
| Prepreg to the ground layer | 7628, 0.21 mm |
| Pair type | Edge-coupled, not coplanar |
| Target impedance | 100Ω differential |
| Gap | 0.15 mm |
| Trace width | 0.1826 mm |

### Power

The board runs from the Pmod 3.3V, filtered with ferrite beads and a π filter at the input.

| Rail | Regulator | Supplies |
|---|---|---|
| 2.8V | TLV75528 LDO | Camera analog |
| 1.8V | TLV75518 LDO | Camera I/O, 24 MHz oscillator |
| 1.1V | TLV62568 buck | Camera core |
| 2.5V | TLV75525 LDO | MC20901 I/O |
| 1.2V | TLV75512 LDO | MC20901 core |

### Other parts

A PCA9306 shifts the camera's I2C from 3.3V to 1.8V, and an SN74LVC1T45 does the same for the reset line. A 24 MHz oscillator drives the sensor clock. Four ground test points at the corners allow ground-noise measurement with a spectrum analyzer between opposite corners. The camera module sits in a 3D-printed bracket on the back of the board.

## 3D view, camera side

<img src="images/PCB_3D_Camera_Side.png" alt="PCB 3D view, camera side" width="500">

## 3D view, FPGA side

<img src="images/PCB_3D_FPGA_Side.png" alt="PCB 3D view, FPGA side" width="500">

## License

© 2026 Michael Kochubey. All rights reserved.

The schematic and PCB layout are my own design. They are shared here for viewing only. Copying them, modifying them or using them in other designs needs my written permission.
