# Tarjeta

La integración trae su propia tarjeta y la carga sola; no hay que instalar nada más. En un panel: **Añadir tarjeta → PVPC + Bono Social**.

![Tarjeta, tema claro](images/card-v3-light.png) ![Tarjeta, tema oscuro](images/card-v3-dark.png)

Muestra el precio actual con el icono coloreado por precio, el mínimo y el máximo de hoy (azul) y de mañana (amarillo), la gráfica por horas con punta y llano sombreados en los laborables, las facturas (en curso y estimada; la anterior, si la activas) y, si quieres, la evolución de las facturas cerradas. Un importe con «≈» es provisional: lleva estimadas horas que la fuente aún no ha publicado (o, sin fuente, es aproximado).

La tarjeta y su editor salen en el idioma de Home Assistant: español, inglés, catalán, gallego o euskera (en otros, en inglés).

| Con la evolución de facturas | Mínimo y máximo en filas |
|---|---|
| ![Con evolución de facturas](images/card-facturas-v3.png) | ![Mínimo y máximo en filas](images/card-rows-v3.png) |

## La ventana

Al pulsar el icono se abre la tarjeta completa en una ventana: con las tres facturas, los mínimos y máximos, la gráfica y la evolución de facturas, aunque la del panel la tengas más sencilla. Debajo hay hasta tres botones. Cada uno abre su panel a la derecha (debajo en el móvil), y al abrir uno se cierra el que hubiera:

- **Subir factura** (si la tarjeta tiene un suministro): eliges uno o varios PDF, o un ZIP, y se leen en tu Home Assistant. Cada factura sale con sus datos (periodo, emisión, total y kWh) para que los revises y corrijas antes de **Guardar**; las que no se pueden leer salen aparte. Sin PDF, **Añadir a mano**. Más en [Facturas reales](ES-Facturas).
- **Comparar tarifas**: pregunta a la CNMC y enseña el veredicto, lo que pagas, las 3 mejores ofertas con su enlace, el termómetro, los avisos y el botón **Enviar a Telegram** (o al destino que hayas elegido). Más en [Comparar tarifas](ES-Comparar-tarifas).
- **Histórico**: un mes por fila con la mejor oferta, la previsión de la CNMC y lo pagado; al tocar un mes, sus 3 ofertas más baratas. Más en [Histórico](ES-Comparar-tarifas#histórico).

Guardar facturas y comparar tarifas necesitan un usuario administrador de Home Assistant.

| Subir factura | Histórico |
|---|---|
| ![Subir factura](images/upload-bill-v3-light.png) | ![Histórico de comparativas](images/history-card-v3-light.png) |

## Editor

Todo se configura en el editor visual, por secciones plegables; cada opción lleva una ayuda corta y lo que depende de algo apagado se oculta.

| Sección | Opciones |
|---|---|
| **Cabecera** | Precio actual · Color del icono · Título de la tarjeta |
| **Importes de la factura** | Factura periodo anterior · Factura periodo en curso · Factura estimada · Posición en la tarjeta (arriba, bajo la gráfica a la izquierda o a la derecha, no mostrar) |
| **Mínimos y máximos** | Mostrar mínimos y máximos · Mostrar mañana · Mostrar precios de los excedentes · Disposición (columnas o filas) |
| **Gráfica de precios** | Mostrar la gráfica · Mostrar mañana · Mostrar excedentes · Punta y llano sombreados · Título · Grosor de las líneas (1,5 o 2,5) · Colores (un color por día, hoy por precio o mañana por precio) · Color de hoy y de mañana |
| **Facturas** | Mostrar facturas · Importe sobre las barras · Línea de tendencia · Cantidad de facturas · Título de la gráfica · Color de las barras |
| **Avanzado** | Sensores de precio, de factura y de excedentes (se eligen solos) |

## YAML

Todas las opciones son opcionales. Abajo van **todas las opciones**, con los valores que escribe la tarjeta al **añadirla** desde «Añadir tarjeta» (además de los sensores, que detecta sola). Si una opción no se pone en el YAML, vale lo de siempre: `factura_anterior: true`, `facturas_meses: "6"`, `facturas_tendencia: false`, `grosor: "2.5"`, `excedentes_grafica: true`, sin `title` y `titulo_grafica: PVPC`.

```yaml
type: custom:pvpc-bono-social-card
# Cabecera
current: true                   # precio de esta hora, en grande (el icono sale siempre)
icon_color: price               # price (por precio), period (por periodo P1-P3) o fijo
title: PVPC                     # junto al icono; "" = sin título
# Importes de la factura
factura_anterior: false         # línea «Factura periodo anterior»
factura_actual: true            # línea «Factura periodo en curso»
prevision: true                 # línea «Factura estimada»
factura: header                 # header (arriba, junto al precio), below_chart (bajo la gráfica, izquierda),
                                # below_chart_right (bajo la gráfica, derecha) o hidden
# Mínimos y máximos
details: true                   # mínimo y máximo de hoy y de mañana
extremos_manana: true           # los de mañana, cuando ya hay precios (sobre las 20:30)
entity_injection: sensor.pvpc_bs_precio_excedentes   # «Mostrar precios de los excedentes» (API privada de ESIOS)
extremos: columnas              # columnas (hoy | mañana) o filas (un día por fila)
# Gráfica de precios
graph: true
next_day: true                  # mañana en la gráfica
excedentes_grafica: false       # la línea punteada de los excedentes
bandas: true                    # punta y llano sombreados (laborables)
titulo_grafica: ""              # "" = sin título
grosor: "1.5"                   # "1.5" (fino) o "2.5" (normal)
colores: fijo                   # fijo (un color por día), precio (hoy por precio) o precio_manana (mañana por precio)
color_hoy: "#4269d0"
color_manana: "#f4bd4a"
# Facturas
grafica_facturas: false         # evolución de las facturas cerradas, al pie
facturas_importe: true          # importe sobre cada barra
facturas_tendencia: true        # línea de tendencia
facturas_meses: "12"            # 3, 5, 6, 9 o 12
titulo_facturas: Facturas       # "" = sin título
color_facturas: "#4269d0"
```

Las opciones de la antigua `pvpc-hourly-pricing-card` (`show_current`, `show_details`, `show_graph`, `show_only_today`) siguen valiendo: basta con cambiar el `type` a `custom:pvpc-bono-social-card`.

## Evolución de facturas en una tarjeta aparte

```yaml
type: statistics-graph
entities:
  - pvpc_bonosocial:facturas_casa   # «casa» = nombre de tu suministro
stat_types: [max]
period: month
days_to_show: 365                   # 150/180/270/365 = últimas 5/6/9/12 facturas
chart_type: bar
```

Si la tarjeta sale «Error de configuración», mira las [Preguntas frecuentes](ES-Preguntas-frecuentes).
