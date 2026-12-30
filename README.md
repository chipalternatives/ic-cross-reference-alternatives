# Open-Source IC Cross-Reference & Pin-to-Pin Alternatives List

Maintained by **[ChipAlternatives](https://chipalternatives.com)** — an independent semiconductor sourcing and IC cross-reference desk in Shenzhen, China.

This repository provides a clean, machine-readable CSV dataset (**160 core IC families · 438 verified cross-reference pairs**) covering high-demand, long-lead-time, obsolete (EOL), NRND, and automotive AEC-Q100 (`-Q1`) semiconductors from **Texas Instruments, STMicroelectronics, AMD Xilinx, NXP, Infineon, Analog Devices, Microchip, Intel Altera, onsemi, Skyworks, and Micron**.

> **Full Interactive Search, Detailed Migration Checklists & BOM Quoting:**
> 👉 [https://chipalternatives.com/alternatives/](https://chipalternatives.com/alternatives/)

---

## What Is Included in `ic-cross-reference-list.csv`

- **Original MPN & Manufacturer** (exact orderable part numbers with package/temp suffixes)
- **Lifecycle Status** (`Active`, `Long Lead Time`, `NRND`, `Obsolete / EOL`, `Automotive AEC-Q100`)
- **Verified Alternatives** (`Pin-to-Pin Drop-In`, `Functional Equivalent`, `Next-Gen Migration`)
- **Engineering Notes** (critical pinout, failsafe, speed-grade, or thermal differences to check before substitution)
- **Direct Reference URLs** to full spec sheets and migration checklists on [ChipAlternatives.com](https://chipalternatives.com)

---

## Featured High-Demand, EOL & Automotive (`-Q1`) Cross-References

| Original MPN | Manufacturer | Package | Lifecycle | Verified Alternatives |
| :--- | :--- | :--- | :--- | :--- |
| [`XC7Z020-2CLG400I`](https://chipalternatives.com/part/xc7z020-2clg400i/) | AMD Xilinx | CSPBGA-400 (17x17mm) | Active (Long Lead Time) | `XC7Z020-1CLG400I` (Pin-to-Pin Drop-In), `XC7Z020-2CLG400C` (Pin-to-Pin Drop-In), `XC7Z010-2CLG400I` (Pin-to-Pin Drop-In) |
| [`XC7Z020-1CLG400C`](https://chipalternatives.com/part/xc7z020-1clg400c/) | AMD Xilinx | CSPBGA-400 (17x17mm) | Active (High Demand) | `XC7Z020-1CLG400I` (Pin-to-Pin Drop-In), `XC7Z020-2CLG400C` (Pin-to-Pin Drop-In) |
| [`XC7A35T-1FTG256C`](https://chipalternatives.com/part/xc7a35t-1ftg256c/) | AMD Xilinx | FTBGA-256 (17x17mm) | Active (High Demand) | `XC7A35T-1FTG256I` (Pin-to-Pin Drop-In), `XC7A50T-1FTG256C` (Pin-to-Pin Drop-In), `5CEBA4F23C7N` (Functional Equivalent) |
| [`XCZU7EV-2FFVC1156I`](https://chipalternatives.com/part/xczu7ev-2ffvc1156i/) | AMD Xilinx | FCBGA-1156 (35x35mm) | Active (Long Lead Time) | `XCZU7EV-1FFVC1156I` (Pin-to-Pin Drop-In), `XCZU7EV-2FFVC1156E` (Pin-to-Pin Drop-In) |
| [`5CEBA4F23C7N`](https://chipalternatives.com/part/5ceba4f23c7n/) | Intel Altera | FBGA-484 (23x23mm) | Active (Long Lead Time) | `5CEBA4F23I7N` (Pin-to-Pin Drop-In), `5CEBA4F23C8N` (Pin-to-Pin Drop-In) |
| [`S32K144HFT0VLHT`](https://chipalternatives.com/part/s32k144hft0vlht/) | NXP Semiconductors | LQFP-64 (10x10mm) | Automotive AEC-Q100 | `S32K144UAT0VLHT` (Pin-to-Pin Drop-In), `S32K144HFT0VLLT` (Functional Equivalent), `S32K312NHT0VPBST` (Next-Gen Migration) |
| [`S32K312NHT0VPBST`](https://chipalternatives.com/part/s32k312nht0vpbst/) | NXP Semiconductors | HDQFP-100 | Automotive AEC-Q100 | `S32K314NHT0VPBST` (Pin-to-Pin Drop-In), `S32K311NHT0VPAST` (Functional Equivalent) |
| [`SAK-TC275TP-64F200N`](https://chipalternatives.com/part/sak-tc275tp-64f200n/) | Infineon Technologies | LQFP-176 | Automotive AEC-Q100 | `SAK-TC275T-64F200N` (Pin-to-Pin Drop-In), `SAK-TC377TP-96F300S` (Next-Gen Migration) |
| [`STM32F407VGT6`](https://chipalternatives.com/part/stm32f407vgt6/) | STMicroelectronics | LQFP-100 (14x14mm) | Active (High Demand) | `STM32F407VET6` (Pin-to-Pin Drop-In), `GD32F407VGT6` (Pin-to-Pin Drop-In), `STM32F407VGT7` (Pin-to-Pin Drop-In) |
| [`STM32H743VIT6`](https://chipalternatives.com/part/stm32h743vit6/) | STMicroelectronics | LQFP-100 (14x14mm) | Active (High Demand) | `STM32H743VGT6` (Pin-to-Pin Drop-In), `STM32H753VIT6` (Pin-to-Pin Drop-In) |
| [`STM32F103C8T6`](https://chipalternatives.com/part/stm32f103c8t6/) | STMicroelectronics | LQFP-48 (7x7mm) | Active (High Demand) | `STM32F103CBT6` (Pin-to-Pin Drop-In), `GD32F103C8T6` (Pin-to-Pin Drop-In), `APM32F103C8T6` (Pin-to-Pin Drop-In) |
| [`TMS320F28335PGFA`](https://chipalternatives.com/part/tms320f28335pgfa/) | Texas Instruments | LQFP-176 (24x24mm) | Active (High Demand) | `TMS320F28335PGFS` (Pin-to-Pin Drop-In), `TMS320F28335ZJZ` (Functional Equivalent), `TMS320F28377SPZPT` (Next-Gen Migration) |
| [`TPS54331DR`](https://chipalternatives.com/part/tps54331dr/) | Texas Instruments | SOIC-8 | Active (High Demand) | `TPS54331DDA` (Pin-to-Pin Drop-In), `MP1584EN-LF-Z` (Functional Equivalent), `TPS54302DDCR` (Next-Gen Migration) |
| [`UC3525ADWTR`](https://chipalternatives.com/part/uc3525adwtr/) | Texas Instruments | SOIC-16W | NRND | `SG3525ADWR2G` (Pin-to-Pin Drop-In), `UC2525ADWTR` (Pin-to-Pin Drop-In) |
| [`UCC21750QDWRQ1`](https://chipalternatives.com/part/ucc21750qdwrq1/) | Texas Instruments | SOIC-16W (DW) | Automotive AEC-Q100 | `UCC21750DWR` (Pin-to-Pin Drop-In), `UCC21710QDWRQ1` (Pin-to-Pin Drop-In) |

| [`GD32F103C8T6`](https://chipalternatives.com/part/gd32f103c8t6/) | GigaDevice | LQFP-48 (7x7mm) | Active (High Demand) | `STM32F103C8T6` (Pin-to-Pin Drop-In), `APM32F103C8T6` (Pin-to-Pin Drop-In), `GD32F103CBT6` (Pin-to-Pin Drop-In) |
| [`APM32F103C8T6`](https://chipalternatives.com/part/apm32f103c8t6/) | Geehy Semiconductor | LQFP-48 (7x7mm) | Active (High Demand) | `STM32F103C8T6` (Pin-to-Pin Drop-In), `GD32F103C8T6` (Pin-to-Pin Drop-In), `APM32F103CBT6` (Pin-to-Pin Drop-In) |
| [`TPS65941212RWERQ1`](https://chipalternatives.com/part/tps65941212rwerq1/) | Texas Instruments | VQFN-56 (8x8mm) | Automotive AEC-Q100 | `TPS65941111RWERQ1` (Functional Replacement), `TPS65940400RWERQ1` (Functional Replacement) |
| [`DRV8353RSRGZRQ1`](https://chipalternatives.com/part/drv8353rsrgzrq1/) | Texas Instruments | VQFN-48 (7x7mm) | Automotive AEC-Q100 | `DRV8353RSRGZR` (Pin-to-Pin Drop-In), `DRV8353HSRGZRQ1` (Functional Equivalent) |
| [`PCF8574AT/3,518`](https://chipalternatives.com/part/pcf8574at-3-518/) | NXP Semiconductors | SO-16 Wide (7.5mm) | Obsolete / EOL | `PCF8574ADWR` (Pin-to-Pin Drop-In), `PCA9534ADWR` (Next-Gen Migration), `PCF8574T/3,518` (Pin-to-Pin Drop-In) |
| [`DS1232LPS-2+`](https://chipalternatives.com/part/ds1232lps-2/) | Analog Devices / Maxim | 8-SOIC (3.9mm) | Obsolete / EOL | `TC1232EOA` (Pin-to-Pin Drop-In), `TC1232COA` (Pin-to-Pin Drop-In) |
| [`MPC5554MZP132`](https://chipalternatives.com/part/mpc5554mzp132/) | NXP Semiconductors | 416-PBGA (SnPb) | NRND / Legacy | `MPC5554MVR132` (Pin-to-Pin Drop-In), `MPC5567MZP132` (Functional Replacement), `MPC5567MVR132` (Functional Replacement) |
| [`ADBMS1818ASWZ`](https://chipalternatives.com/part/adbms1818aswz/) | Analog Devices | 64-LQFP-EP (10x10mm) | Active (High Demand) | `LTC6813HG-1#PBF` (Pin-to-Pin Drop-In), `ADBMS1818CSWZ` (Pin-to-Pin Drop-In) |
| [`UCC28950QPWRQ1`](https://chipalternatives.com/part/ucc28950qpwrq1/) | Texas Instruments | 24-TSSOP (PW) | Automotive AEC-Q100 | `UCC28951QPWRQ1` (Pin-to-Pin Drop-In), `UCC28950PWR` (Pin-to-Pin Drop-In) |
| [`XC7K160T-2FBG676I`](https://chipalternatives.com/part/xc7k160t-2fbg676i/) | AMD Xilinx | 676-FCBGA (27x27mm) | Active (Long Lead Time) | `XC7K160T-2FFG676I` (Pin-to-Pin Drop-In), `XC7K160T-L2FBG676I` (Pin-to-Pin Drop-In), `XC7K325T-2FBG676I` (Pin-to-Pin Drop-In) |
| [`ADMV1014ACCZ`](https://chipalternatives.com/part/admv1014accz/) | Analog Devices | 32-LGA (5x5mm) | Active (Long Lead Time) | `ADMV1014ACCZ-R7` (Pin-to-Pin Drop-In), `ADMV1455BBCZ` (Next-Gen Migration) |
| [`OPA2156IDR`](https://chipalternatives.com/part/opa2156idr/) | Texas Instruments | 8-SOIC (D) | Active (High Demand) | `OPA1656IDR` (Pin-to-Pin Drop-In), `OPA2172IDR` (Pin-to-Pin Drop-In), `OPA2134UA` (Pin-to-Pin Drop-In) |

| [`AD7874ARZ`](https://chipalternatives.com/part/ad7874arz/) | Analog Devices | 28-SOIC Wide (300 mil) | Obsolete (EOL) | `AD7874BRZ` (Pin-to-Pin Drop-In), `AD7874ANZ` (Functional Equivalent) |
| [`MAX197BCWI+`](https://chipalternatives.com/part/max197bcwi/) | Analog Devices / Maxim | 28-SOIC Wide (300 mil) | NRND / Legacy Support | `MAX197ACWI+` (Pin-to-Pin Drop-In), `MAX197BEWI+` (Pin-to-Pin Drop-In), `MAX197AEWI+` (Pin-to-Pin Drop-In) |
| [`MC68HC11F1CFN4`](https://chipalternatives.com/part/mc68hc11f1cfn4/) | NXP Semiconductors | 68-PLCC (FN, 25x25mm) | Obsolete (EOL) | `MC68HC11F1VFN4` (Pin-to-Pin Drop-In), `MC68HC11F1CFN3` (Pin-to-Pin Drop-In) |
| [`SAK-TC387QP-160F300S`](https://chipalternatives.com/part/sak-tc387qp-160f300s/) | Infineon Technologies | PG-LFBGA-292 (19x19mm) | Automotive AEC-Q100 | `TC387QP160F300SAEKXUMA1` (Pin-to-Pin Drop-In), `SAK-TC397XP-256F300S` (Functional Equivalent) |
| [`ISO5852SQDWRQ1`](https://chipalternatives.com/part/iso5852sqdwrq1/) | Texas Instruments | 16-SOIC Wide (>8mm Creepage) | Automotive AEC-Q100 | `ISO5852SDWR` (Pin-to-Pin Drop-In), `UCC21750QDWRQ1` (Next-Gen Migration) |
| [`5CSXFC6D6F31I7N`](https://chipalternatives.com/part/5csxfc6d6f31i7n/) | Intel Altera | 896-FBGA (31x31mm) | Active (Long Lead Time) | `5CSXFC6D6F31C7N` (Pin-to-Pin Drop-In), `5CSXFC5D6F31I7N` (Pin-to-Pin Drop-In) |
| [`1ED020I12-F2`](https://chipalternatives.com/part/1ed020i12-f2/) | Infineon Technologies | PG-DSO-16-15 (300 mil) | Active (High Demand) | `1ED020I12-B2` (Pin-to-Pin Drop-In), `1ED020I12-FT` (Pin-to-Pin Footprint Match), `1ED020I12FA2` (Functional Equivalent) |
| [`XCZU5EV-2FBVB900I`](https://chipalternatives.com/part/xczu5ev-2fbvb900i/) | AMD Xilinx | FBVB900 (31x31mm, 900-FCBGA) | Active (Long Lead Time) | `XCZU5EV-1FBVB900I` (Pin-to-Pin Drop-In), `XCZU5EV-2FBVB900E` (Pin-to-Pin Drop-In), `XCZU4EV-2FBVB900I` (Pin-to-Pin Drop-In) |

*See [`ic-cross-reference-list.csv`](./ic-cross-reference-list.csv) for all 438 cross-reference pairs across 160 core IC families, or browse the live filterable directory at [chipalternatives.com/alternatives/](https://chipalternatives.com/alternatives/).*

---

## Engineering & Anti-Counterfeit Guides

- [STM32F103C8T6 Alternatives in 2026: Comparing ST Supersets vs GD32 & APM32](https://chipalternatives.com/blog/stm32f103c8t6-alternatives-2026-st-supersets-gd32-apm32/)
- [Pin-to-Pin Alternatives for TI ISO7760FDWR & ISO1042QDWRQ1 Isolated ICs](https://chipalternatives.com/blog/pin-to-pin-alternatives-iso7760fdwr-iso1042qdwrq1-isolation/)
- [Infineon AURIX TC275 & CoolMOS IPW60R041P7: Industrial & EV Sourcing Alternatives](https://chipalternatives.com/blog/infineon-aurix-tc275-coolmos-ipw60r041p7-alternatives/)
- [NXP S32K144 vs S32K312: Automotive MCU Migration & Shortage Alternatives](https://chipalternatives.com/blog/nxp-s32k144-vs-s32k312-automotive-mcu-migration/)
- [XC7Z020-2CLG400I vs XC7Z020-1CLG400C: Speed Grade, Timing & Sourcing Guide](https://chipalternatives.com/blog/xc7z020-2clg400i-vs-xc7z020-1clg400c-speed-grade-guide/)
- [2026 Obsolete & NRND Industrial IC List: Top 15 Hard-to-Find TI & NXP Parts](https://chipalternatives.com/blog/2026-obsolete-nrnd-industrial-ic-list-ti-nxp-parts/)
- [How to Read Date Codes & Spot Remarked STM32 and TI Chips](https://chipalternatives.com/blog/how-to-read-date-codes-spot-remarked-stm32-ti-chips/)
- [STM32F407VGT6 vs STM32H743VIT6: Spec Comparison & Pin-to-Pin Alternatives](https://chipalternatives.com/blog/stm32f407vgt6-vs-stm32h743vit6-alternatives-guide/)
- [2026 Lead Time Update: Xilinx FPGAs, NXP S32K & Infineon AURIX](https://chipalternatives.com/blog/2026-fpga-automotive-mcu-lead-time-update/)
- [NRND CAN Transceiver Migration: MCP2551-I/SN & TJA1050T Alternatives](https://chipalternatives.com/blog/can-transceiver-migration-mcp2551-tja1050-alternatives/)
- [Obsolete & EOL IC Sourcing Playbook: TLK110PT, DAC7724NB & UC3525](https://chipalternatives.com/blog/obsolete-ic-sourcing-tlk110pt-dac7724nb-uc3525/)

---

## Need Verified Original Stock or Drop-In Alternatives?

- **Online RFQ / BOM Upload:** [https://chipalternatives.com/rfq/](https://chipalternatives.com/rfq/)
- **Direct Email:** `sales@chipalternatives.com`
- **WhatsApp (2-Hour Quote):** `+86 15738188089`
- **Verification Standard:** Real lot, factory reel/tray label, and top-marking photos sent before payment; optional third-party lab inspection (visual, X-ray, XRF, decapsulation); no fixed MOQ; DHL/FedEx/UPS worldwide dispatch.

*Disclaimer: Always verify final electrical, timing, and footprint parameters against the latest official manufacturer datasheet prior to PCB production.*
