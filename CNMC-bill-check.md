# CNMC bill check

Optional second opinion: every time you enter an [actual bill](Actual-bills), the same bill is requested once from the official CNMC simulator ([facturaluz](https://comparador.cnmc.gob.es/facturaluz/inicio)) and compared with what you were charged.

## Turn on

Gear icon **⚙** of the supply → **Change supply details** → last step: **Check each bill with the CNMC** (needs the postal code).

## Result

`sensor.pvpc_bs_comprobacion_factura`: *correct* (up to €0.99 difference: below that it is almost always the hourly split of the curve, not a bill error), *does not match*, *not comparable* (the CNMC does not apply the bonus carry-over, or hourly consumption is missing), *approximate* (supply without a source: no real hourly curve, no notice), *not checked* or *CNMC not responding* (retried at night). Attributes: charged, CNMC amount, difference and breakdown. A mismatch raises a **Repairs** notice; ignore it and it will not come back for that bill.

At startup, bills already checked are reviewed with the current rules (margin, bonus limit, carry-over) without asking the CNMC again, and the notices are brought in line with them.

The hourly curve is scaled to the bill's meter kWh in each period, so a difference comes from the bill, not from your meter.

**Sent to the CNMC, for that bill only:** hourly consumption, power, bonus type and category, postal code. Not the CUPS (a sample one is used).
