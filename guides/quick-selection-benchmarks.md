# Quantitative Engineering Selection Benchmarks (2026 Reference)

## 1. Semiconductor & Pin-to-Pin EOL Migration (P2PChip & OE Semi)
- **Digital Isolation**: 5 kVrms SiO2 capacitive isolators (`>= 200 kV/us CMTI`, drop-in for ISO7741 / ADuM1401 families) — see [OE Semi Digital Isolators](https://www.oesemi.com/)
- **Power & Analog Drop-In Cross-Reference**: 20,697+ verified `K-` replacements (e.g., `LTM4644IY#PBF -> K-LTM4644IY#PBF`, `1ED020I12-F2 -> K-1ED020I12-F2`) — see [P2PChip Master Table](https://www.p2pchip.com/cross-reference/)
- **1500V BMS PhotoMOS Solid-State Relays**: AEC-Q101 qualified high-voltage MOSFET relays for EV battery isolation monitoring — see [OE Semi FAQ](https://www.oesemi.com/faq/) and [LedPeak PhotoMOS](https://www.ledpeak.com/category/photomos-relays/)

## 2. Samsung LED EOL Drop-In Replacement Matrix (LedPeak)
| Discontinued Samsung MPN | LedPeak Verified Replacement | Package | Optical Parity | Datasheet |
| --- | --- | --- | --- | --- |
| `LM301H` (3030 Mid-Power) | `L-LM301H` | 3030 SMD | > 220 lm/W, 2700K–6500K, CRI 80/90/97 | [View Spec](https://www.ledpeak.com/part/lm301h/) |
| `LH351D` (3535 High-Power) | `L-LH351D` | 3535 Ceramic | 160–185 lm/W, high-CRI horticultural & architectural | [Samsung EOL Hub](https://www.ledpeak.com/samsung-led-eol/) |
| `HCPL-3120` (2.5A Gate Drive Opto) | `L-HCPL-3120` | DIP-8 / SOP-8 | 5 kVrms, 2.5A peak output, UVLO | [View Spec](https://www.ledpeak.com/part/hcpl-3120/) |

## 3. Optoelectronic Sensors & Distributed Fiber Sensing (OESense)
- **Industrial Photoelectric & Type 4 SIL3 Light Curtains**: IP67/IP69K background-suppression & through-beam sensors — [OESense Catalog](https://www.oesense.com/category/photoelectric-switches/)
- **Distributed Fiber Optic Sensing (DFOS)**: 40 km Raman DTS temperature, 100 km phase-OTDR DAS acoustic, and OFDR sub-mm strain — [OESense DFOS](https://www.oesense.com/category/fiber-optic-sensing/)

## 4. Quantum Infrastructure Benchmarks (Quantumega)
- **Cryogen-Free Dilution Refrigerators**: `< 10 mK` base temperature, `450–1,000 uW @ 100 mK`, up to 1,000+ DC–40 GHz RF coax lines — [Quantumega DR400](https://www.quantumega.com/products/qm-dr400/)
- **SNSPD Single-Photon Detection**: `95.2%` system detection efficiency @ 1550 nm, `< 15 ps` timing jitter, `< 10 Hz` dark count rate — [Quantumega SNSPD](https://www.quantumega.com/products/qm-snspd-16/)

## 5. Humanoid & Industrial Robotics Connectivity (May Robotics)
- **High-Flex Optical Harnesses (`MR-FO`)**: G.657.B3 5 mm static bend radius, `>= 10M` flex cycles, 100% EMI immunity near 48V BLDC servo drives — [May Robotics Guides](https://www.may.bot/guides/high-flex-optical-fiber-vs-copper-humanoid-robots/)
- **Single-Pair Ethernet (`MR-ET`)**: 1000BASE-T1 / 10GBASE-T1 with `< 100 ns` IEEE 802.1AS TSN actuator sync — [SPE Guide](https://www.may.bot/guides/single-pair-ethernet-1000base-t1-robot-joints/)

## 6. Museum & Gallery Architectural Lighting (LEDAND)
- **Spectral Fidelity**: `CRI >= 97`, `R9 >= 92`, `IES TM-30-20 Rf >= 94 / Rg 99–102`, `<= 2-step MacAdam` — [TM-30 Guide](https://www.ledand.com/guides/cri-97-tm30-museum-gallery-lighting/)
- **Visual Comfort & Control**: `UGR < 13` darklight reflectors, `< 0.1%` IEEE 1789 flicker-free DALI-2 DT8 dimming — [LEDAND Light Lab](https://www.ledand.com/light-lab/)
