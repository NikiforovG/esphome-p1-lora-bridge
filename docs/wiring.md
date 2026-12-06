# Transmitter wiring

This guide connects the customer P1 port on a Sagemcom MS212 SMR5.5 (Dutch DSMR 5) to a LilyGO T3 LoRa32 V1.6.1 transmitter. The meter powers the board. A BC547 inverts the data signal and a 3.3 V pull-up sets the voltage at GPIO34. The apartment receiver only needs its antenna and USB supply.

**Use one power source at a time.** This circuit joins P1 power to the LilyGO 5V pin. Unplug the RJ12 before connecting USB to the transmitter. Start assembly with both cables unplugged.

## Parts

- Two LilyGO T3 LoRa32 V1.6.1 boards with SX1276 radios and 868 MHz antennas.
- An RJ12 6P6C P1 breakout with all six contacts accessible, one BC547 NPN transistor, two 10 kΩ resistors (R1 and R2) and one 1 kΩ resistor (R3), all resistors ¼ W.
- Isolated-pad perfboard with room for 12 columns × 10 rows, nine male-to-female jumper wires for the detachable harness below, insulation and an enclosure.
- A multimeter with continuity and DC voltage ranges, soldering tools, a micro-USB data cable for flashing and a USB supply for the receiver.

## Connections

![P1 inverter schematic. R1 pulls DATA up to 5 V, R2 feeds the BC547 base and R3 pulls its collector up to 3.3 V at GPIO34.](images/p1-interface.svg)

**DATA** is the meter side of the inverter. **OUT** is the collector, where R3 pulls up to **3V3**. The [transmitter config](../configs/p1-tx.yaml) reads OUT on GPIO34 at 115200 baud, 8N1, with normal UART polarity.

### 1. Map the RJ12 plug and label the leads

