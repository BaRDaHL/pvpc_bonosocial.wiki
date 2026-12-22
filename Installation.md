# Installation

## Requirements

- **Home Assistant 2025.11** or later. That is enough for **the PVPC prices**, whatever your tariff.
- **For the bill** (optional):
  - a **2.0TD** supply (up to 15 kW) on **PVPC**, in mainland Spain or the Balearic Islands (the Canary Islands, Ceuta and Melilla get prices only);
  - an **hourly consumption source** (recommended): an energy meter, [Datadis](Datadis) or both. Without one, with your bills only, the forecast is approximate ([Supply](Supply#consumption-source)).

## Install

It is in the Home Assistant **Marketplace**, called HACS before 2026.11 (no custom repository needed).

1. [![Open in the Marketplace](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=BaRDaHL&repository=pvpc_bonosocial&category=integration) (or search **PVPC + Bono Social** in the Marketplace).
2. **Download** it and restart Home Assistant.
3. [![Add integration](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=pvpc_bonosocial) (or **Settings → Devices & services → Add integration → PVPC + Bono Social**). Choose the tariff (Peninsula/Balearics) and, optionally, your ESIOS token.
4. If PVPC Next is installed, the wizard offers to import it with its history. Make a backup first ([Migration](Migration)).

Then [add a supply](Supply) to get the bill.

## Update

The Marketplace shows the new version: **Download** and restart Home Assistant. The card reloads by itself, because its address changes with every version. If you still see the old one, see the [FAQ](FAQ). When going from 1.x to 2.0, check any template using the "… in" entities ([Migration](Migration)).

## Integration options

Tariff, "Next best price" target and the optional **ESIOS private API** (adds surplus, indexed, OMIE and gas adjustment prices). The contracted power is asked for only once, when adding the supply; *available power* comes from there too.
