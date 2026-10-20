# Supply

A supply is one electricity contract. It enables the bill, the Energy dashboard cost, the tariff comparison and the CNMC check.

## Add

**Settings → Devices & services → PVPC + Bono Social → Add supply**:

1. **Name**, contracted power **P1** and **P2**.
2. **Social bonus**: none, vulnerable, severe vulnerable or at risk of exclusion, and the **household** (sets the yearly discounted kWh).
3. **Consumption source**: an energy sensor (e.g. Shelly EM) or an external statistic (e.g. [Datadis](Datadis)).
4. Optional: IP of a **1st-gen Shelly EM**; its internal memory fills or fixes missing hours.
5. **End of the last bill** (the "to" date of your last bill), days until it is issued, meter rental and accumulated discounted kWh.
6. Optional: **postal code**, needed for [Compare tariffs](Compare-tariffs) and the [CNMC bill check](CNMC-bill-check).

## Change it later

Gear icon **⚙** of the supply → **Change supply details**. If the power, the bonus or the household changes, you are asked from which day: earlier days keep the old contract.

The billing end date is also editable as `date.pvpc_bs_fin_periodo`, in case the meter is read on another day.
