# canwatchesp32: listen-only CAN intrusion detector for the Arduino Nano ESP32

A listen-only CAN intrusion detector that plugs into a car's OBD-II port and raises an alert, naming the responsible message ID, when any ID arrives faster than it normally does. This is the ESP32 version of [canwatch](https://github.com/mickvaites/canwatch), the retrofit prototype from a PhD thesis on detecting and explaining anomalies in in-vehicle networks (Section 9.3). It costs about £64. It runs the v2 detector only (no state layer, no evidence files), and needs a laptop for the learning drives. It is the microcontroller route Section 9.3 mentions, and the step towards a production device.

![ESP32 wiring](figures/fig4_esp32_wiring.png)

**Why these parts.** The **Arduino Nano ESP32** (ESP32-S3) has a CAN controller built in (Espressif call it TWAI) that has a listen-only mode, plus Wi-Fi and an RGB LED. It is an official Arduino board, so it uses the normal Arduino IDE. The **Adafruit CAN Pal** (TJA1051T/3) is a 3.3 V CAN transceiver with a **silent pin**: tied to 3.3 V, it switches the transmitter off in hardware. So this version is listen-only twice over, with the software setting and the wiring both preventing transmission. It also has a termination switch, which must be OFF in the car. Boards with a transceiver built in (such as the LILYGO T-CAN485) were not chosen: the T-CAN485's power input is rated to 12 V, below a running car's 14.4 V, and it has no silent pin.

**Bill of materials:** [`bill_of_materials.csv`](bill_of_materials.csv). Both main parts were out of stock at The Pi Hut on 18 December 2026. CPC Farnell, RS and Rapid stock the Nano ESP32; Pimoroni and Adafruit stock the CAN Pal.

| # | Part | Qty | Price |
|---|---|---|---|
| 1 | Arduino Nano ESP32 with headers (ABX00083) | 1 | £18.10 |
| 2 | Adafruit CAN Pal, TJA1051T/3 (product 5708) | 1 | £3.60 |
| 3 | Stripboard (Veroboard), 2.54 mm, at least 24 holes × 17 strips | 1 | ~£4 |
| 4 | 15-way 2.54 mm female headers (for the Nano) and solid insulated link wire | 2 + wire | ~£3 |
| 5 | OBD-II male to open-ended pigtail, about 1 m | 1 | ~£10 |
| 6 | 12 V car socket to USB-C adapter | 1 | ~£12 |
| 7 | USB-C data cable, 1 m | 1 | ~£5 |
| 8 | Small enclosure + cable gland | 1 | ~£6 |
| 9 | Ferrules and heat-shrink | 1 | ~£2 |
| | **Total** | | **about £64** |

## Wiring

| From | To |
|---|---|
| CAN Pal VCC | Nano 3V3 |
| CAN Pal **SLNT** | Nano **3V3** (silent: transmitter off) |
| CAN Pal GND | Nano GND |
| CAN Pal RX | Nano D9 (GPIO18) |
| CAN Pal TX | Nano D8 (GPIO17) |
| CAN Pal terminal H | OBD pin 6 (CAN-High) |
| CAN Pal terminal L | OBD pin 14 (CAN-Low) |
| CAN Pal terminal GND | OBD pin 5 (signal ground) |
| CAN Pal termination switch | **OFF** |
| OBD pin 16 (+12 V) and all other wires | not connected, insulated |

## Software