Hold the **loose plug** with its nose toward you and the latch down. Pin 1 is on your right. The meter socket is the mirror image. In continuity mode, probe one gold contact and find its matching breakout pin. Repeat for all six and label them by number. Wire colours vary between cables. [DSMR connector views and pin assignments, figure 5-1](https://www.netbeheernederland.nl/sites/default/files/2024-02/dsmr_5.0.2_p1_companion_standard.pdf#page=6)

![RJ12 plug viewed nose-on, latch down. The contacts read 6, 5, 4, 3, 2, 1 from left to right.](images/rj12-plug.png)

| P1 pin | Signal | Perfboard hole | Connection |
| --- | --- | --- | --- |
| 1 | +5 V | B2 | Supplies LilyGO 5V, pin 2 and R1 |
| 2 | Data request | B3 | Held at +5 V to request telegrams |
| 3 | Data ground | K2 | Common ground |
| 4 | Unused | — | Leave open |
| 5 | DATA | F2 | Junction of R1 and R2 |
| 6 | Power ground | K3 | Common ground with pin 3, LilyGO GND and the emitter |

For a breakout with exposed header pins, cut nine jumper wires so each connector keeps a length of wire. Five female ends will slide onto the five used P1 pins. Four more female ends will run from the perfboard to the LilyGO. Save four matching male ends to solder to the LilyGO in step 4. Label both halves of each connection and keep the RJ12 cable intact.

### 2. Populate the component side

On the empty perfboard, check that adjacent pads are electrically separate. With the component side up, label columns **A–L** from left to right and rows **1–10** from top to bottom. Mark the same A1 hole on both faces so you can find it after flipping the board.

![Component-side layout with A1 at upper left, showing the resistor ends, transistor terminals and nine wire entry points.](images/perfboard-components.png)

Measure the loose resistors before fitting them. For the BC547 shown, the flat face points toward row 10. Confirm the collector, base and emitter on the datasheet for your part before soldering.

![Component-side render with the three resistors lying flat and the BC547 fitted in row 6.](images/perfboard-components-render.jpg)

| Part | Component-side holes |
| --- | --- |
| R3 · 1 kΩ | E4 to I4, from 3V3 to OUT |
| R1 · 10 kΩ | B6 to F6, from 5V to DATA |
| BC547 | Collector at I6, base at J6, emitter at K6 |
| R2 · 10 kΩ | F8 to J8, from DATA to the base |

Insert the five P1 wires into the holes in step 1. Insert the four LilyGO socket leads at **B4 (5V)**, **E3 (3V3)**, **I3 (OUT to GPIO34)** and **K4 (GND)**. Solder the wires and components on the copper side. Keep the straight resistor offcuts for the links.

### 3. Join the pads on the solder side

Flip the board left to right like a book. Row 1 stays at the top and **A1 is now at the upper right**. Each coloured line below is one continuous electrical connection. Lay a resistor offcut or short length of bare wire along the line and solder it to every filled dot. Start with E3–E4, the shortest link.

![Solder-side map with columns L through A from left to right. The six separate wire links run down columns K, J, I, F, E and B.](images/perfboard-solder.png)

![Solder-side render showing bare wire links with a joint at each connected pad.](images/perfboard-solder-render.jpg)

With USB, P1 and the LilyGO disconnected, check continuity from the first pad of each group to every other pad in that row of the table.

| Connection | Pads that must have continuity |
| --- | --- |
| 3V3 | E3, E4 |
| 5V | B2, B3, B4, B6 |
| DATA | F2, F6, F8 |
| BC547 base | J6, J8 |
| OUT | I3, I4, I6 |
| GND | K2, K3, K4, K6 |

Inspect for stray strands and solder bridges. Check for shorts between **5V and GND**, **3V3 and GND**, and **5V and 3V3** before applying power.

### 4. Fit the four LilyGO leads

The OLED ribbon crosses the header row on this board. Use individual leads so the ribbon stays clear. In the photo the OLED faces you and the LilyGO sticker is on the left. Count only the small header holes. IO34 is fourth from the left on the upper edge. Starting at the right on the lower edge, the three marked holes are 5V, GND and 3V3. [LilyGO T3 V1.6.1 hardware reference](https://github.com/Xinyuan-LilyGO/LilyGo-LoRa-Series/blob/master/docs/en/t3_v161_sx1276/t3_v161_sx1276_hw.md)

![OLED-side photo of the transmitter with IO34 circled on the upper edge and 3.3V, GND and 5V circled on the lower edge.](images/lilygo-contacts.jpg)

1. With the LilyGO unpowered, strip about 3 mm from the cut end of a male jumper. Leave the connector intact. Dry-fit the bare tip through IO34 from the OLED side and route the insulation outward, clear of the ribbon.
2. Turn the board over and read the printed pin label beside the protruding tip. Solder on the metal-shield side, trim the excess and label the lead. Repeat for 5V, 3V3 and GND.
3. Leave the board's IO34 lead and the perfboard's OUT socket disconnected from each other for the bench test. Insulate the exposed male tip.

## Before connecting the meter

### 5. Bench-test the inverter on USB

Leave the RJ12 out of the meter. Fit the transmitter antenna and connect **only 5V, 3V3 and GND** between the LilyGO and perfboard. Power the LilyGO by USB. Set the multimeter to DC volts and clip the black probe to **K4 (GND)**. Check for about **+5 V at B4** and **+3.3 V at E3**. If the rails are correct, leave the red probe on **I3 (OUT)** for all three checks.

| Action at F2 (DATA) | Expected voltage at I3 (OUT) |
| --- | --- |
| Leave F2 open | Near 0 V |
| Temporarily link F2 to K4 (GND) | About +3.3 V |
| Remove the temporary link | Near 0 V again |

If OUT stays fixed or approaches 5 V, unplug USB. Check the BC547 terminal order, the resistor values, the supply end of R3 at E4 and the six solder links. Repeat the test before connecting GPIO34.

### 6. Switch to meter power and confirm a reading

1. Flash both boards over USB as described in [Build and install](../README.md#build-and-install), with both antennas fitted and the transmitter's RJ12 unplugged. Power the receiver from its USB adapter.
2. Unplug transmitter USB and detach all four LilyGO leads from the perfboard. Fit the five labelled sockets to their mapped P1 breakout pins. Clip the black probe to K4 and the red probe to B4, then plug the RJ12 into the meter's customer P1 port. Expect about **+5 V**. If the reading is zero or negative, unplug P1 and check the plug mapping.
3. Unplug P1. Connect the four matching LilyGO leads, including **I3 (OUT) to GPIO34**. Insulate the solder side and secure the harness to the enclosure with slack at the joints. The [printable bridge case](../README.md#printable-cases) can be resized to fit your assembly. Reconnect P1 to power the transmitter.
4. The transmitter’s OLED and LEDs will usually stay dark on P1 power. To confirm it is sending readings, allow two five-minute reporting intervals and look for **P1 fresh** on the receiver OLED. In Home Assistant, open **p1-rx**, check that **P1 radio data fresh** is on and compare **Grid import tariff 1** with the meter's **1.8.1** total. [Receiver diagnostics](../README.md#reading-the-receiver-diagnostics)

The perfboard layout, solder maps and board photo are adapted from the *P1 Wiring Atlas Illustrated*. The inverter circuit follows [plan-d-io’s P1 interface](https://github.com/plan-d-io/P1-dongle/wiki/Build:-DIY-instructions).

Guide and illustrations by gleb, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
