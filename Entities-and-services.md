# Entities and services

All entities start with `sensor.pvpc_bs_` unless stated.

## Prices

| Entity | Meaning |
|---|---|
| `precio` | Current price (€/kWh); attributes `price_XXh` and `price_next_day_XXh` |
| `periodo`, `siguiente_periodo`, `siguiente_periodo_en` | Current energy period, next one and time left (duration in hours, shown as "9 h 34 min") |
| `periodo_potencia`, `siguiente_periodo_potencia`, `potencia_disponible` | Power periods and available power |
| `precio_minimo`, `precio_maximo`, `precio_medio` | Today's min, max and average |
| `nivel_precio`, `siguiente_mejor_precio`, `siguiente_mejor_precio_en`, `precios_mejores` | Price level and next cheap hour (the "… in" entities are durations in hours) |
| `precio_excedentes`, `precio_indexado`, `precio_omie`, `ajuste_gas` | With the ESIOS private API |

## Per supply

| Entity | Meaning |
|---|---|
| `factura_actual` | "Current period bill forecast": what the current period is expected to cost when it closes (on the card, "Current bill" is what has been spent so far); attributes: spent so far, range, breakdown |
| `factura_anterior` | Last closed bill: estimated, or the real one with its deviation |
| `coste_hoy` | Today's cost |
| `precio_real` | Real cost of one more kWh this hour, with bonus and taxes |
| `kwh_bonificables` | Discounted kWh left in the period |
| `estado_datos` | Diagnostics: prices, consumption, calibration, accuracy, Shelly |
| `comprobacion_factura` | [CNMC bill check](CNMC-bill-check) |
| `mejor_alternativa` | [Compare tariffs](Compare-tariffs) |
| `date.pvpc_bs_fin_periodo` | End of the billing period (editable) |
| `button.pvpc_bs_comparar_tarifas` | Run the tariff comparison |

Statistics: `pvpc_bonosocial:coste_<supply>` ([Energy dashboard](Energy-dashboard)) and `pvpc_bonosocial:facturas_<supply>` ([bill history](Actual-bills#bill-history)).

## Services

| Service | Fields |
|---|---|
| `pvpc_bonosocial.conciliar_factura` | `suministro`, `inicio`, `fin`, `emision`, `kwh_p1`, `kwh_p2`, `kwh_p3`, `total`, `kwh_bonificados` |
| `pvpc_bonosocial.enviar_resumen` | `manana`, `destino`, `dry_run` |
| `pvpc_bonosocial.comparar_tarifas` | `suministro`, `destino`, `notificacion`, `enviar` |
| `pvpc_bonosocial.enviar_comparativa` | `suministro`, `destino` |
