# Commercial OCPP 1.6J EVSE Integration & Hardware Selection Reference

Technical quick-reference maintained by **Amprisen Technology Co., Ltd.** ([amprisen.com](https://www.amprisen.com/)) for European charge point operators (CPOs), EPC installers, fleet managers, and white-label EVSE integrators.

This repository provides factual commissioning checklists, electrical deployment boundaries, and verified hardware parameters for B2B project evaluation.

---

## 1. OCPP 1.6J Commissioning Checklist (Pre-Rollout)

Before connecting commercial AC chargers to a Charge Station Management System (CSMS), confirm the following parameters during factory pre-configuration or site commissioning:

| Item | What to Verify | Why It Matters |
| :--- | :--- | :--- |
| **CSMS WebSocket URL** | Confirm `ws://` or `wss://` endpoint, port, and whether `ChargePointIdentity` is appended automatically. | Prevents handshake loops on first boot. |
| **Authentication Profile** | Match OCPP 1.6J Security Profile (Basic Auth password vs TLS client cert) to the target backend. | Required by major European CPO backends. |
| **Connectivity Path** | Confirm 4G Nano-SIM APN credentials, dual-band Wi-Fi SSID, or wired Ethernet routing where supported by the model. | Underground garages need signal checks before rollout; some AC models (such as MONTA) do not have wired LAN. |
| **RFID Format** | Confirm ISO 14443 UID byte order (MSB vs LSB) and decimal/hex string format expected by the CSMS. | Avoids valid fleet cards being rejected as unknown tags. |
| **Offline Buffering** | Test `Authorize` local list / cache behavior and `TransactionEvent` / `StopTransaction` replay after network drop. | Protects fleet charging logs during temporary 4G outages. |
| **Heartbeat & MeterValues** | Set `HeartbeatInterval` and `MeterValueSampleInterval` to balance SIM data usage against backend monitoring. | Excessive polling increases 4G data costs across large fleets. |
| **Compliance Boundary** | Confirm whether the project requires MID / German Eichrecht billing hardware or only internal cost-center tracking. | OCPP 1.6J protocol support does not equal OCA formal certification or Eichrecht billing approval. |

---

## 2. Verified Commercial Hardware Overview

All specifications below reflect Amprisen's verified commercial product baseline. Final project configurations, certifications, lead times, and commercial terms are confirmed per formal quotation and contract.

| Product Line / Model | Output Power | Key Hardware & Protocol Specs | Deployment Scope & Compliance Notes | Product / Docs Link |
| :--- | :--- | :--- | :--- | :--- |
| **AMP-PB05-OCPP** (Portable OCPP EV Charger) | 7 kW (1P 32A CEE blue) / 22 kW (3P 32A CEE red) | `230 V AC 1P / 400 V AC 3P (50 Hz)`, `-30 °C to +45 °C`, OCPP 1.6J, 4G Nano-SIM, Wi-Fi, ISO 14443 RFID, RCD Type A 30 mA + DC 6 mA, fixed non-interchangeable cable | `IP65` applies to the upstream control box only. Do not use plug adapters or extension cords. Separate unit and fixed wall holder. No Amprisen-titled full EU CE/RoHS/RED/IEC 62752:2024 complete-unit cert; no MID/Eichrecht; no VIN verification. | [Product Catalog](https://www.amprisen.com/products/) |
| **MONTA Series** (Commercial AC Wallbox) | 7–22 kW Type 2 | Open OCPP 1.6J, `5 m` tethered cable only (no socket version), `IP65 / IK10`, Wi-Fi / Bluetooth / optional 4G (no wired LAN) | Fixed commercial wallbox for workplaces, hotels, and CPO deployments; no built-in MID / Eichrecht meter. | [MONTA Series](https://www.amprisen.com/products/monta-ocpp-ac-charger-series/) |
| **Apollo Series** (AC Wallbox) | 7–22 kW Type 2 | OCPP 1.6J Optional, DEKRA CE & UKCA basis | Commercial and residential fixed Type 2 wallbox deployments; no built-in MID / Eichrecht meter. | [Product Catalog](https://www.amprisen.com/products/) |
| **AMP-COM-DOUBLE-14-44-OCPP** (Commercial Dual Pedestal) | 14–44 kW (dual socket) | Floor-mounted dual-port commercial AC pedestal, OCPP 1.6J Optional | Public car parks, office parking lots, and fleet depots; no built-in MID / Eichrecht meter. | [Commercial Floor Series](https://www.amprisen.com/products/commercial-floor-mounted-ac-charger-series/) |
| **AMP-LPS-07 / 11 / 22** (Streetlight Charger) | 7 / 11 / 22 kW Type 2 | `600 × 130 × 100 mm`, `IP54 / IK10`, `-30 °C to +50 °C`, OCPP 1.6J | EU Type 2 kerbside and municipal streetlight integration (lighting pole excluded). | [Commercial Solutions](https://www.amprisen.com/commercial-ev-charging-solutions/) |
| **AMP-COM-AD-14-44** (32-Inch AD Screen Pedestal) | 14 / 22 / 44 kW | 32-inch `1920 × 1080` display (`300 cd/m²`, 60,000 h MTBF), `IP65 / IK10`, `550 × 150 × 1600 mm`, CE/TUV | Recommended for indoor or shaded parking garages based on `300 cd/m²` screen brightness. | [Downloads](https://www.amprisen.com/downloads/) |
| **DC Fast Chargers** | 20–360 kW | Small DC (20–40 kW, IP55) and Commercial DC (30–360 kW, IP54, OCPP 1.6J/2.0.1) | Commercial fast-charging hubs and fleet depots. | [DC Fast Chargers](https://www.amprisen.com/products/category/dc-ev-charger/) |

---

## 3. Site Readiness Notes for Portable 32A CEE Commercial Pilots

When evaluating portable OCPP units (`AMP-PB05-OCPP`) on temporary sites, depots, or leased parking spaces in Germany and the EU:

1. **Pre-inspect the 32A CEE socket**: Have a qualified electrician verify upstream circuit breaker rating, continuous load thermal rating, earthing, and RCD coordination before sustained 7 kW (1P) or 22 kW (3P) charging.
2. **Respect the fixed-cable rule**: Connect the fixed 32A CEE plug directly to a matching 32A CEE receptacle. Adapters and extension leads are prohibited.
3. **Separate internal cost tracking from public billing**: OCPP session logs support internal fleet tracking, but public kWh resale or tax-compliant home reimbursement in Germany requires dedicated MID / Eichrecht-certified metering hardware.
4. **Verify regulatory scope before import**: Confirm required EU DoC, CE/RoHS/RED, and local grid operator notification rules with your compliance team prior to series deployment.

---

## 4. Official Links & B2B Support

- **Website (EN)**: https://www.amprisen.com/
- **German Portal (DE)**: https://www.amprisen.com/de/
- **Technical Datasheets**: https://www.amprisen.com/downloads/
- **B2B MOQ, Samples & OEM/ODM Terms**: https://www.amprisen.com/b2b-ordering-moq-samples-oem-terms/
- **OEM/ODM Manufacturing**: https://www.amprisen.com/ev-charger-oem-odm-manufacturer/
- **Contact**: `info@amprisen.com` (Factory-direct from Zhangjiagang, Suzhou, China; no European local repair or spare-parts warehouse; 24-month standard commercial warranty per formal contract).
