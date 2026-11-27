# Card

The integration ships its own card and loads it by itself; nothing else to install. In a dashboard: **Add card → PVPC + Bono Social**.

![Card, light theme](images/card-v3-light.png) ![Card, dark theme](images/card-v3-dark.png)

It shows the current price with the icon coloured by price, today's (blue) and tomorrow's (yellow) min and max, the hourly chart with peak and standard hours shaded on working days, the bills (current and estimated; the previous one if you turn it on) and, if you want, closed bills over time. An amount with "≈" is provisional: it includes estimated hours the source has not published yet (or, without a source, it is approximate).

The card and its editor follow the Home Assistant language: Spanish, English, Catalan, Galician or Basque (English for any other).

| With bills over time | Min and max in rows |
|---|---|
| ![With bills over time](images/card-facturas-v3.png) | ![Min and max in rows](images/card-rows-v3.png) |

## The window

Tap the icon to open the full card in a window: with the three bills, the min and max, the chart and the bills over time, even if the card on your dashboard is simpler. Below there are up to three buttons. Each one opens its panel on the right (below on mobile), and opening one closes the other:

- **Upload bill** (when the card has a supply): choose one or more PDFs, or a ZIP, and they are read inside your Home Assistant. Each bill shows its data (period, issue date, total and kWh) for you to check and fix before **Save**; the ones that cannot be read are listed apart. No PDF? **Add by hand**. More in [Actual bills](Actual-bills).
- **Compare tariffs**: asks the CNMC and shows the verdict, what you pay, the top 3 offers with their links, the thermometer, the notes and the **Send to Telegram** button (or to the target you chose). More in [Compare tariffs](Compare-tariffs).
- **History**: one row per month with the best offer, the CNMC forecast and what you paid; tap a month for its 3 cheapest offers. More in [History](Compare-tariffs#history).

Saving bills and comparing tariffs need a Home Assistant administrator user.

| Upload bill | History |
|---|---|
| ![Upload bill](images/upload-bill-v3-light.png) | ![Comparison history](images/history-card-v3-light.png) |

## Editor

Everything is set in the visual editor, in collapsible sections; every option has a short help text and options that depend on something switched off are hidden.

| Section | Options |
|---|---|
| **Header** | Current price · Icon colour · Card title |
| **Bill amounts** | Previous period bill · Current period bill · Estimated bill · Position on the card (top, below the chart left or right, don't show) |
| **Min and max** | Show min and max · Show tomorrow · Show surplus prices · Layout (columns or rows) |
| **Price chart** | Show the chart · Show tomorrow · Show surplus · Shade peak hours · Title · Line width (1.5 or 2.5) · Colours (one per day, today by price or tomorrow by price) · Today's and tomorrow's colour |
| **Bills** | Show bills · Amount above bars · Trend line · Number of bills · Chart title · Bar colour |
| **Advanced** | Price, bill and surplus sensors (picked automatically) |

## YAML

All options are optional. Below are **all the options**, with the values the card writes when you **add** it from «Add card» (plus the sensors, which it finds on its own). An option left out of the YAML keeps its usual default: `factura_anterior: true`, `facturas_meses: "6"`, `facturas_tendencia: false`, `grosor: "2.5"`, `excedentes_grafica: true`, no `title` and `titulo_grafica: PVPC`.

```yaml
type: custom:pvpc-bono-social-card
# Header
current: true                   # this hour's price, big (the icon is always shown)
icon_color: price               # price, period (P1-P3) or fijo (fixed)
title: PVPC                     # next to the icon; "" = no title
# Bill amounts
factura_anterior: false         # "Previous period bill" line
factura_actual: true            # "Current period bill" line
prevision: true                 # "Estimated bill" line
factura: header                 # header (top, next to the price), below_chart (below the chart, left),
                                # below_chart_right (below the chart, right) or hidden
# Min and max
details: true                   # today's and tomorrow's min and max
extremos_manana: true           # tomorrow's, once prices are out (around 20:30)
entity_injection: sensor.pvpc_bs_precio_excedentes   # "Show surplus prices" (ESIOS private API)
extremos: columnas              # columnas (today | tomorrow) or filas (one day per row)
# Price chart
graph: true
next_day: true                  # tomorrow in the chart
excedentes_grafica: false       # the dotted surplus line
bandas: true                    # shade peak and standard hours (working days)
titulo_grafica: ""              # "" = no title
grosor: "1.5"                   # "1.5" (thin) or "2.5" (normal)
colores: fijo                   # fijo (one colour per day), precio (today by price) or precio_manana (tomorrow by price)
color_hoy: "#4269d0"
color_manana: "#f4bd4a"
# Bills
grafica_facturas: false         # closed bills over time, at the bottom
facturas_importe: true          # amount above each bar
facturas_tendencia: true        # trend line
facturas_meses: "12"            # 3, 5, 6, 9 or 12
titulo_facturas: Facturas       # "" = no title
color_facturas: "#4269d0"
```

The options of the old `pvpc-hourly-pricing-card` (`show_current`, `show_details`, `show_graph`, `show_only_today`) still work: just change the `type` to `custom:pvpc-bono-social-card`.

## Bill history as a separate card

```yaml
type: statistics-graph
entities:
  - pvpc_bonosocial:facturas_casa   # "casa" = your supply name
stat_types: [max]
period: month
days_to_show: 365                   # 150/180/270/365 = last 5/6/9/12 bills
chart_type: bar
```

If the card shows *Configuration error*, see the [FAQ](FAQ).
