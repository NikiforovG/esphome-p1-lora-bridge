# ESPHome P1 LoRa bridge

Two LilyGO boards relay electricity and gas readings over LoRa from a Dutch DSMR 5 smart meter in a ground-floor cupboard to a receiver in a fourth-floor apartment. Only the apartment receiver needs Wi-Fi to send the readings to Home Assistant.

| Device | Role | Power |
| --- | --- | --- |
| [p1-tx.yaml](configs/p1-tx.yaml) | Reads P1 telegrams on GPIO34 and sends an encrypted snapshot every five minutes when fresh meter data is available | Smart meter P1 port |
| [p1-rx.yaml](configs/p1-rx.yaml) | Receives snapshots, tracks delivery and exposes sensors through the ESPHome native API | Micro-USB adapter |

Both boards load the same [radio settings](configs/packages/radio.yaml) at 868.3 MHz, SF10, 125 kHz bandwidth and coding rate 4/5.

**Field setup.** This installation uses a Sagemcom MS212 SMR5.5 and two LilyGO T3 LoRa32 V1.6.1 868 MHz boards with their supplied antennas. The [fourth-floor signal history](#fourth-floor-signal-history) shows **−108 dBm RSSI** and **+9.00 dB SNR** at the time of capture.

## Build and install

1. Follow the [illustrated transmitter wiring guide](docs/wiring.md) through the USB bench test. Fit both antennas. Keep the transmitter's RJ12 disconnected during USB flashing.
2. Copy the two device YAMLs and the `packages/` folder from [configs/](configs/) into your ESPHome Device Builder config directory. Both devices require ESPHome **2026.10.0** or later.
3. Use the [secrets example](configs/secrets.example.yaml) to create `secrets.yaml` alongside the device files and replace the placeholders. If you already have a secrets file in Device Builder, merge any missing entries and keep the receiver’s existing `lora_api_key`. If you run ESPHome directly from a clone, keep your local secrets file at `configs/secrets.yaml`. Both boards must use the same `lora_key`.
4. In Device Builder, validate both configs. Device Builder needs internet access to download the Terminus 8×16 OLED font on the first receiver build. Plug the apartment receiver into your computer with a micro-USB data cable and install **p1-rx**. Repeat with **p1-tx** on the ground-floor transmitter. Future receiver updates use encrypted OTA with the receiver’s API key. Update the transmitter over USB.
5. Put the receiver on its USB adapter. In Home Assistant, open **Settings → Devices & services → ESPHome** and configure the discovered receiver. Enter its API encryption key if prompted. For manual setup, use the receiver's LAN IP or `p1-rx.local`.
6. Disconnect transmitter USB, then connect it to P1 as described in the wiring guide. Expect the transmitter’s OLED and LEDs to stay dark on meter power, even while it sends readings. The USB-powered receiver’s LEDs may blink. The transmitter has no Wi-Fi and can appear offline in Device Builder.
7. Allow two five-minute reporting intervals. Look for **P1 fresh** on the receiver’s OLED. In Home Assistant, open **p1-rx**, check that **P1 radio data fresh** is on and compare **Grid import tariff 1** with the meter's **1.8.1** total.

## Printable cases

The LilyGO board cases are based on jeepers01’s [TTGO Lora32 T3 Slimline Case](https://www.printables.com/model/513743-ttgo-lora32-t3-slimline-case) (CC BY-NC-SA). The original micro-USB opening was too small for the plug used in this build. Revision **v32** enlarges the opening.

| Part | Print (STL) | Edit (STEP) |
| --- | --- | --- |
| Receiver · v32 board case | [STL](3d_models/TTGO%20lora32%20T3%20v1.6.1%20Case%20v32.stl) | [STEP](3d_models/TTGO%20lora32%20T3%20v1.6.1%20Case%20v32.step) |
| Transmitter · v32 TX board case | [STL](3d_models/TTGO%20lora32%20T3%20v1.6.1%20Case%20v32%20TX.stl) | [STEP](3d_models/TTGO%20lora32%20T3%20v1.6.1%20Case%20v32%20TX.step) |
| Board case lid · v31 | [STL](3d_models/TTGO%20lora32%20T3%20v1.6.1%20Lid%20v31.stl) | [STEP](3d_models/TTGO%20lora32%20T3%20v1.6.1%20Lid%20v31.step) |
| P1 bridge case for the wired interface | [STL](3d_models/P1%20Bridge%20Case.stl) | [STEP](3d_models/P1%20Bridge%20Case.step) |

The P1 bridge case fits the finished perfboard and wiring used here. Measure your assembled board, including the solder joints and the space the leads need to bend. Adjust the STEP model to those dimensions before printing.

In your slicer, split the bridge STL into two objects (case and lid) so you can position them independently. The STLs import on edge. Use the slicer’s **Place on face** tool to lay each part’s flat outer face on the build plate before slicing.

## Meter readings

| Receiver entities | Unit | Meaning |
| --- | --- | --- |
| Grid import tariff 1 / 2 | kWh | Cumulative energy drawn on each tariff |
| Grid export tariff 1 / 2 | kWh | Cumulative energy returned on each tariff |
| Grid import power / Grid export power | kW | Instantaneous power at the sampled telegram |
| Gas total | m³ | Cumulative gas volume when supplied in the telegram |

Use the tariff totals as Home Assistant Energy dashboard inputs. The power readings are five-minute snapshots. The TX checks every 300 seconds and assigns a sequence number only if it has received an import-power reading within the last 30 seconds. Gas uses M-Bus channel 1 by default. If electricity arrives but gas is absent, check the meter's gas channel before changing `gas_mbus_id`.

## Reading the receiver diagnostics

The receiver’s onboard OLED shows radio diagnostics even when Home Assistant is unavailable. It shows **Waiting for P1** until the first accepted snapshot, then **P1 fresh** and its age in minutes. At 15 minutes it changes to **P1 stale**. RSSI and SNR describe the last radio packet heard, which can arrive even while the screen is waiting for a valid snapshot. The transmitter’s OLED stays off to conserve P1 power. [LilyGO receiver display and I²C pins](https://devices.esphome.io/devices/lilygo-t3-lora32-v161/#oled-display-configuration)

| Entity | Interpretation |
| --- | --- |
| P1 radio data fresh | On for 15 minutes after the last accepted new snapshot sequence. Import and export power also time out after 15 minutes. |
| P1 snapshot sequence | Counter assigned by the transmitter. A transmitter reboot restarts the counter. |
| P1 snapshot arrival interval | Seconds between two successive accepted sequence updates, measured at the receiver. |
| P1 snapshots missed since previous arrival | Gap between those sequence numbers, minus one. This is a per-arrival count. |
| LoRa packet RSSI / LoRa packet SNR | Strength (dBm) and signal-to-noise ratio (dB) of the last radio packet seen by the receiver. Use the sequence and freshness entities to confirm delivery from the transmitter. |
| Wi-Fi RSSI | Signal strength between the apartment receiver and its access point, sampled every 60 seconds. |

For example, **41 → 42 after ten minutes** means a long interval with zero missing numbered snapshots. **41 → 44** means two numbered snapshots were missed if both belong to the same transmitter run. After receiver startup or a decrease in sequence number, the next reading establishes a baseline and the interval and missed count are unknown. Duplicate sequence numbers do not refresh that baseline. A missed count alone cannot identify the cause of the gap.

### Fourth-floor signal history

Home Assistant groups the receiver’s packet measurements into five-minute intervals in these history charts.

| LoRa packet RSSI | LoRa packet SNR |
| --- | --- |
| ![Home Assistant signal strength history at the fourth-floor receiver, with a latest reading of −108 dBm.](docs/images/receiver-rssi.png) | ![Home Assistant signal-to-noise history at the fourth-floor receiver, with a latest reading of +9.00 dB.](docs/images/receiver-snr.png) |

## Final build photos

### Fourth-floor apartment receiver

<img src="docs/images/apartment-receiver.jpg" width="420" alt="The fourth-floor receiver in its printed case with the antenna attached. The OLED reads P1 fresh, age 2 min, RSSI −113 dBm and SNR +6.0 dB.">

*The receiver in its printed case, two minutes after it accepted a meter snapshot.*

### Ground-floor transmitter and P1 interface

The meter cupboard sits well inside the concrete hallway. From this spot, the transmitter reaches the receiver in the fourth-floor apartment. The [signal history](#fourth-floor-signal-history) shows the link in use.

| Meter cupboard and hallway | Meter, P1 interface and transmitter |
| --- | --- |
| ![Open ground-floor meter cupboard beside the concrete hallway, with the entrance visible in the distance.](docs/images/ground-floor-hallway.jpg) | ![P1 cable running from the electricity meter to the interface, with four wires leading to the transmitter.](docs/images/ground-floor-meter-installation.jpg) |

| Transmitter | P1 interface |
| --- | --- |
| ![Transmitter in its printed case with its antenna fitted and OLED dark on meter power.](docs/images/ground-floor-transmitter.jpg) | ![Close-up of the P1 interface in its printed case, showing the opening for the wiring harness.](docs/images/ground-floor-p1-interface.jpg) |

## Credits

The two-board design and choice of LilyGO hardware draw on plan-d-io's P1 LoRa project. The transistor interface follows their P1 dongle wiring. These device configs use ESPHome's DSMR parser, SX127x radio driver, encrypted Packet Transport and native Home Assistant API. [Original LoRa project](https://github.com/plan-d-io/P1-LoRa-receiver) · [P1 interface design](https://github.com/plan-d-io/P1-dongle/wiki/Build:-DIY-instructions) · [ESPHome DSMR](https://esphome.io/components/sensor/dsmr/) · [ESPHome SX127x Packet Transport](https://esphome.io/components/packet_transport/sx127x/)

## Licenses

The ESPHome configs and original P1 bridge case use MIT. The guide and original images use CC BY 4.0. The TTGO board cases and lid use CC BY-NC-SA 4.0. See the [license and attribution guide](LICENSE.md) for the files covered by each license.
