# canwatchesp32: listen-only CAN intrusion detector for the Adafruit Feather ESP32-S3

This is a listen-only CAN intrusion detector that plugs into a car's OBD-II port. It raises an alert, naming the message ID responsible, when any ID arrives faster than it normally does. It is the ESP32 version of [canwatch](https://github.com/mickvaites/canwatch), the retrofit prototype from a PhD thesis on detecting and explaining anomalies in in-vehicle networks (Section 9.3), and costs about £63. It runs the v2 detector only, with no state layer and no evidence files, and it needs a laptop for the learning drives.

## Why these parts

The **Adafruit Feather ESP32-S3** (4 MB flash, 2 MB PSRAM; Adafruit 5477) has a CAN controller built into its chip. Espressif call it TWAI, and it has a listen-only mode. The board also has Wi-Fi, a NeoPixel status LED and USB-C, and it programs from the normal Arduino IDE. The **Adafruit CAN Pal** (TJA1051T/3; Adafruit 5708) is a 3.3 V CAN transceiver with a **silent pin**. Tied to 3.3 V, that pin switches the transmitter off in hardware. So this version is listen-only twice over: the software setting and the wiring each prevent transmission. The CAN Pal also has a termination switch, which must be OFF in the car. Both parts come from Pimoroni.

The same sketch still builds for an **Arduino Nano ESP32**. It picks that board's pins automatically (D8 and D9) and uses its RGB LED. The stripboard layout below is for the Feather.

## Bill of materials

The full list is in [`bill_of_materials.csv`](bill_of_materials.csv). Prices are typical, including VAT; check them at Pimoroni when you order.

| # | Part | Qty | Price |
|---|---|---|---|
| 1 | Adafruit Feather ESP32-S3, 4 MB flash + 2 MB PSRAM (Adafruit 5477), Pimoroni | 1 | ~£17 |
| 2 | Adafruit CAN Pal, TJA1051T/3 (Adafruit 5708), Pimoroni | 1 | ~£4 |
| 3 | Feather female header kit, 12-pin + 16-pin (Adafruit 2886), Pimoroni | 1 | ~£1 |
| 4 | Stripboard (Veroboard), 2.54 mm, at least 26 holes × 20 strips | 1 | ~£4 |
| 5 | Solid insulated link wire | 1 | ~£2 |
| 6 | OBD-II male to open-ended pigtail, about 1 m | 1 | ~£10 |
| 7 | 12 V car socket to USB-C adapter | 1 | ~£12 |
| 8 | USB-C data cable, 1 m | 1 | ~£5 |
| 9 | Small enclosure + cable gland | 1 | ~£6 |
| 10 | Ferrules and heat-shrink | 1 | ~£2 |
| | **Total** | | **about £63** |

## Wiring

![ESP32 wiring](figures/fig4_esp32_wiring.png)

| From | To |
|---|---|
| CAN Pal Vcc | Feather 3V |
| CAN Pal **SLNT** | Feather **3V** (silent: transmitter off) |
| CAN Pal GND | Feather GND |
| CAN Pal RX | Feather pin 6 (GPIO6) |
| CAN Pal TX | Feather pin 5 (GPIO5) |
| CAN Pal terminal H | OBD pin 6 (CAN-High) |
| CAN Pal terminal L | OBD pin 14 (CAN-Low) |
| CAN Pal terminal GND | OBD pin 5 (signal ground) |
| CAN Pal termination switch | **OFF** |
| OBD pin 16 (+12 V) and all other wires | not connected, insulated |

## Building it on stripboard

![Stripboard layout](figures/fig5_stripboard.png)

The layout uses a piece of 2.54 mm stripboard (Veroboard) 26 holes wide and 20 strips high, with the strips running left to right. The Feather plugs into the 16-way and 12-way female headers, so it can be removed. The CAN Pal sits on its own 7-way male header, turned so the header runs down column Q and the screw terminal faces outwards.

