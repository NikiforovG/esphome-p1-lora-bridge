# Transmitter wiring

This interface is for the Dutch DSMR 5 P1 port used on the Sagemcom MS212 SMR5.5. The meter powers the basement transmitter, and the BC547 inverts the P1 signal to produce a 3.3 V UART input. The upstairs receiver only needs its antenna and USB supply.

## Parts

- Two LilyGO T3 LoRa32 V1.6.1 boards with SX1276 radios and 868 MHz antennas.
- One RJ12 6P6C P1 breakout, one BC547 NPN transistor, two 10 kΩ resistors and one 1 kΩ resistor (¼ W).
- Isolated-pad perfboard, jumper wires, insulation and an enclosure for the completed assembly.
- A micro-USB data cable for flashing, a USB adapter and cable for the receiver, a multimeter and soldering tools.

## Connections

Map the loose RJ12 cable with an unpowered continuity test. The plug and socket drawings are mirrored. Use the numbered drawing in figure 5-1 to identify contacts, then label your breakout wires. Check the collector, base and emitter against the datasheet for your transistor. [DSMR P1 connector drawing and pin assignments](https://www.netbeheernederland.nl/sites/default/files/2024-02/dsmr_5.0.2_p1_companion_standard.pdf#page=6)

| P1 pin | Signal | Connect to |
| --- | --- | --- |
| 1 | +5 V | LilyGO 5V, P1 pin 2 and one end of R1 (10 kΩ) |
| 2 | Data request | P1 pin 1 to request telegrams |
| 3 | Data ground | Common ground |
| 4 | Unused | Leave open |
| 5 | Data | Other end of R1 and one end of R2 (10 kΩ) |
| 6 | Power ground | Common ground, shared by pin 3, LilyGO GND and the BC547 emitter |

```mermaid
flowchart TD
    V5["P1 pin 1 · +5 V"] --- PWR["LilyGO 5V and P1 pin 2"]
    V5 --- R1["R1 · 10 kΩ"]
    R1 --- DATA["P1 pin 5 · DATA"]
    DATA --- R2["R2 · 10 kΩ"]
    R2 --- B["BC547 base"]
    C["BC547 collector · OUT"] --- RX["LilyGO GPIO34"]
    C --- R3["R3 · 1 kΩ"]
    R3 --- V3["LilyGO 3V3"]
    E["BC547 emitter"] --- GND["LilyGO GND and P1 pins 3, 6"]
```

B, C and E are the three terminals of one BC547. The collector pull-up (R3) goes to **3V3**. The resulting collector voltage feeds GPIO34 with normal UART polarity at 115200 baud, 8N1. [LilyGO T3 V1.6.1 board reference](https://github.com/Xinyuan-LilyGO/LilyGo-LoRa-Series/blob/master/docs/en/t3_v161_sx1276/t3_v161_sx1276_hw.md)

## Before connecting the meter

1. With USB and P1 unplugged and the LilyGO detached, check continuity for each intended wire link and check for shorts between the 5 V, 3.3 V and GND rails.
2. Keep P1 unplugged. Attach the antenna. Connect the perfboard to LilyGO 5V, 3V3 and GND and leave the GPIO34 lead disconnected. Power the LilyGO by USB. Set the multimeter to DC volts and clip its black probe to common ground.
3. Confirm about +5 V and +3.3 V at their respective rails. Measure OUT with the red probe. With DATA open, expect near 0 V. Temporarily connect **DATA (pin 5)** to **GND** and expect about 3.3 V at OUT. Remove that link and expect near 0 V again. If OUT stays fixed or approaches 5 V, unplug USB and recheck the transistor pins and resistor connections before attaching GPIO34.
4. Unplug USB and detach the LilyGO from the perfboard. Connect the RJ12 to the meter's customer P1 port. Verify about **+5 V** on the wire intended for LilyGO 5V relative to common ground. Unplug P1 before attaching the four leads to 5V, 3V3, GND and GPIO34.
5. Insulate the perfboard and secure the wires. Plug in P1 to run the transmitter. Disconnect P1 before plugging USB back into the transmitter. This build joins P1 power to the board's 5 V rail.
