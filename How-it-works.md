# How it works

## The bill

Rebuilt like the regulated supplier's (COR): power term (tolls, charges and marketing margin per day), energy at each hour's PVPC, social bonus discount on the eligible part, electricity tax (with its minimum), meter rental and VAT, rounded line by line. Every regulated value lives in `engine/tarifas.json` with its source (BOE or regulated bills) and validity dates; a weekly job watches the BOE for changes.

- **Periods and holidays** (CNMC Circular 3/2020, art. 7): weekends, 6 January and fixed-date national holidays are off-peak all day. **Maundy Thursday and Good Friday are not** (no fixed date). When ESIOS publishes each hour's toll, that is used.
- **Social bonus** ([RD 897/2017](https://www.boe.es/buscar/act.php?id=BOE-A-2017-11505), art. 6.3 and annex I): yearly limit by household, prorated per day, plus unused kWh from the previous 12 months.
- **Taxes:** electricity tax ([Law 38/1992](https://www.boe.es/buscar/act.php?id=BOE-A-1992-28741)) and VAT ([Law 37/1992](https://www.boe.es/buscar/act.php?id=BOE-A-1992-28740)), with each temporary reduction.
- **Prices and tolls:** ESIOS (REE) public PVPC file.

## Accuracy

- **Formula:** 21 of 21 real COR bills to the cent (with the bill's kWh).
- **With a meter:** with bills entered, **€0.45 average error** (max €1.27) over 8 real bills. The first one, still uncalibrated, was off by €2.68.
- **Mid-period forecast:** depends on how your consumption changes; `factura_actual` gives a low–high range.
- **Contract changes mid-period:** calculated in segments. A bonus starting or ending mid-period is an estimate until you enter the real bill.
