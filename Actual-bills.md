# Actual bills

Entering the real bill fixes the meter reading date, recalibrates the meter (it never measures exactly like the official meter), corrects the social bonus balance and rewrites that period's cost in the Energy dashboard. Every bill improves the forecast.

## Enter a bill

**From the card** (the easiest way): tap the icon and, in the window, **Upload bill**.

1. **Choose PDF or ZIP**: one or more PDFs, or a ZIP (at most 12 files).
2. Each bill shows what was read: period, issue date, total, kWh in P1/P2/P3 and discounted kWh. Check it against the bill and fix whatever is needed; **Remove** drops one. The ones that could not be read are listed at the end.
3. **Save**: they all go in at once.

No PDF? **Add by hand** opens a blank bill. You need an administrator user.

![Upload bill from the card](images/upload-bill-v3-light.png)

**From the settings:**

1. Gear icon **⚙** of the supply → **Enter actual bill**.
2. Upload the **PDF**: period, issue date, kWh in P1/P2/P3, total and discounted kWh are read automatically.
3. Check and confirm. Then **Add another bill** or **Finish**.

**Several bills at once:** put the PDFs in a **ZIP** and upload it. You get a list (period and amount of each, and any that could not be read) and confirm them all with one click. At most 12 PDFs per ZIP (a year of bills) and 4 MiB per PDF.

**No PDF?** Leave the file empty and type the data.

- A bill overlapping an existing one (e.g. a corrective bill) replaces it. A credit note asks for the bill that replaces it.
- The PDF is read inside your Home Assistant and deleted afterwards.
- If the bill includes the refund of the **guarantee deposit**, the reader subtracts it from the total: it is not electricity.
- Automations: service `pvpc_bonosocial.conciliar_factura` (and `pvpc_bonosocial.leer_facturas` to read PDFs without entering them).

> ⚠️ Automatic PDF reading only supports **Comercializadora Regulada, Gas & Power (Naturgy)**. Other suppliers: type the data by hand, or see [Volunteers](Volunteers).

## Bill history

Each closed period is stored in the statistic `pvpc_bonosocial:facturas_<supply>`. Periods before your first known bill are **calculated from stored consumption** (up to 12 periods back) and drawn as an outline in the [card](Card) until you enter the real bill. Calculated bills are not used for calibration or for the bonus carry-over.

A closed period with hours of missing consumption (the meter is newer than the bill, or Datadis has not published yet) does not leave any bonus balance for the following periods either: what was not measured is not energy you saved. As soon as the consumption arrives, or you enter the real bill, the balance is corrected automatically. And a real bill that does not match the meter (official reading ÷ meter outside 0.8–1.2) does not calibrate it, and a notice appears in **Repairs** until you correct it; the other bills keep calibrating.
