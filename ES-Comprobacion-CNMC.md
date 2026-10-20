# Comprobación con la CNMC

Segunda opinión opcional: cada vez que introduces una [factura real](ES-Facturas), se pide una vez la misma factura al simulador oficial de la CNMC ([facturaluz](https://comparador.cnmc.gob.es/facturaluz/inicio)) y se compara con lo que te cobraron.

## Activar

Rueda dentada **⚙** del suministro → **Cambiar datos del suministro** → último paso: **Comprobar cada factura con la CNMC** (necesita el código postal).

## Resultado

`sensor.pvpc_bs_comprobacion_factura`: *correcta* (≤ 0,10 € de diferencia), *no cuadra*, *no comparable* (la CNMC no aplica el arrastre del bono), *sin comprobar* o *la CNMC no responde* (se reintenta de madrugada). En los atributos: lo cobrado, lo de la CNMC, la diferencia y el desglose. Si no cuadra, sale un aviso en **Reparaciones**; si lo ignoras, no vuelve para esa factura.

La curva horaria se ajusta a los kWh del contador de la factura en cada periodo, así que una diferencia es de la factura, no de tu medidor.

**Se envía a la CNMC, solo para esa factura:** consumo de cada hora, potencias, tipo y categoría del bono y código postal. El CUPS no (va uno de ejemplo).
