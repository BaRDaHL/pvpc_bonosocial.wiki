# Migration

Make a **backup** before migrating.

- **From PVPC Next:** when adding the integration (or from the Repairs notice) its configuration and entities are imported **with their history and statistics**, always after you confirm. Then delete the empty PVPC Next entry and uninstall it from the Marketplace (formerly HACS).
- **From version 0.2 of this integration:** automatic on update; the first supply is created with your data and the old "cost today" becomes its cost.
- **From 1.x to 2.0:** automatic, nothing to do, with two changes that may affect your templates and automations:
  - the **"… in"** entities are now the **time** of the change, not the hours left; rewrite comparisons using `| float` as explained in [Entities and services](Entities-and-services#the--in-entities). The "Update rate of … in" options are gone; any you had disabled stays disabled and can be enabled from the entity;
  - the `price_XXh` attributes of the price sensors are still in the state, but are no longer recorded in history.

  A Datadis account you used as an "external statistic" moves to the **Datadis** profile by itself, with the same figures.
- **New names:** migrated entities become `sensor.pvpc_bs_*`, keeping history and statistics (e.g. `sensor.esios_pvpc` → `sensor.pvpc_bs_precio`). The Energy dashboard is updated automatically; a notice lists the changes so you can update scripts, automations and dashboards.