1. **Check the pin labels.** The drawing shows the Feather from the top with its USB socket at the top. Its long 16-pin side is on the left, reading RST, 3V, NC, GND, A0–A5, SCK, MO, MI, RX, TX, DB. Its short 12-pin side is on the right, level with the bottom twelve, reading BAT, EN, USB, 13, 12, 11, 10, 9, 6, 5, SCL, SDA. The CAN Pal header, with its screw terminal pointing right, reads Vcc, GND, RX, TX, SLNT, CANH, CANL from top to bottom. Compare both with the silkscreen on your boards before cutting.
2. **Cut the strips** on the copper side, with a spot-face cutter or a 3.5 mm drill bit turned by hand. The right-hand drawing shows the copper side, mirrored:
   - column **G**, rows 5 to 16 (between the Feather's two rows of pins)
   - column **M**, rows 11, 12, 15 and 16 (so pins 10, 9, SCL and SDA are not joined to the CAN Pal)
3. **Fit the three wire links** on the component side, using insulated solid wire:
   - **N2 to N11**: 3.3 V from the Feather's 3V row to the CAN Pal's Vcc row
   - **P11 to P15**: ties SLNT to 3.3 V, which switches off the transmitter
   - **O4 to O12**: joins the CAN Pal's GND to the Feather's GND row
4. **Solder the headers**: the 16-way female header in column C, rows 1 to 16; the 12-way in column K, rows 5 to 16; and the CAN Pal's 7-way header in column Q, rows 11 to 17.
5. **Check with a meter before fitting the boards.**
   - These pairs should read as connected: C2 and Q11 (3V to Vcc), Q15 and Q11 (SLNT to Vcc), C4 and Q12 (GND), K13 and Q13 (pin 6 to RX), K14 and Q14 (pin 5 to TX).
   - These pairs should read as open: C13 and K13, K11 and Q11, K15 and Q15, Q11 and Q12, and every pair of neighbouring rows.
6. Fit the Feather and the CAN Pal. Set the CAN Pal's **termination switch to OFF**, and wire the OBD pigtail to its screw terminal: pin 14 to L, pin 5 to GND, pin 6 to H.

Rows 13 and 14 are left uncut, so the copper strips themselves join the CAN Pal's RX to pin 6 and its TX to pin 5, matching `config.h`.

## Software

1. Install the **Arduino IDE 2**. In Boards Manager, install **esp32 by Espressif Systems** (tested with 3.3.9), then select **Tools → Board → esp32 → Adafruit Feather ESP32-S3 2MB PSRAM**.
2. Open `canwatch_esp32/canwatch_esp32.ino`. In `config.h`, set `CW_BITRATE` (500000 for most cars) and change `CW_WIFI_PASSWORD`. Upload. With no model loaded, the sketch starts in **record** mode and the NeoPixel shows blue. If the upload doesn't start, hold BOOT, tap RESET and let go of BOOT, then upload again.
3. **Learning drives.** Plug the Feather into a laptop, which also powers it. Record each operating state: ignition on, cold start, idle, urban, motorway, parking, and night or rain. Then record one separate ordinary drive of 30 minutes or more, tagged `calibrate`, which sets the threshold:
   ```
   pip install pyserial numpy
   python3 tools/serial_record.py --port /dev/cu.usbmodem101 --tag idle --minutes 10
   ```
   On Windows the port looks like `--port COM5`; the Arduino IDE shows its name. Close the Arduino Serial Monitor first, because only one program can use the port.
4. **Build the model on the laptop**, then turn it into a header file for the sketch:
   ```
   python3 laptop/canwatch.py build --learn 'learn/*.log' --calibrate 'learn/calibrate__*.log' --no-states -o model.json
   python3 tools/export_model_h.py model.json > canwatch_esp32/model.h
   ```
5. **Upload the sketch again.** It now starts in **watch** mode:
   - The NeoPixel blinks green while it watches and flashes red for 10 s after an alert.
   - Alerts are printed over USB as JSON lines, for example `ALERT {"top_id":"0D0","reason":"ID 0D0 sent 200 frames in 1 s (normally 100)",...}`.
   - The status page is on the Wi-Fi network `canwatch`, at `http://192.168.4.1/`. It also shows the controller's count of missed frames, which should stay at 0.
   - In the Serial Monitor, type `record`, `watch` or `status`.

## How it was checked

- The detector is plain C++ in `canwatch_esp32/canwatch_core.h`. `tests/compare_with_python.py` compiles that same file on a PC and runs it beside the Python detector on synthetic traffic. The traffic covers normal driving, a 60 frames/s injection, a flood, a never-seen ID and a slow 4 frames/s injection. **All 599 one-second windows matched**: same score, same named ID and same alert decision. The Python detector itself reproduces the thesis results on the ROAD dataset, detecting 99.4% of injected attack seconds at the thesis false-alarm budget; see the Raspberry Pi version, [canwatch](https://github.com/mickvaites/canwatch).
- The sketch compiles with esp32 core 3.3.9 for the Adafruit Feather ESP32-S3 2MB PSRAM (34% of flash and 24% of RAM with a 120-ID model). It also compiles for the Arduino Nano ESP32.
- It has **not been run on a physical board yet**. For a bench test, connect the CAN Pal's H, L and GND to a bus where another node acknowledges frames, then replay a recorded capture with `canplayer`. The Raspberry Pi build in [canwatch](https://github.com/mickvaites/canwatch), with its two channels linked, can serve as that bus. A listen-only node never acknowledges, so it can't be the only receiver.

## Files

| Path | What it is |
|---|---|
| `canwatch_esp32/` | Arduino sketch: `canwatch_core.h` (detector), `app.h` (CAN, LED, Wi-Fi), `config.h` (settings and pins), `model.h` (learned model) |
| `tools/serial_record.py` | Records learning drives over USB on a laptop |
| `tools/export_model_h.py` | Turns model.json into model.h |
| `laptop/canwatch.py`, `laptop/model.py` | Builds model.json from the recordings (from the Raspberry Pi version) |
| `tests/` | C++ core test and comparison with the Python detector (`python3 tests/compare_with_python.py`) |
| `bill_of_materials.csv` | Parts list |

**Use it only on a vehicle you own or have permission to instrument.** Many newer cars put the OBD-II port behind a security gateway that passes only diagnostic traffic; if the device sees no frames with the ignition on, that is the likely reason.

## Licence

MIT, see `LICENSE`.
