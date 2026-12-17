# Advanced PCB Design (Group 15)

A 100 × 100 mm, 4-layer KiCad 10 board built around a Raspberry Pi RP2350A microcontroller. It is powered from a 12 V barrel jack or from USB-C and carries a 4-digit 7-segment display, an RGB LED, an I²C DAC, an NTC temperature input, and a 3-pin SWD debug header.

<a href="https://advancedpcbdesign.github.io/PCB/schematic.pdf"><strong>View Schematic (pdf) »</strong></a>

![3D render of board in KiCad](Group15/render.png)

## KiCad Setup

### git

Execute in same directory as this README file

Before working on this project:
- `git pull`

See what's changed:
- `git status`

Commit and push changes:
- `git add *`
- `git commit -m "changes in ..."`
- `git push`

#### KiCAD JLCPCB tools
[https://github.com/bouni/kicad-jlcpcb-tools](https://github.com/bouni/kicad-jlcpcb-tools)

## Components Overview

| Concept                                         | Component             | Stock  | Price   | Link                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ----------------------------------------------- | --------------------- | ------ | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| SPI Digital to Analog Converters (DAC)          | MCP4822-E/SN          | 2,766  | $ 2.37  | [JLCPCB](https://jlcpcb.com/partdetail/MicrochipTech-MCP4822_ESN/C16040) [Datasheet](https://jlc-prod-smt.oss-eu-central-1.aliyuncs.com/smtDataManualFile/8588882123877470208-C16040.pdf?response-content-disposition=attachment%3B%20filename%3DC16040.pdf%3B%20filename%2A%3DUTF-8%27%27C16040.pdf&x-oss-date=20261022T112911Z&x-oss-expires=1800&x-oss-security-token=CAISgAN1q6Ft5B2yfSjIr5nRJvvBhrhH9oOcYUHngWMsf%2B1F3Z3fqTz2IHhMdHJsAOodtv0%2FmmhT6PkclqRLcbhpcmfjV%2BZHzLB8qfkBhX8%2F557b16cNrbH4M4H6aXeirtuwDsz9SNTCALjPD3nPii50x5bjaDymRCbLGJaViJlhHLN1Ow6jdmhpCctxLAlvo9NgFxm3D%2Fu2NQPwiWf9FVdhvhEG6Vly8qOi2MaRmFy8yFTx0b0SvJ%2BjYMrmPctoN9JnSdC5mfdzau3a1TJ84gRD0a5wkaVA1zbDs5bfISEIuUzebreLqY03dV4mOvdqIcMe8qigz88fk%2FfIioH6xyxKOexoSCnFTOiiupCcQLPyao9jLu6iayqViY7QaIOTqQohZmkAMwVOasAsI3Ngh4zF97Qt0cVNkXO9gWfLI8DtuMleWmrJ0EBmoaHD0eS19jklBdzSlusJRAJJUVBflCeKEaRNSAd3WGhEfM2%2BBt4QT30w5N2u00S8OSMIl8lOFKKWD5sagAFtcwKG348b1mUzBgtJh4%2BMkQ0MNsn9%2FxF2HpGh0Bm3%2BAHDdCkBsMSQTkxhfpKD557V3bFmR%2FM6RO7ja6TD2TNMN4imTTkpyuXGCddEgNZONk%2FHSSW0lGRNfjN74gcBhU2Y56%2FkgDQhi0Zqyy4%2BQfrkimxCRkldHE8glM%2BFpMkIFiAA&x-oss-signature-version=OSS4-HMAC-SHA256&x-oss-credential=STS.NZdmAukgfAAwcgVecysbi2XtK%2F20261022%2Feu-central-1%2Foss%2Faliyun_v4_request&x-oss-signature=da09d3dfd41b7500104f980c4a8122f00df30e5c8309194bcfaddede4794e755)   |
| Display (7 segment, 4 digits)                   | FJ5461AH Orange-red   | 4,645  | $ 0.63  | [JLCPCB](https://jlcpcb.com/partdetail/11253-FJ5461AH_Orangered/C10709) [Datasheet](https://jlc-prod-smt.oss-eu-central-1.aliyuncs.com/smtDataManualFile/8588886982025601024-C10709.pdf?response-content-disposition=attachment%3B%20filename%3DC10709.pdf%3B%20filename%2A%3DUTF-8%27%27C10709.pdf&x-oss-date=20261021T145839Z&x-oss-expires=1800&x-oss-security-token=CAISgAN1q6Ft5B2yfSjIr5mCf8%2FaupxQhLPSR0PwkFIwSsdZuKDbkjz2IHhMdHJsAOodtv0%2FmmhT6PkclqRLcbhpcmfjV%2BZHzLB8qZYVtxg8557b16cNrbH4M4H6aXeirtuwDsz9SNTCALjPD3nPii50x5bjaDymRCbLGJaViJlhHLN1Ow6jdmhpCctxLAlvo9NgFxm3D%2Fu2NQPwiWf9FVdhvhEG6Vly8qOi2MaRmFy8yFTx0b0SvJ%2BjYMrmPctoN9JnSdC5mfdzau3a1TJ84gRD0a5wkaVA1zbDs5bfISEIuUzebreLqY03dV4mOvdqIcMe8qigz88fk%2FfIioH6xyxKOexoSCnFTOiiupCcQLPyao9jLu6iayqViY7QaIOTqQohZmkAMwVOasAsI3Ngh4zF97Qt0cVNkXO9gWfLI8DtuMleWgqmD8h7waHD0eS19jklBdzSlusJRAJJUVBflCeKEaRNSAd3WGhEfM2%2BBt4QT30w5N2u00S8OSMIJCdatqKWD5sagAEv7ngkOgawgwfiUHBX47YDcRBsRJt1XfKQ06GKLNxnRZIJmWZTwc55WEkmHm69WrZcaDtwaaN51Z9kWhH1cAPyDc6chX00A9ff2085vDMjgJllAMLDfzRuJBN82j6JOFTTuQiaDRPYa2AWHEQ4EVaGZsqWWgurQIq0EPFC1YsBqiAA&x-oss-signature-version=OSS4-HMAC-SHA256&x-oss-credential=STS.NZ74unWCq3q9EeAtReFHuWepp%2F20261021%2Feu-central-1%2Foss%2Faliyun_v4_request&x-oss-signature=a97a1d39f0bcf64231552073ed21d197983a9516be7a86cf6a5715432c7a60e9)                      |
| RGB LED                                         | 61-238/RSGCBKC-B02/ET | 34,253 | $ 0.22  | [JLCPCB](https://jlcpcb.com/partdetail/EverlightElec-61_238_RSGCBKC_B02ET/C111658) [Datasheet](https://www.everlighteurope.com/custom/files/datasheets/DSE-0008393.pdf)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| 5V Buck                                         | AP63205WU-7           | 43,000 | $ 0.44  | [JLCPCB](https://jlcpcb.com/parts/componentSearch?searchTxt=ap63205wu-7) [Datasheet](https://jlc-prod-smt.oss-eu-central-1.aliyuncs.com/smtDataManualFile/8560085326519181312-C2071056.pdf?response-content-disposition=attachment%3B%20filename%3DC2071056.pdf%3B%20filename%2A%3DUTF-8%27%27C2071056.pdf&x-oss-date=20261026T150132Z&x-oss-expires=3600&x-oss-security-token=CAISgAN1q6Ft5B2yfSjIr5nhLM%2FatJNF8IG9a0TZqVRhfcEVqKyclTz2IHhMdHJsAOodtv0%2FmmhT6PkclqRLcbhpcmfjV%2BZHzLB8qbAz1So%2B557b16cNrbH4M4H6aXeirtuwDsz9SNTCALjPD3nPii50x5bjaDymRCbLGJaViJlhHLN1Ow6jdmhpCctxLAlvo9NgFxm3D%2Fu2NQPwiWf9FVdhvhEG6Vly8qOi2MaRmFy8yFTx0b0SvJ%2BjYMrmPctoN9JnSdC5mfdzau3a1TJ84gRD0a5wkaVA1zbDs5bfISEIuUzebreLqY03dV4mOvdqIcMe8qigz88fk%2FfIioH6xyxKOexoSCnFTOiiupCcQLPyao9jLu6iayqViY7QaIOTqQohZmkAMwVOasAsI3Ngh4zF97Qt0cVNkXO9gWfLI8DtuMleWkpgx8RRfJSgc5lCkRRYwGs1287ugXlSQzo890KPDAEovaKCnZ2ZSfh7Y4sNknI6i%2Bfc2Se2MIkI0Ves6KKWD5sagAETkvmy7h9OYoFAvdr7axrdKwjcHAMKQh3YtnyonJmWnSdQx6P54oaTjRFjQ%2FVclanVo2s3pI6zJkwOxHC0PabYRlplZQCzaIl%2BSlBYuEkAuNP5Av9X4ZJpDJ1Dc7Cw98tb0j13u2nTfEVD6xHmORe7dKZ4RUd43DGXn6wu%2BZzqlCAA&x-oss-signature-version=OSS4-HMAC-SHA256&x-oss-credential=STS.NZTgunYLdGCVibhMT4qN9Gi7w%2F20261026%2Feu-central-1%2Foss%2Faliyun_v4_request&x-oss-signature=107ef51ac143ffa4f46a59c67b2ca34b03d67cd8c8dcfc19fb7dea56f4a51d6d)       |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Linearregler  3,3V                              | NCP1117ST33T3G        | 112,771| $ 0.21  | [JLCPCB](https://jlcpcb.com/partdetail/onsemi-NCP1117ST33T3G/C26537) [Datasheet](https://jlc-prod-smt.oss-eu-central-1.aliyuncs.com/smtDataManualFile/8586175789088329728-C26537.pdf?response-content-disposition=attachment%3B%20filename%3DC26537.pdf%3B%20filename%2A%3DUTF-8%27%27C26537.pdf&x-oss-date=20261026T150355Z&x-oss-expires=1800&x-oss-security-token=CAISgAN1q6Ft5B2yfSjIr5nhLM%2FatJNF8IG9a0TZqVRhfcEVqKyclTz2IHhMdHJsAOodtv0%2FmmhT6PkclqRLcbhpcmfjV%2BZHzLB8qbAz1So%2B557b16cNrbH4M4H6aXeirtuwDsz9SNTCALjPD3nPii50x5bjaDymRCbLGJaViJlhHLN1Ow6jdmhpCctxLAlvo9NgFxm3D%2Fu2NQPwiWf9FVdhvhEG6Vly8qOi2MaRmFy8yFTx0b0SvJ%2BjYMrmPctoN9JnSdC5mfdzau3a1TJ84gRD0a5wkaVA1zbDs5bfISEIuUzebreLqY03dV4mOvdqIcMe8qigz88fk%2FfIioH6xyxKOexoSCnFTOiiupCcQLPyao9jLu6iayqViY7QaIOTqQohZmkAMwVOasAsI3Ngh4zF97Qt0cVNkXO9gWfLI8DtuMleWkpgx8RRfJSgc5lCkRRYwGs1287ugXlSQzo890KPDAEovaKCnZ2ZSfh7Y4sNknI6i%2Bfc2Se2MIkI0Ves6KKWD5sagAETkvmy7h9OYoFAvdr7axrdKwjcHAMKQh3YtnyonJmWnSdQx6P54oaTjRFjQ%2FVclanVo2s3pI6zJkwOxHC0PabYRlplZQCzaIl%2BSlBYuEkAuNP5Av9X4ZJpDJ1Dc7Cw98tb0j13u2nTfEVD6xHmORe7dKZ4RUd43DGXn6wu%2BZzqlCAA&x-oss-signature-version=OSS4-HMAC-SHA256&x-oss-credential=STS.NZTgunYLdGCVibhMT4qN9Gi7w%2F20261026%2Feu-central-1%2Foss%2Faliyun_v4_request&x-oss-signature=706c27bc0812f032ab16e95ca696319d2e6fa5477858ed2f9ec250c9d9df3820)                 |
| NTC-10k                                         | NT08104F3950B1F       |   13     |    $0.24     |   [jlcpcb](https://jlcpcb.com/partdetail/EATON-NT08104F3950B1F/C17254494)   |
| DAC i2C 10-Bit                                  | MCP4716A0T-E/CH       |        |         |      |

## Known limitations
- max. Input voltage: 32V

## Manufacturing setup
| Parameter | Value |
|---|---|
| Size | 100 × 100 mm, rectangular outline on Edge.Cuts |
| Layers | 4 (F.Cu, In1.Cu, In2.Cu, B.Cu); stackup 35 µm outer / 15 µm inner copper, ~1.6 mm FR-4 (core 1.065 mm, ε_r 4.4–4.6) |
| Default rules | track 0.2 mm, clearance 0.2 mm, via 0.6 / 0.3 mm (0.2 mm minimum via/track defined in project) |
| Power classes | +12V, +5V, +3V3, +1V1 tracks 0.5 mm, 1.0 mm vias |
| Copper pours | zones on In1.Cu and B.Cu, plus a F.Cu/B.Cu zone |
| Assembly side | **All footprints are on the top side** → single-sided SMT |
| Placements | TP1–TP6 (Testpoints), J3 (SWD Header) and H1–H4 (Mounting) are excluded from BOM (hand-solder / not assembled) |

## Layout review
We fixed the remaining DRC issues.

### Assembly plan
- JLCPCB Assembly (PCB-A)
- PCBA Type: Economic
- Assembly Side: Top Side
- PCBA Qty: 2
- Parts Selection: By Customer
- make sure to enable the placement of **J1 USB_C_Receptacle_USB2.0_16P** component 


### Bring-up plan
| # | Action | Expected |
|---|---|---|
| 1 | Hold SW2 (BOOTSEL), then power via USB / tap SW1 (RUN) | Host enumerates a USB mass-storage RP2350 boot drive |
| 2 | Release SW2, tap SW1 | Chip restarts; boot drive disappears (flash empty → returns to boot ROM) |
| 3 | Flash a minimal blink/UART test image to the boot drive | Image accepted, runs after reset |


### Test plan
Check Status LEDs and measure power rail on test points.