# Tarjeta

La integración trae su propia tarjeta y la carga sola; no hay que instalar nada más. En un panel: **Añadir tarjeta → PVPC + Bono Social**. Todo se configura en el editor visual.

![Tarjeta, tema claro](images/card-small-light-v2.png) ![Tarjeta, tema oscuro](images/card-small-dark-v2.png)

Muestra el precio actual (icono coloreado por precio), el mínimo y el máximo de hoy (azul) y de mañana (amarillo), la gráfica por horas en escalones con punta y llano sombreados en los laborables, las facturas (anterior, en curso y estimada) y, si quieres, la evolución de las facturas cerradas.

Al pulsar el icono se abre la tarjeta completa en una ventana, con el botón **Comparar tarifas**: abre al lado (debajo en el móvil) las 5 mejores ofertas con enlace a la CNMC y el botón **Enviar a Telegram** ([Comparar tarifas](ES-Comparar-tarifas)).

| Con la evolución de facturas | Mínimo y máximo en filas |
|---|---|
| ![Con evolución de facturas](images/card.png) | ![Mínimo y máximo en filas](images/card-rows-v2.png) |

## YAML

Todas las opciones son opcionales.

```yaml
type: custom:pvpc-bono-social-card
entity: sensor.pvpc_bs_precio   # se detecta sola
current: true                   # el precio de esta hora, en grande
details: true                   # mínimos y máximos
graph: true                     # la gráfica
next_day: true                  # incluir mañana
factura: header                 # header, below_chart o hidden
factura_anterior: true          # línea «Factura periodo anterior»
factura_actual: true            # línea «Factura periodo en curso»
prevision: true                 # línea «Factura estimada»
icon_color: price               # price, period o fijo
colores: fijo                   # fijo (un color por día) o precio (hoy coloreado por precio)
color_hoy: "#4269d0"
color_manana: "#f4bd4a"
bandas: true                    # punta y llano sombreados
entity_injection: sensor.pvpc_bs_precio_excedentes   # precio de excedentes, en punteado
ventana: true                   # al pulsar el icono, la tarjeta completa (con «Comparar tarifas»)
extremos: columnas              # mínimo y máximo diarios: columnas (hoy | mañana) o filas (un día por fila)
titulo_grafica: PVPC            # "" = sin título
grafica_facturas: true          # evolución de facturas al pie
facturas_meses: "6"             # 3, 5, 6, 9 o 12
titulo_facturas: Facturas
color_facturas: "#4269d0"
facturas_importe: true          # importe encima de cada barra
facturas_tendencia: false       # línea de tendencia
```

Las opciones de la antigua `pvpc-hourly-pricing-card` (`show_current`, `show_details`, `show_graph`, `show_only_today`) siguen valiendo: basta con cambiar el `type` a `custom:pvpc-bono-social-card`.

## Evolución de facturas en una tarjeta aparte

```yaml
type: statistics-graph
entities:
  - pvpc_bonosocial:facturas_casa   # «casa» = nombre de tu suministro
stat_types: [max]
period: month
days_to_show: 180                   # 150/180/270/365 = últimas 5/6/9/12 facturas
chart_type: bar
```

Si la tarjeta sale «Error de configuración», mira las [Preguntas frecuentes](ES-Preguntas-frecuentes).
