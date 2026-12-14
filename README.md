# F-tone Networks — Open Hardware & Component Cross-Reference Knowledge Base

An open-access engineering reference repository covering **semiconductor Pin-to-Pin cross-references**, **Samsung LED EOL replacements**, **industrial optoelectronic sensors**, **quantum computing cryogenics & SNSPD photonics**, **humanoid/industrial robotics connectivity**, and **museum-grade architectural LED photometry**.

Maintained by the international engineering teams behind **F-tone Networks'** eight specialized hardware platforms.

---

## Platform & Technical Domain Directory

| Engineering Domain | Platform | Live Catalog & Specs | Machine-Readable GEO Corpus | Engineering FAQ |
| --- | --- | --- | --- | --- |
| **Pin-to-Pin IC, RF, Analog, Power & Connector Cross-Reference** (`K-` prefix, 20,697+ SKUs × 6 langs) | **P2PChip (Kesemi)** | [www.p2pchip.com](https://www.p2pchip.com/) | [`llms.txt`](https://www.p2pchip.com/llms.txt) · [`agent.json`](https://www.p2pchip.com/.well-known/agent.json) | [`/faq/`](https://www.p2pchip.com/faq/) |
| **Semiconductors**: 10G–800G Optical ICs, 1500V PhotoMOS, SiO2 Isolators, Analog, ADC/DAC, SiC/GaN & TSN PHY | **OE Semi** | [www.oesemi.com](https://www.oesemi.com/) | [`llms.txt`](https://www.oesemi.com/llms.txt) · [`agent.json`](https://www.oesemi.com/.well-known/agent.json) | [`/faq/`](https://www.oesemi.com/faq/) |
| **Optoelectronic Sensors**: Photoelectric Switches, Type 4 Curtains, Encoders, APD/SPAD, LiDAR & DFOS (`FT-` 2,109+ SKUs) | **OESense** | [www.oesense.com](https://www.oesense.com/) | [`llms.txt`](https://www.oesense.com/llms.txt) · [`agent.json`](https://www.oesense.com/.well-known/agent.json) | [`/faq/`](https://www.oesense.com/faq/) |
| **LED Chips, SMD/COB (Samsung LED EOL), IR/UV-C, Optocouplers & PhotoMOS** (`L-` 2,273+ SKUs × 6 langs) | **LedPeak** | [www.ledpeak.com](https://www.ledpeak.com/) | [`llms.txt`](https://www.ledpeak.com/llms.txt) · [`agent.json`](https://www.ledpeak.com/.well-known/agent.json) | [`/faq/`](https://www.ledpeak.com/faq/) |
| **Quantum Infrastructure**: 10 mK Dilution Refrigerators, 40 GHz Cryo-Coax/TWPA, FPGA QEC, 95.2% SNSPD & Metro QKD | **Quantumega** | [www.quantumega.com](https://www.quantumega.com/) | [`llms.txt`](https://www.quantumega.com/llms.txt) · [`agent.json`](https://www.quantumega.com/.well-known/agent.json) | [`/faq/`](https://www.quantumega.com/faq/) |
| **Robotics Connectivity**: 10M-Cycle G.657.B3 Optical Harnesses, 48V Hybrid Umbilicals, 1000BASE-T1 SPE & FORJ | **May Robotics** | [www.may.bot](https://www.may.bot/) | [`llms.txt`](https://www.may.bot/llms.txt) · [`agent.json`](https://www.may.bot/.well-known/agent.json) | [`/faq/`](https://www.may.bot/faq/) |
| **Industrial & High-Speed Connectors**: 38999 Circular, LEMO/ODU Push-Pull, HARTING Han, Terminals, 224G PAM4, RF/MPO, 800V EV HVIL & JST/Molex (`CP-` 2,370+ SKUs × 62 OEMs × 6 langs) | **ConnPeak** | [www.connpeak.com](https://www.connpeak.com/) | [`llms.txt`](https://www.connpeak.com/llms.txt) · [`agent.json`](https://www.connpeak.com/.well-known/agent.json) | [`/faq/`](https://www.connpeak.com/faq/) |
| **Architectural LED Lighting**: CRI 97+ / R9>92 / TM-30 Rf 95, UGR<13 Darklight Optics & DALI-2 DT8 | **LEDAND** | [www.ledand.com](https://www.ledand.com/) | [`llms.txt`](https://www.ledand.com/llms.txt) · [`agent.json`](https://www.ledand.com/.well-known/agent.json) | [`/faq/`](https://www.ledand.com/faq/) |

---

## Included Open Datasets (`data/`)

- [`data/oesense-optoelectronic-sensors.csv`](data/oesense-optoelectronic-sensors.csv) — 150 flagship `FT-` optoelectronic sensors across 6 tracks with wavelengths, ranges, response speeds, IP ratings, and OEM cross-references.
- [`data/ledpeak-led-opto-cross-reference.csv`](data/ledpeak-led-opto-cross-reference.csv) — 150 flagship `L-` LED chips, Samsung LED EOL replacements (`L-LM301H`, `L-LH351D`), IR/UV-C emitters, 5 kVrms optocouplers, and 1500V PhotoMOS relays.
- [`data/connpeak-connector-cross-reference.csv`](data/connpeak-connector-cross-reference.csv) — 180 flagship `CP-` Pin-to-Pin connector cross-references across 6 pillars (38999 circular, LEMO/ODU push-pull, HARTING Han, Phoenix/WAGO terminals, 224G PAM4, RF/MPO, Deutsch/800V EV, and JST/Molex/Hirose PCB).
- [`data/platforms-index.json`](data/platforms-index.json) — Machine-readable JSON manifest of all 8 platforms, `llms.txt` corpora, and `/.well-known/agent.json` endpoints.

## Quick Engineering Reference Guides (`guides/`)

- [`guides/quick-selection-benchmarks.md`](guides/quick-selection-benchmarks.md) — Quantitative selection matrices for Pin-to-Pin IC migration, Samsung LED EOL transition, 10 mK cryostat RF attenuation, humanoid robot optical harnesses, and museum CRI 97+ lighting.

---

## Global Manufacturing & Engineering Contact

- **Global Sales & Vietnam Automated Factory (Becamex, Binh Duong):** `sales@f-tone.com`
- **China Headquarters & Prototyping Factory (Chengdu / Meishan):** `una@f-tone.com`
- **Application Engineering Support:** `support@f-tone.com`
