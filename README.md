# ESPHome P1 LoRa bridge

Read a Dutch DSMR 5 smart meter in a basement and bring its electricity and gas readings into Home Assistant over LoRa. Two LilyGO boards form the bridge. Only the apartment receiver needs Wi-Fi.

| Device | Role | Power |
| --- | --- | --- |
| [p1-tx.yaml](p1-tx.yaml) | Reads P1 telegrams on GPIO34 and sends an encrypted snapshot every five minutes when fresh meter data is available | Smart meter P1 port |
| [p1-rx.yaml](p1-rx.yaml) | Receives snapshots, tracks delivery and exposes sensors through the ESPHome native API | Micro-USB adapter |

Both boards load the same [radio settings](packages/radio.yaml) at 868.3 MHz, SF10, 125 kHz bandwidth and coding rate 4/5.

**Field setup.** The bridge runs between a Sagemcom MS212 SMR5.5 in a basement meter cupboard and an apartment, using two LilyGO T3 LoRa32 V1.6.1 868 MHz boards with their supplied antennas. During commissioning, three beacons from the cupboard arrived at −114 to −113 dBm RSSI and +3.5 to +5.5 dB SNR. These were individual receptions. The receiver diagnostics below track delivery over time.

## Build and install

1. Assemble and bench-test the transmitter interface using the [parts list, wiring diagram and voltage checks](docs/wiring.md). Fit both antennas. Keep the transmitter's RJ12 disconnected during USB flashing.
2. Place the two device YAMLs in your ESPHome Device Builder config directory and keep the shared file at `packages/radio.yaml`. Both configs specify ESPHome **2026.10.0** as their minimum version.
3. For a fresh config directory, copy `secrets.example.yaml` to `secrets.yaml` and replace the placeholders using the commands in the example. For an existing installation, merge the five required entries into your local secrets file. Both boards must use the same `lora_key`.
4. In Device Builder, validate both configs. Plug the apartment receiver into your computer with a micro-USB data cable and install **p1-rx**. Repeat with **p1-tx** on the basement board. USB is also the update path for the transmitter. The receiver supports OTA.
5. Put the receiver on its USB adapter. In Home Assistant, open **Settings → Devices & services → ESPHome** and configure the discovered receiver. Enter its API encryption key if prompted. For manual setup, use the receiver's LAN IP or `p1-rx.local`.
6. Disconnect transmitter USB, then connect it to P1 as described in the wiring guide. The transmitter can run with its OLED and LEDs dark. It has no Wi-Fi and can appear offline in Device Builder.
7. Allow two five-minute reporting intervals. On **p1-rx**, look for **P1 radio data fresh** and compare **Grid import tariff 1** with the meter's **1.8.1** total. This checks the path from the meter through both radios to Home Assistant.

## Meter readings

| Receiver entities | Unit | Meaning |
| --- | --- | --- |
| Grid import tariff 1 / 2 | kWh | Cumulative energy drawn on each tariff |
| Grid export tariff 1 / 2 | kWh | Cumulative energy returned on each tariff |
| Grid import power / Grid export power | kW | Instantaneous power at the sampled telegram |
| Gas total | m³ | Cumulative gas volume when supplied in the telegram |

Use the tariff totals as Home Assistant Energy dashboard inputs. The power readings are five-minute snapshots. The TX checks every 300 seconds and assigns a sequence number only if it has received an import-power reading within the last 30 seconds. Gas uses M-Bus channel 1 by default. If electricity arrives but gas is absent, check the meter's gas channel before changing `gas_mbus_id`.

## Reading the receiver diagnostics

| Entity | Interpretation |
| --- | --- |
| P1 radio data fresh | On for 15 minutes after the last accepted new snapshot sequence. Import and export power also time out after 15 minutes. |
| P1 snapshot sequence | Counter assigned by the transmitter. A transmitter reboot restarts the counter. |
| P1 snapshot arrival interval | Seconds between two successive accepted sequence updates, measured at the receiver. |
| P1 snapshots missed since previous arrival | Gap between those sequence numbers, minus one. This is a per-arrival count. |
| LoRa packet RSSI / LoRa packet SNR | Strength (dBm) and signal-to-noise ratio (dB) of the last radio packet seen by the receiver. Use the sequence and freshness entities to confirm delivery from the transmitter. |
| Wi-Fi RSSI | Signal strength between the apartment receiver and its access point, sampled every 60 seconds. |

For example, **41 → 42 after ten minutes** means a long interval with zero missing numbered snapshots. **41 → 44** means two numbered snapshots were missed if both belong to the same transmitter run. After receiver startup or a decrease in sequence number, the next reading establishes a baseline and the interval and missed count are unknown. Duplicate sequence numbers do not refresh that baseline. A missed count alone cannot identify the cause of the gap.

## Credits

The two-board design and choice of LilyGO hardware draw on plan-d-io's P1 LoRa project. The transistor interface follows their P1 dongle wiring. These device configs use ESPHome's DSMR parser, SX127x radio driver, encrypted Packet Transport and native Home Assistant API. [Original LoRa project](https://github.com/plan-d-io/P1-LoRa-receiver) · [P1 interface design](https://github.com/plan-d-io/P1-dongle/wiki/Build:-DIY-instructions) · [ESPHome DSMR](https://esphome.io/components/sensor/dsmr/) · [ESPHome SX127x Packet Transport](https://esphome.io/components/packet_transport/sx127x/)
