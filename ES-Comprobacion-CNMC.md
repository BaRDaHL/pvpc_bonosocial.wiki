# Comprobación con la CNMC

Segunda opinión opcional: cada vez que introduces una [factura real](ES-Facturas), se pide una vez la misma factura al simulador oficial de la CNMC ([facturaluz](https://comparador.cnmc.gob.es/facturaluz/inicio)) y se compara con lo que te cobraron.

## Activar

Rueda dentada **⚙** del suministro → **Cambiar datos del suministro** → último paso: **Comprobar cada factura con la CNMC** (necesita el código postal).

## Resultado

`sensor.pvpc_bs_comprobacion_factura`: *correcta* (hasta 0,99 € de diferencia: por debajo casi siempre es el reparto horario de la curva, no un error de la factura), *no cuadra*, *no comparable* (la CNMC no aplica el arrastre del bono, o faltan horas de consumo), *aproximada* (suministro sin fuente: sin curva horaria real, sin aviso), *sin comprobar* o *la CNMC no responde* (se reintenta de madrugada). En los atributos: lo cobrado, lo de la CNMC, la diferencia y el desglose. Si no cuadra, sale un aviso en **Reparaciones**; si lo ignoras, no vuelve para esa factura.

Al arrancar, las facturas ya comprobadas se revisan con las reglas vigentes (margen, límite del bono, arrastre) sin volver a preguntar a la CNMC, y los avisos se ponen de acuerdo con ellas.

La curva horaria se ajusta a los kWh del contador de la factura en cada periodo, así que una diferencia es de la factura, no de tu medidor.

**Se envía a la CNMC, solo para esa factura:** consumo de cada hora, potencias, tipo y categoría del bono y código postal. El CUPS no (va uno de ejemplo).