1. Install the **Arduino IDE 2**. In Boards Manager install **esp32 by Espressif Systems** (tested with 3.3.9), then select **Tools → Board → esp32 → Arduino Nano ESP32**.
2. Open `canwatch_esp32/canwatch_esp32.ino`. In `config.h`, set `CW_BITRATE` (500000 for most cars) and change `CW_WIFI_PASSWORD`. Upload. With no model loaded, it starts in **record** mode and the LED is blue.
3. **Learning drives.** Plug the Nano into a laptop (it powers from the laptop's USB) and record each operating state, one recording per state (ignition on, cold start, idle, urban, motorway, parking, night/rain), plus one separate ordinary drive of 30+ minutes tagged `calibrate` for the threshold:
   ```
   pip install pyserial numpy
   python3 tools/serial_record.py --port /dev/cu.usbmodem101 --tag idle --minutes 10
   ```
   (Windows: `--port COM5`. The Arduino IDE shows the port name.) Close the Arduino Serial Monitor first, because only one program can use the port.
4. **Build the model on the laptop** with `laptop/canwatch.py` (Python 3 + numpy), then turn it into a header file for the sketch:
   ```
   python3 laptop/canwatch.py build --learn 'learn/*.log' --calibrate 'learn/calibrate__*.log' --no-states -o model.json
   python3 tools/export_model_h.py model.json > canwatch_esp32/model.h
   ```
5. Upload the sketch again. It now starts in **watch** mode. Then:
   - The LED blinks green while it watches and flashes red for 10 s after an alert.
   - Alerts are printed over USB as JSON lines, for example `ALERT {"top_id":"0D0","reason":"ID 0D0 sent 200 frames in 1 s (normally 100)",...}`.
   - The status page is on Wi-Fi network `canwatch` at `http://192.168.4.1/`. It also shows the controller's count of frames missed, which should stay at 0.
   - In the Serial Monitor, type `record`, `watch` or `status` to switch mode or check.


## Building it on stripboard

![Stripboard layout](figures/fig5_stripboard.png)

The layout uses a piece of 2.54 mm stripboard (Veroboard) 24 holes wide and 17 strips high, with the strips running left to right. The Nano ESP32 plugs into two 15-way female headers so it can be removed for programming. The CAN Pal sits on its own 7-way male header, turned so its header runs down column O and its screw terminal faces outwards.

1. **Check the pin labels.** The drawing assumes the Nano's usual pin order: looking from the top with the USB socket at the top, the left side reads D13, 3V3, B0, A0–A7, VBUS, B1, GND, VIN, and the right side D12, D11 … D2, GND, RST, RX0, TX1. The CAN Pal header, with the screw terminal pointing right, reads Vcc, GND, RX, TX, SLNT, CANH, CANL from top to bottom. Compare both with the silkscreen on your boards before cutting.
2. **Cut the strips** on the copper side, with a spot-face cutter or a 3.5 mm drill turned by hand. The right-hand drawing shows the copper side, mirrored:
   - column **F**, rows 1 to 15 (between the Nano's two rows of pins)
   - column **K**, rows 2, 3, 6, 7 and 8 (so D11, D10, D7, D6 and D5 are not joined to the CAN Pal)
3. **Fit the four wire links** on the component side, using insulated solid wire:
   - **B2 to B0** and **M0 to M2**: carry 3.3 V from the Nano's 3V3 pin along row 0 to the CAN Pal's Vcc row
   - **N2 to N6**: ties SLNT to 3.3 V, which switches off the transmitter
   - **M3 to M12**: joins the CAN Pal's GND to the Nano's GND
4. **Solder the headers**: two 15-way female headers in columns C and I, rows 1 to 15, and the CAN Pal's 7-way header in column O, rows 2 to 8.
5. **Check with a meter before fitting the boards.** Each of these pairs should read as connected: C2 and O2 (3V3 to Vcc), O6 and O2 (SLNT to Vcc), I12 and O3 (GND), I4 and O4 (D9 to RX), I5 and O5 (D8 to TX). Each of these should read as open: C2 and I2, I2 and O2, I6 and O6, O2 and O3, and every pair of neighbouring rows.
6. Fit the Nano and the CAN Pal, set the CAN Pal's **termination switch to OFF**, and wire the OBD pigtail to its screw terminal: pin 14 to L, pin 5 to GND, pin 6 to H.

Rows 4 and 5 are left uncut, so the copper strips themselves join the CAN Pal's RX to D9 (GPIO18) and TX to D8 (GPIO17), matching `config.h`.

## How it was checked

- `canwatch_esp32/canwatch_core.h` holds the detector in plain C++. `tests/compare_with_python.py` compiles that same file on a PC and runs it beside the Python detector on synthetic traffic: normal driving, a 60 frames/s injection, a flood, a never-seen ID and a slow 4 frames/s injection. **All 599 one-second windows matched**: same score, same named ID, same alert decision. The Python detector itself reproduces the thesis results on the ROAD dataset (99.4% of injected attack seconds detected at the thesis false-alarm budget); see the Raspberry Pi version, [canwatch](https://github.com/mickvaites/canwatch).
- The sketch compiles for the Arduino Nano ESP32 with esp32 core 3.3.9. It uses 30% of flash and 25% of RAM with a 120-ID model.
- It has **not been run on a physical board yet**. For a bench test, connect the CAN Pal's H, L and GND to a bus that has another node to acknowledge frames, such as the two linked channels of the Raspberry Pi build in [canwatch](https://github.com/mickvaites/canwatch), then replay a ROAD capture with `canplayer`. A listen-only node never acknowledges, so it cannot be the only receiver.

## Files

| Path | What it is |
|---|---|
| `canwatch_esp32/` | Arduino sketch: `canwatch_core.h` (detector), `app.h` (CAN, LEDs, Wi-Fi), `config.h` (settings), `model.h` (learned model) |
| `tools/serial_record.py` | Records learning drives over USB on a laptop |
| `tools/export_model_h.py` | Turns model.json into model.h |
| `laptop/canwatch.py`, `laptop/model.py` | Builds model.json from the recordings (from the Raspberry Pi version) |
| `tests/` | C++ core test and comparison with the Python detector (`python3 tests/compare_with_python.py`) |
| `bill_of_materials.csv` | Parts list |

**Use it only on a vehicle you own or have permission to instrument.** Many newer cars put the OBD-II port behind a security gateway that passes only diagnostic traffic; if the device sees no frames with the ignition on, that is the likely reason.

## Licence

MIT, see `LICENSE`.
