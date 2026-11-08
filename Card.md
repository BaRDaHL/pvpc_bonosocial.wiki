# Card

The integration ships and loads its own card; nothing else to install. In a dashboard: **Add card → PVPC + Bono Social**. Everything is set in the visual editor.

![Card, light theme](images/card-small-light-v2.png) ![Card, dark theme](images/card-small-dark-v2.png)

It shows the current price (icon coloured by price), today's (blue) and tomorrow's (yellow) min/max, a stepped hourly chart with peak and standard hours shaded on working days, the bills (previous, current and forecast) and, optionally, the history of closed bills.

Tap the icon to open the full card in a window, with the **Compare tariffs** button: it opens, alongside (below on mobile), the top 5 offers with CNMC links and the **Send to Telegram** button ([Compare tariffs](Compare-tariffs)).

| With bill history | Daily min and max in rows |
|---|---|
| ![With bill history](images/card.png) | ![Min and max in rows](images/card-rows-v2.png) |

## YAML

All options are optional.

```yaml
type: custom:pvpc-bono-social-card
entity: sensor.pvpc_bs_precio   # detected automatically
current: true                   # this hour's price, in large type
details: true                   # min and max
graph: true                     # the chart
next_day: true                  # include tomorrow
factura: header                 # header, below_chart or hidden
factura_anterior: true          # "Previous period bill" line
factura_actual: true            # "Current period bill" line
prevision: true                 # "Estimated bill" line
icon_color: price               # price, period or fijo
colores: fijo                   # fijo (one colour per day) or precio (today coloured by price)
color_hoy: "#4269d0"
color_manana: "#f4bd4a"
bandas: true                    # shade peak and standard hours
entity_injection: sensor.pvpc_bs_precio_excedentes   # surplus price, dotted
ventana: true                   # tap the icon for the full card (with "Compare tariffs")
extremos: columnas              # daily min and max: columnas (today | tomorrow) or filas (one day per row)
titulo_grafica: PVPC            # "" = no title
grafica_facturas: true          # bill history at the bottom
facturas_meses: "6"             # 3, 5, 6, 9 or 12
titulo_facturas: Facturas
color_facturas: "#4269d0"
facturas_importe: true          # amount above each bar
facturas_tendencia: false       # trend line
```

Old `pvpc-hourly-pricing-card` options (`show_current`, `show_details`, `show_graph`, `show_only_today`) still work: just change the `type` to `custom:pvpc-bono-social-card`.

## Bill history as a separate card

```yaml
type: statistics-graph
entities:
  - pvpc_bonosocial:facturas_casa   # "casa" = your supply name
stat_types: [max]
period: month
days_to_show: 180                   # 150/180/270/365 = last 5/6/9/12 bills
chart_type: bar
```

If the card shows *Configuration error*, see the [FAQ](FAQ).
