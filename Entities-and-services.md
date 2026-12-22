# Entities and services

All entities start with `sensor.pvpc_bs_` unless stated.

## Prices

| Entity | Meaning |
|---|---|
| `precio` | Current price (€/kWh); attributes `price_XXh` and `price_next_day_XXh` (not stored in the history) |
| `periodo`, `siguiente_periodo`, `siguiente_periodo_en` | Current energy period, next one and when it starts (timestamp, shown as "in 34 minutes") |
| `periodo_potencia`, `siguiente_periodo_potencia`, `siguiente_periodo_potencia_en`, `potencia_disponible` | Power periods (and when the next one starts) and available power |
| `precio_minimo`, `precio_maximo`, `precio_medio` | Today's min, max and average |
| `nivel_precio`, `siguiente_mejor_precio`, `siguiente_mejor_precio_en`, `siguiente_precio`, `siguiente_precio_en`, `precios_mejores` | Price level and next cheap hour (the "… in" entities are the time it arrives, see below) |
| `precio_excedentes`, `precio_indexado`, `precio_omie`, `ajuste_gas` | With the ESIOS private API |

### The "… in" entities

`siguiente_precio_en`, `siguiente_mejor_precio_en`, `siguiente_periodo_en` and `siguiente_periodo_potencia_en` are the **time the change arrives** (timestamp; Home Assistant shows it as "in 34 minutes"). They only change when the target changes, not every minute. If there is nothing ahead (e.g. tomorrow's prices are not published yet), they are "unknown".

To get the time left in a template, subtract `now()`. For example, "less than 30 minutes to the cheap hour":

```yaml
condition:
  - condition: template
    value_template: >
      {% set t = as_datetime(states('sensor.pvpc_bs_siguiente_mejor_precio_en')) %}
      {{ t is not none and t - now() < timedelta(minutes=30) }}
```

Up to v1.x they were durations in hours ("0.5" = half an hour): a template with `| float < 0.5` has to be rewritten like this.

## Per supply

| Entity | Meaning |
|---|---|
| `factura_actual` | "Current period bill forecast": what the current period is expected to cost when it closes (on the card, "Current bill" is what has been spent so far); attributes: spent so far, range, breakdown |
| `factura_anterior` | Last closed bill: estimated, or the real one with its deviation |
| `coste_hoy` | Today's cost |
| `precio_real` | Real cost of one more kWh this hour, with bonus and taxes |
| `kwh_bonificables` | Discounted kWh left in the period |
| `estado_datos` | Diagnostics: prices, consumption, calibration, accuracy, Shelly. New states in 2.0: *Waiting for data (provisional)*, when the source is within its normal delay, and *No consumption source* |
| `comprobacion_factura` | [CNMC bill check](CNMC-bill-check) |
| `mejor_alternativa` | [Compare tariffs](Compare-tariffs); `historico` attribute with the [monthly history](Compare-tariffs#history) (not recorded in history) |
| `date.pvpc_bs_fin_periodo` | End of the billing period (editable) |
| `button.pvpc_bs_comparar_tarifas` | Run the tariff comparison |

## Datadis

| Entity | Meaning |
|---|---|
| `estado_datadis` | Status of each account: *With data*, *Months still to download*, *No data*, *No recent data*, *Waiting for the first query*, *Wrong user or password* or *Datadis not responding*. Attributes: `ultimo_dia` (last day with data), `ultima_consulta`, `proxima_consulta`, `dias_rechazados`, `meses_pendientes`, `detalle_error` and `historico` (progress of the full history download). With several accounts, the second and later ones carry their name at the end |

Each account stores its curve in the statistic `pvpc_bonosocial:energia_datadis_<name>`.

Statistics: `pvpc_bonosocial:coste_<supply>` ([Energy dashboard](Energy-dashboard)) and `pvpc_bonosocial:facturas_<supply>` ([bill history](Actual-bills#bill-history)).

## Services

| Service | Fields |
|---|---|
| `pvpc_bonosocial.conciliar_factura` | `suministro`, `inicio`, `fin`, `emision`, `kwh_p1`, `kwh_p2`, `kwh_p3`, `total`, `kwh_bonificados`, `comprobar` |
| `pvpc_bonosocial.leer_facturas` | `suministro`, `archivos` (ids of uploaded PDF or ZIP files, up to 12). Returns the data read without entering anything; used by the card's **Upload bill**. Administrators only |
| `pvpc_bonosocial.enviar_resumen` | `manana`, `destino`, `dry_run` |
| `pvpc_bonosocial.comparar_tarifas` | `suministro`, `destino`, `notificacion`, `enviar` |
| `pvpc_bonosocial.enviar_comparativa` | `suministro`, `destino` |
