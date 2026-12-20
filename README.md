# canwatchesp32: listen-only CAN intrusion detector for the Adafruit Feather ESP32-S3

This is a listen-only CAN intrusion detector that plugs into a car's OBD-II port. It raises an alert, naming the message ID responsible, when any ID arrives faster than it normally does. This repository holds everything for the ESP32 builds; the Raspberry Pi build, which is the reference and the bench rig, and the rebuilt thesis experiments are in [canwatch](https://github.com/mickvaites/canwatch). It is the ESP32 version of canwatch, the retrofit prototype from a PhD thesis on detecting and explaining anomalies in in-vehicle networks (Section 9.3), and costs about £63. A second, solder-free build on the **Waveshare ESP32-S3-RS485-CAN** (about £38) is described under *Option 2* below, and the OBD-II lead for both is in [OBD_KIT.md](OBD_KIT.md). It runs the v2 detector only, with no state layer and no evidence files, and it needs a laptop for the learning drives.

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

## Option 2: Waveshare ESP32-S3-RS485-CAN (no soldering)

This is a second ESP32 build that needs **no soldering**. The Waveshare ESP32-S3-RS485-CAN is a ready-made board in a small rail-mount case. It has an ESP32-S3 (16 MB flash, 8 MB PSRAM), an isolated CAN transceiver on screw terminals, and a power input that takes 7–36 V. So one OBD-II lead provides both the CAN connection and the power. It runs the same sketch as the Feather build and costs about £38. The Feather build is still the main ESP32 option, because it is listen-only in hardware as well as software.

![Waveshare ESP32-S3-RS485-CAN wiring](figures/fig6_waveshare_wiring.png)

### What is different from the Feather build

