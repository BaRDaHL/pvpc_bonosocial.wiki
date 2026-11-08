# Entidades y servicios

Todas empiezan por `sensor.pvpc_bs_` salvo que se indique.

## Precios

| Entidad | Qué es |
|---|---|
| `precio` | Precio actual (€/kWh); atributos `price_XXh` y `price_next_day_XXh` |
| `periodo`, `siguiente_periodo`, `siguiente_periodo_en` | Periodo de energía actual, el siguiente y cuánto falta (duración en horas, se ve como «9 h 34 min») |
| `periodo_potencia`, `siguiente_periodo_potencia`, `potencia_disponible` | Periodos de potencia y potencia disponible |
| `precio_minimo`, `precio_maximo`, `precio_medio` | Mínimo, máximo y media de hoy |
| `nivel_precio`, `siguiente_mejor_precio`, `siguiente_mejor_precio_en`, `precios_mejores` | Nivel del precio y próxima hora barata (las entidades «… en» son duraciones en horas) |
| `precio_excedentes`, `precio_indexado`, `precio_omie`, `ajuste_gas` | Con la API privada de ESIOS |

## Por suministro

| Entidad | Qué es |
|---|---|
| `factura_actual` | «Previsión de factura del periodo»: lo que se prevé pagar al cerrar el periodo en curso (en la tarjeta, «Factura periodo en curso» es lo gastado hasta hoy); atributos: gastado hasta ahora, rango, desglose |
| `factura_anterior` | Última factura cerrada: estimada, o la real con su desviación |
| `coste_hoy` | Coste de hoy |
| `precio_real` | Lo que cuesta de verdad un kWh más en esta hora, con bono e impuestos |
| `kwh_bonificables` | kWh con descuento que quedan en el periodo |
| `estado_datos` | Diagnóstico: precios, consumo, calibración, precisión, Shelly |
| `comprobacion_factura` | [Comprobación CNMC](ES-Comprobacion-CNMC) |
| `mejor_alternativa` | [Comparar tarifas](ES-Comparar-tarifas) |
| `date.pvpc_bs_fin_periodo` | Fin del periodo de facturación (editable) |
| `button.pvpc_bs_comparar_tarifas` | Lanza la comparativa de tarifas |

Estadísticas: `pvpc_bonosocial:coste_<suministro>` ([panel de Energía](ES-Panel-de-Energia)) y `pvpc_bonosocial:facturas_<suministro>` ([evolución de facturas](ES-Facturas#evolución-de-las-facturas)).

## Servicios

| Servicio | Campos |
|---|---|
| `pvpc_bonosocial.conciliar_factura` | `suministro`, `inicio`, `fin`, `emision`, `kwh_p1`, `kwh_p2`, `kwh_p3`, `total`, `kwh_bonificados` |
| `pvpc_bonosocial.enviar_resumen` | `manana`, `destino`, `dry_run` |
| `pvpc_bonosocial.comparar_tarifas` | `suministro`, `destino`, `notificacion`, `enviar` |
| `pvpc_bonosocial.enviar_comparativa` | `suministro`, `destino` |
