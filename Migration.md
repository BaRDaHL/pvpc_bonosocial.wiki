# Migration

Make a **backup** before migrating.

- **From PVPC Next:** when adding the integration (or from the Repairs notice) its configuration and entities are imported **with their history and statistics**, always after you confirm. Then delete the empty PVPC Next entry and uninstall it from HACS.
- **From version 0.2 of this integration:** automatic on update; the first supply is created with your data and the old "cost today" becomes its cost.
- **New names:** migrated entities become `sensor.pvpc_bs_*`, keeping history and statistics (e.g. `sensor.esios_pvpc` → `sensor.pvpc_bs_precio`). The Energy dashboard is updated automatically; a notice lists the changes so you can update scripts, automations and dashboards.