- **Listen-only in software only.** The sketch puts the ESP32's CAN controller in listen-only mode, as on the Feather. In that mode it sends no frames, no acknowledgements and no error frames. But Waveshare's documentation shows no way to hold the transceiver's transmitter off in hardware, as the CAN Pal's silent pin does. A software fault or the wrong sketch could therefore transmit. Upload only this sketch, and check the startup banner over USB before you plug it into a car.
- **No status LED** that the sketch can drive. Use the Wi-Fi status page or the USB output instead.
- **Termination jumper.** The board has a 120 Ω termination jumper for CAN. It must **not be fitted** (it isn't, as delivered). The car's bus is already terminated.
- **Power from the OBD socket.** OBD pin 16 is +12 V and is live even with the ignition off, so the board keeps running when the car is parked. Fit a 1 A inline fuse in that wire, and unplug the lead if the car will stand for more than a day or two.
- **No CAN ground wire.** The CAN side is isolated, so OBD pin 5 isn't needed. The power ground goes to OBD pin 4.

### Bill of materials

| # | Part | Qty | Approx. price |
|---|---|---|---|
| 1 | Waveshare ESP32-S3-RS485-CAN (Waveshare direct or Amazon UK) | 1 | ~£16 (US$18.99 list, plus shipping) |
| 2 | OBD-II male to open-ended pigtail, about 1 m, 16 cores | 1 | ~£10 |
| 3 | Inline mini blade fuse holder + 1 A fuse | 1 | ~£5 |
| 4 | Ferrules 0.5 mm² + heat-shrink | 1 | ~£2 |
| 5 | USB-C data cable, 1 m (laptop connection) | 1 | ~£5 |
| | **Total** | | **about £38** |

Prices are estimates. The full list is in `bill_of_materials_waveshare.csv`, and the OBD-II lead is described in [OBD_KIT.md](OBD_KIT.md).

### Wiring

| OBD-II pin | Waveshare terminal |
|---|---|
| 6 (CAN-High) | CAN H |
| 14 (CAN-Low) | CAN L |
| 16 (+12 V, always live) | V+ (power input), through the 1 A inline fuse |
| 4 (chassis ground) | GND (power input) |
| 5 and all other wires | not connected, insulated |

The ESP32-S3 reaches the CAN transceiver on **GPIO15 (TX)** and **GPIO16 (RX)**. The sketch selects these pins itself when the board is set to *ESP32S3 Dev Module* (see `config.h`).

### Software

Follow the steps in *Software* above, with these settings in **Tools**:

- **Board:** esp32 → ESP32S3 Dev Module
- **Flash Size:** 16MB (128Mb)
- **PSRAM:** OPI PSRAM
- **USB CDC On Boot:** Enabled (the board's USB-C goes straight to the ESP32-S3, and this setting sends the sketch's output there)
- **Partition Scheme:** 16M Flash (3MB APP/9.9MB FATFS). The default 1.2 MB app partition is too tight once a large model is compiled in.

To upload, hold **BOOT**, tap **RESET** and let go of BOOT, then upload. Press RESET again afterwards. The startup banner over USB should read `# canwatch_esp32 on Waveshare ESP32-S3-RS485-CAN: ... listen-only`. The learning drives, `serial_record.py`, `export_model_h.py` and the Wi-Fi status page all work exactly as on the Feather.

### How it was checked

The sketch compiles with esp32 core 3.3.9 for the ESP32S3 Dev Module with the settings above: 29% of the 3 MB app partition and 14% of RAM. The CAN pins (GPIO15 TX, GPIO16 RX) come from Waveshare's published pin table, as quoted in several open-source projects that use the board. It has **not been run on a physical board yet**.

## How it was checked (Feather build)

- The detector is plain C++ in `canwatch_esp32/canwatch_core.h`. `tests/compare_with_python.py` compiles that same file on a PC and runs it beside the Python detector on synthetic traffic. The traffic covers normal driving, a 60 frames/s injection, a flood, a never-seen ID and a slow 4 frames/s injection. **All 599 one-second windows matched**: same score, same named ID and same alert decision. The Python detector itself reproduces the thesis results on the ROAD dataset, detecting 99.4% of injected attack seconds at the thesis false-alarm budget; see the Raspberry Pi version, [canwatch](https://github.com/mickvaites/canwatch).
- The sketch compiles with esp32 core 3.3.9 for the Adafruit Feather ESP32-S3 2MB PSRAM (34% of flash and 24% of RAM with a 120-ID model). It also compiles for the Arduino Nano ESP32.
- It has **not been run on a physical board yet**. For a bench test, connect the CAN Pal's H, L and GND to a bus where another node acknowledges frames, then replay a recorded capture with `canplayer`. The Raspberry Pi build in [canwatch](https://github.com/mickvaites/canwatch), with its two channels linked, can serve as that bus. A listen-only node never acknowledges, so it can't be the only receiver.

## Prior work

This project builds on published research and is not the first detector of its kind. The closest work:

- **Rates per message ID.** Young, Olufowobi, Bloom and Zambreno (2019) showed that each ID's message rate stays nearly constant across driving modes, and raised an alert at twice the normal rate. [doi:10.1145/3309171.3309179](https://doi.org/10.1145/3309171.3309179)
- **A plug-in detector on a Raspberry Pi.** Blevins et al. (2021) compared four timing detectors on the ROAD dataset, found that simple message counting worked best, and ran it on a Raspberry Pi 3B+ attached to a car's OBD-II port. [doi:10.14722/autosec.2021.23013](https://doi.org/10.14722/autosec.2021.23013), [arXiv:2101.05781](https://arxiv.org/abs/2101.05781)
- **The risk of plug-in devices.** Wen, Chen and Lin (2020) tested 77 wireless OBD-II dongles and found at least two types of vulnerability in each. [USENIX Security 2020](https://www.usenix.org/conference/usenixsecurity20/presentation/wen)
- **Real CAN attacks.** Ken Tindell (2023) explains how thieves inject messages through a headlight connector to steal cars. [CAN injection: keyless car theft](https://kentindell.github.io/2023/04/03/can-injection/)
- **Learning per vehicle.** Lampe and Meng (2023) listed the IDs seen in normal traffic and treated any other as an attack. The rule raised no false alarms on the car it learned from, but flagged 28% to 99.5% of normal messages on a different car, so they concluded it must be retrained for each vehicle. [doi:10.1145/3627050.3627059](https://doi.org/10.1145/3627050.3627059)
- **IDs shared between models.** Buscemi et al. (2021) compared message definitions from 477 vehicle models of 28 manufacturers: most IDs appeared in more than one model, but only about half of the messages sharing an ID carried the same signals. [doi:10.1109/TVT.2021.3124550](https://doi.org/10.1109/TVT.2021.3124550)
- **Testing detectors at the OBD-II port.** A 2019 report for the US National Highway Traffic Safety Administration attached detectors at the OBD-II port of three 2015–2016 cars, and noted that the learning phase differs for every vehicle model. [DOT HS 812 708](https://rosap.ntl.bts.gov/view/dot/41006)
- **Gateways at the port.** Urquhart et al. (2019) found that the gateway of a Škoda Octavia vRS passed on only data that had been requested, so normal traffic could not be recorded at the port. [doi:10.1109/ACCESS.2019.2943837](https://doi.org/10.1109/ACCESS.2019.2943837)

What this version adds is a low-cost, openly documented microcontroller build that never transmits, with alert thresholds set from normal driving alone at a stated false-alarm budget.

It has limits that this earlier work makes clear. It is a monitor, not a defence: it records and reports, and cannot block a message. It does not alert when IDs fall silent, which an attack that takes over the bus may cause.

It has since been compared with re-implementations of the first two detectors on the same public recordings. With false alarms held to about 2 in every 1,000 seconds, it caught about 94% of attack time on four production vehicles, against about 89% (Young) and 88% (Blevins); on two further datasets all three did about equally well, and none reliably catches an impersonator. The equal-false-alarm settings were chosen after seeing the results, so treat this as a comparison of methods, not a promise for your car.

**One baseline for a model?** Tested on recorded drives from 139 cars of 12 models (comma.ai's commaCarSegments, with simulated injections), a baseline learned from about ten other cars of the same model kept false alarms at or below 2% for 117 of the cars, but caught fewer injections (88% against 97%). A baseline from one other car, or from another model of the same brand, mostly failed. This version still learns from recordings of the car it is fitted to.

## Files

| Path | What it is |
|---|---|
| `canwatch_esp32/` | Arduino sketch: `canwatch_core.h` (detector), `app.h` (CAN, LED, Wi-Fi), `config.h` (settings and pins), `model.h` (learned model) |
| `tools/serial_record.py` | Records learning drives over USB on a laptop |
| `tools/export_model_h.py` | Turns model.json into model.h |
| `laptop/canwatch.py`, `laptop/model.py` | Builds model.json from the recordings (from the Raspberry Pi version) |
| `tests/` | C++ core test and comparison with the Python detector (`python3 tests/compare_with_python.py`) |
| `docs/Anomalies in in-vehicle networks - 8-slide talk.pptx` | 8-slide talk on the research for a general audience, with speaker notes |
| `bill_of_materials.csv` | Parts list, Feather build |
| `bill_of_materials_waveshare.csv` | Parts list, Waveshare build |
| `OBD_KIT.md`, `obd_connector_kit.csv` | OBD-II connector kit: parts, pinout per build, how to make the lead |
| `TESLA.md`, `tesla_kit.csv` | Using canwatch on a Tesla Model 3 or Model Y: where to connect, adapter harness, learning drives |
| `figures/` | fig4: Feather wiring, fig5: stripboard layout, fig6: Waveshare wiring, fig7: OBD-II pinout, fig8: Tesla connection |

**Use it only on a vehicle you own or have permission to instrument.** Many newer cars put the OBD-II port behind a security gateway that passes only diagnostic traffic (in 87 of 108 recordings where the port was confirmed connected, it showed no live traffic); if the device sees no frames with the ignition on, that is the likely reason. For a **Tesla Model 3 or Model Y**, see [TESLA.md](TESLA.md): connect behind the rear of the centre console through an adapter harness, with no code changes.

## Licence

MIT, see `LICENSE`.
