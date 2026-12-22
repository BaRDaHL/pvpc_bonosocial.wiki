# Entidades y servicios

Todas empiezan por `sensor.pvpc_bs_` salvo que se indique.

## Precios

| Entidad | Qué es |
|---|---|
| `precio` | Precio actual (€/kWh); atributos `price_XXh` y `price_next_day_XXh` (no se guardan en el historial) |
| `periodo`, `siguiente_periodo`, `siguiente_periodo_en` | Periodo de energía actual, el siguiente y cuándo empieza (marca de tiempo, se ve como «dentro de 34 min») |
| `periodo_potencia`, `siguiente_periodo_potencia`, `siguiente_periodo_potencia_en`, `potencia_disponible` | Periodos de potencia (y cuándo empieza el siguiente) y potencia disponible |
| `precio_minimo`, `precio_maximo`, `precio_medio` | Mínimo, máximo y media de hoy |
| `nivel_precio`, `siguiente_mejor_precio`, `siguiente_mejor_precio_en`, `siguiente_precio`, `siguiente_precio_en`, `precios_mejores` | Nivel del precio y próxima hora barata (las entidades «… en» son la hora a la que llega, ver abajo) |
| `precio_excedentes`, `precio_indexado`, `precio_omie`, `ajuste_gas` | Con la API privada de ESIOS |

### Las entidades «… en»

`siguiente_precio_en`, `siguiente_mejor_precio_en`, `siguiente_periodo_en` y `siguiente_periodo_potencia_en` son la **hora a la que llega** el cambio (marca de tiempo; Home Assistant la enseña como «dentro de 34 min»). Solo cambian cuando cambia el objetivo, no cada minuto. Si no hay nada por delante (p. ej. aún no se han publicado los precios de mañana), quedan como «desconocido».

Para saber cuánto falta en una plantilla, resta `now()`. Por ejemplo, «faltan menos de 30 minutos para la hora barata»:

```yaml
condition:
  - condition: template
    value_template: >
      {% set t = as_datetime(states('sensor.pvpc_bs_siguiente_mejor_precio_en')) %}
      {{ t is not none and t - now() < timedelta(minutes=30) }}
```

Hasta la v1.x eran duraciones en horas («0,5» = media hora): una plantilla con `| float < 0.5` hay que reescribirla así.

## Por suministro

| Entidad | Qué es |
|---|---|
| `factura_actual` | «Previsión de factura del periodo»: lo que se prevé pagar al cerrar el periodo en curso (en la tarjeta, «Factura periodo en curso» es lo gastado hasta hoy); atributos: gastado hasta ahora, rango, desglose |
| `factura_anterior` | Última factura cerrada: estimada, o la real con su desviación |
| `coste_hoy` | Coste de hoy |
| `precio_real` | Lo que cuesta de verdad un kWh más en esta hora, con bono e impuestos |
| `kwh_bonificables` | kWh con descuento que quedan en el periodo |
| `estado_datos` | Diagnóstico: precios, consumo, calibración, precisión, Shelly. Estados nuevos de la 2.0: *Pendiente de datos (provisional)*, cuando la fuente va con su retraso normal, y *Sin fuente de consumo* |
| `comprobacion_factura` | [Comprobación CNMC](ES-Comprobacion-CNMC) |
| `mejor_alternativa` | [Comparar tarifas](ES-Comparar-tarifas); atributo `historico` con el [histórico mensual](ES-Comparar-tarifas#histórico) (no se guarda en el historial) |
| `date.pvpc_bs_fin_periodo` | Fin del periodo de facturación (editable) |
| `button.pvpc_bs_comparar_tarifas` | Lanza la comparativa de tarifas |

## Datadis

| Entidad | Qué es |
|---|---|
| `estado_datadis` | Estado de cada cuenta: *Con datos*, *Faltan meses por descargar*, *Sin datos*, *Sin datos recientes*, *Esperando la primera consulta*, *Usuario o contraseña incorrectos* o *Datadis no responde*. Atributos: `ultimo_dia` (último día con datos), `ultima_consulta`, `proxima_consulta`, `dias_rechazados`, `meses_pendientes`, `detalle_error` y `historico` (cómo va la descarga del histórico completo). Con varias cuentas, la segunda y siguientes llevan su nombre detrás |

Cada cuenta guarda su curva en la estadística `pvpc_bonosocial:energia_datadis_<nombre>`.

Estadísticas: `pvpc_bonosocial:coste_<suministro>` ([panel de Energía](ES-Panel-de-Energia)) y `pvpc_bonosocial:facturas_<suministro>` ([evolución de facturas](ES-Facturas#evolución-de-las-facturas)).

## Servicios

| Servicio | Campos |
|---|---|
| `pvpc_bonosocial.conciliar_factura` | `suministro`, `inicio`, `fin`, `emision`, `kwh_p1`, `kwh_p2`, `kwh_p3`, `total`, `kwh_bonificados`, `comprobar` |
| `pvpc_bonosocial.leer_facturas` | `suministro`, `archivos` (ids de PDF o ZIP subidos, hasta 12). Devuelve los datos leídos sin introducir nada; lo usa **Subir factura** de la tarjeta. Solo administradores |
| `pvpc_bonosocial.enviar_resumen` | `manana`, `destino`, `dry_run` |
| `pvpc_bonosocial.comparar_tarifas` | `suministro`, `destino`, `notificacion`, `enviar` |
| `pvpc_bonosocial.enviar_comparativa` | `suministro`, `destino` |
