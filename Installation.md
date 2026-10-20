# Installation

**Requirements:** 2.0TD supply (≤ 15 kW) on PVPC, mainland Spain or Balearic Islands (Canary Islands, Ceuta and Melilla: prices only); Home Assistant 2025.11+. For the bill you also need hourly consumption (an energy sensor such as a Shelly EM, an external statistic or [Datadis](Datadis)).

## Install

1. **HACS → ⋮ → Custom repositories** → `https://github.com/BaRDaHL/pvpc_bonosocial`, type **Integration**.
2. Download **PVPC + Bono Social** and restart Home Assistant.
3. **Settings → Devices & services → Add integration → PVPC + Bono Social.** Choose the tariff (Peninsula/Balearics) and, optionally, your ESIOS token.
4. If PVPC Next is installed, the wizard offers to import it with its history. Make a backup first ([Migration](Migration)).

Then [add a supply](Supply) to get the bill.

## Update

HACS shows the new version: **Download**, restart Home Assistant and reload the browser (Ctrl+F5). On the mobile app: **Settings → Companion app → Troubleshooting → Reset frontend cache**.

## Integration options

Tariff, power for *available power*, price level target, update frequencies and the optional **ESIOS private API** (adds surplus, indexed, OMIE and gas adjustment prices).
