# Open Energy LoRaWAN Node

**Status:** Initial repository for a project proposal submitted to the NLnet Restack Fund (Open Internet Stack). No source code, schematics, or binaries are published yet; implementation is planned across milestones M1-M4 if funded.

## Purpose
European energy communities often rely on closed gateways, vendor clouds, and paid SIM cards. That makes it hard to check generation and consumption records independently before allocating energy between members.

This project aims to publish an open industrial `LoRaWAN EU868` node, deterministic firmware with frame signing at the source, and a self-hosted `ChirpStack v4` validation stack, with no recurring SIM fees or mandatory external cloud.

## Three-Layer Architecture
- **Hardware (`CERN-OHL-S v2`):** Open `KiCad` design (schematics, PCB, Gerbers, multi-source BOM, and STEP enclosure). Low-power MCU with `SX1262` (`EU868`), isolated `RS-485` (`Modbus RTU`), optocoupled `S0` pulse input, fail-safe relay outputs, non-volatile memory (`FRAM` or SPI Flash) for store-and-forward buffering, a secure element for the signing key, and 24 V DC supply in an IP65 or DIN-rail enclosure.
- **Deterministic firmware (`Apache-2.0`):** Compact fixed-length binary payload compliant with the 1% `EU868` duty cycle, monotonic `uint32` anti-replay counter, UTC timestamp, relay and fail-safe status mask, cryptographic tag (`Ed25519` or `HMAC-SHA256`), and watchdog-driven fallback to a safe state.
- **Local-first server (`Apache-2.0`):** Reproducible `Docker`/OCI deployment on upstream `ChirpStack v4` (no forks), codecs and signature verifier, deterministic balance validator (classifying time windows as `VALIDADO`, `SOSPECHOSO`, `INCOMPLETO`, or `NO_VERIFICADO` — or choose English labels), and an open `REST`/`MQTT` API with `CSV`/`JSON` export.

## Repository Layout
- `hardware/kicad/` - schematics, PCB, Gerbers, and BOM
- `hardware/enclosure/` - mechanical enclosure files (STEP)
- `firmware/` - embedded deterministic firmware
- `server/chirpstack-codecs/` - codecs and deployment templates for `ChirpStack v4`
- `server/validator/` - signature verifier, deterministic validator, and open API
- `tests/` - automated tests and validation vectors
- `docs/` - assembly guides, self-hosting manual, and pilot report

## Licenses and Scope
| Component | License | File |
| :--- | :--- | :--- |
| Hardware (`KiCad`, PCB, BOM, STEP) | `CERN-OHL-S v2` | `LICENSE-HARDWARE` |
| Firmware and local-first software | `Apache-2.0` | `LICENSE-CODE` |
| Documentation, guides, and pilot report | `CC-BY-SA 4.0` | `LICENSE-DOCS` |

This repository is standalone and excludes any proprietary commercial code, schematics, or client data from `CENIT AGENDA 2030, S.L.` or `TELECOMUNICACIONES SOSEIN, S.A.`.

## Planned Milestones (9 Months)
- **M1 (Month 3):** Open hardware files (`KiCad`, Gerbers, BOM, STEP) and firmware v0.1 with frame signing, local buffer, and fail-safe behavior.
- **M2 (Month 6):** `ChirpStack v4` codecs, signature verifier, deterministic validator, open API, and reproducible container setup.
- **M3 (Month 8):** 4-6 prototypes in industrial enclosures, bench FAT tests at `SOSEIN`, and a >= 30-day pilot at **[CHOOSE `ESC-NLNET-03`: (a) Smart Energy Gran Vega, with SOSEIN's PV/electrical bench in La Rinconada as backup, OR (b) a partner energy community in Andalusia and SOSEIN's PV/electrical bench in La Rinconada]**.
- **M4 (Month 9):** Reproducible build and self-hosting guides, automated test suite, and anonymized Open Access pilot report.

## Consortium and Contact
- Technical coordination (hardware, firmware, server, docs): `CENIT AGENDA 2030, S.L.` (Seville, Spain) - https://www.cenitsf.com
- Industrial partner (enclosures, FAT bench, pilot): `TELECOMUNICACIONES SOSEIN, S.A.` (Seville, Spain) - https://www.sosein.es
- Contact: faprieto@cenitsf.com
