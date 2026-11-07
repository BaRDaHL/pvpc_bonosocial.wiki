# Installation

**Requirements:** 2.0TD supply (≤ 15 kW) on PVPC, mainland Spain or Balearic Islands (Canary Islands, Ceuta and Melilla: prices only); Home Assistant 2025.11+. For the bill you also need hourly consumption (an energy sensor such as a Shelly EM, an external statistic or [Datadis](Datadis)).

## Install

It is in the **HACS** default store (no custom repository needed).

1. [![Open in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=BaRDaHL&repository=pvpc_bonosocial&category=integration) — or search **PVPC + Bono Social** in HACS.
2. **Download** it and restart Home Assistant.
3. [![Add integration](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=pvpc_bonosocial) — or **Settings → Devices & services → Add integration → PVPC + Bono Social.** Choose the tariff (Peninsula/Balearics) and, optionally, your ESIOS token.
4. If PVPC Next is installed, the wizard offers to import it with its history. Make a backup first ([Migration](Migration)).

Then [add a supply](Supply) to get the bill.

## Update

HACS shows the new version: **Download**, restart Home Assistant and reload the browser (Ctrl+F5). On the mobile app: **Settings → Companion app → Troubleshooting → Reset frontend cache**.

## Integration options

Tariff, "Next best price" target, update rate of the countdowns and the optional **ESIOS private API** (adds surplus, indexed, OMIE and gas adjustment prices). The contracted power is asked for only once, when adding the supply; *available power* comes from there too.
