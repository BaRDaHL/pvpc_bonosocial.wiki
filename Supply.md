# Supply

A supply is one electricity contract. It enables the bill, the Energy dashboard cost, the tariff comparison and the CNMC check.

## Add

**Settings → Devices & services → PVPC + Bono Social → Add supply**:

1. **Name**, contracted power **P1** and **P2**.
2. **Social bonus**: none, vulnerable, severe vulnerable or at risk of exclusion, and the **household** (sets the yearly discounted kWh).
3. **Consumption source** (see below). Depending on your choice, the meter, the [Datadis](Datadis) account (one already added or a new one, with your user and password) or both.
4. Optional, if the meter may be a Shelly: IP of a **1st-gen Shelly EM**; its internal memory fills or fixes missing hours.
5. **End of the last bill** (the "to" date of your last bill), days until it is issued, meter rental and accumulated discounted kWh.
6. Optional: **postal code**, needed for [Compare tariffs](Compare-tariffs) and the [CNMC bill check](CNMC-bill-check), and the checkboxes to compare every month, [complete the history](Compare-tariffs#history) and check each bill.
7. **Current bill**: while the source has not published the latest hours, *estimate what is pending* (default, provisional figures marked "≈") or *only what has been received* ("data up to …"). The end-of-period forecast always estimates them.

## Consumption source

| Option | How it works |
|---|---|
| **A meter** | Any cumulative energy sensor (kWh or Wh, `total` or `total_increasing`): Shelly, Emporia, IoTaWatt, P1 reader, Zigbee clamp, `utility_meter`… The most up to date. |
| **Datadis** | The official meter curve. It lags 1 to 5 days: what is missing is estimated until it arrives. |
| **Both** | Datadis rules for the hours it has published and the meter, calibrated against Datadis, covers the latest hours and any day Datadis rejects. If they differ by more than 10 %, a Repairs notice. The most accurate. |
| **None** | Your [bills](Actual-bills) only: the current bill is an approximate forecast based on the last real bill; no cost for today and no discounted kWh left. |
| *Advanced* | An external statistic from another integration (`domain:object`). |

If the meter is renamed, it is followed automatically. If the source stops providing data (over 24 h with a meter, 7 days with Datadis or a statistic), a notice appears in **Repairs** ("The consumption source of … has no data"; with Datadis, its own wording); with a meter or a statistic, **Fix** lets you pick another one. The notice clears itself when data returns.

## Change it later

Gear icon **⚙** of the supply → **Change supply details**. If the power, the bonus or the household changes, you are asked from which day: earlier days keep the old contract.

**Changing the source** is done there too, without reinstalling: real bills, the bonus carry-over and the statistics are kept, and estimated periods are recalculated with the new source once it has data for them (backwards, when adding Datadis).

The billing end date is also editable as `date.pvpc_bs_fin_periodo`, in case the meter is read on another day.
