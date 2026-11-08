# Cómo se calcula

## La factura

Se rehace como la de la comercializadora de referencia (COR): término de potencia (peajes, cargos y margen de comercialización por días), energía al PVPC de cada hora, descuento del bono social sobre la parte con derecho, impuesto eléctrico (con su mínimo), alquiler del contador e IVA, con redondeo por línea. Cada valor regulado está en `engine/tarifas.json` con su fuente (BOE o facturas de la COR) y sus fechas de vigencia; una tarea semanal vigila el BOE.

- **Periodos y festivos** (Circular CNMC 3/2020, art. 7): fines de semana, 6 de enero y festivos nacionales de fecha fija son valle todo el día. **Jueves y Viernes Santo no** (no tienen fecha fija). Cuando ESIOS publica el peaje de cada hora, se usa ese.
- **Bono social** ([RD 897/2017](https://www.boe.es/buscar/act.php?id=BOE-A-2017-11505), art. 6.3 y anexo I): límite anual según la unidad de convivencia, prorrateado por días, más los kWh no consumidos de los 12 meses anteriores.
- **Impuestos:** impuesto eléctrico ([Ley 38/1992](https://www.boe.es/buscar/act.php?id=BOE-A-1992-28741)) e IVA ([Ley 37/1992](https://www.boe.es/buscar/act.php?id=BOE-A-1992-28740)), con cada rebaja temporal.
- **Precios y peajes:** archivo público del PVPC de ESIOS (REE).

## Precisión

- **Fórmula:** 21 de 21 facturas reales de la COR al céntimo (con los kWh de la factura).
- **Con un medidor:** con facturas introducidas, **0,45 € de error medio** (máximo 1,27 €) en 8 facturas reales. La primera, todavía sin calibrar, se desvió 2,68 €.
- **Previsión a mitad de periodo:** depende de cuánto cambie tu consumo; `factura_actual` da un rango bajo–alto.
- **Cambios de contrato a mitad de periodo:** se calculan por tramos. Si el bono empieza o acaba a mitad de periodo, es una estimación hasta que metas la factura real.
