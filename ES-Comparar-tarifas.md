# Comparar tarifas

Compara **lo que has pagado de verdad en los últimos 12 meses** (facturas reales o, si faltan, las estimadas o calculadas) con todas las ofertas del [comparador oficial de la CNMC](https://comparador.cnmc.gob.es/), con tu código postal, tu potencia y **tu consumo real en punta, llano y valle**.

![Comparativa en la tarjeta, tema claro](images/compare-card-v3-light.png)
![Comparativa en la tarjeta, tema oscuro](images/compare-card-v3-dark.png)

| En el móvil | Por Telegram | Por Telegram, breve | Notificación de Home Assistant |
|---|---|---|---|
| ![Móvil](images/compare-mobile-v3.png) | ![Telegram](images/compare-telegram-v2.png) | ![Telegram breve](images/compare-telegram-short-v2.png) | ![Notificación](images/compare-notification-v2.png) |

## Qué enseña

De arriba abajo:

1. La fecha de la última comparación, cuántas facturas y días ha usado y cuántas ofertas ha devuelto la CNMC.
2. El **veredicto**: ✅ *Sigue con PVPC + bono social* (o *Sigue con tu tarifa*), 💡 *Puedes ahorrar* (o *Hay una oferta más barata*, si perderías el bono) o ⚖️ *Depende de los precios*. Debajo, el [termómetro](#histórico).
3. **Lo que pagaste** en el último año y el **PVPC previsto** por la CNMC para los próximos 12 meses.
4. Las **3 ofertas más baratas**, con el importe del primer año y la diferencia con lo que pagaste («último año») y con la previsión («previsión»): «+» si te costaría más, «−» si te ahorras eso.
5. El enlace a todas las ofertas en la CNMC, lo que la CNMC calcula para el PVPC y los [avisos](#avisos).

## Uso

- Necesita el **código postal** del [suministro](ES-Suministro).
- **Desde la tarjeta:** en su ventana, botón **Comparar tarifas** (debajo de la gráfica de facturas). Abre al lado (debajo en el móvil) el veredicto, lo que pagas y las **3 mejores ofertas**, sin enviar nada. **Enviar a Telegram** (o a tu destino) manda la última comparativa.
- **Enlaces con tus datos:** cada oferta lleva a su ficha oficial en la CNMC, y «Ver las N ofertas» abre su listado ya calculado con tu código postal, tu potencia y tu consumo.
- **Dos vistas:** cada oferta se compara con lo que pagaste el **último año** y con la **previsión de la CNMC** para el PVPC de los próximos 12 meses (con tu bono, al % que regirá en esas fechas). Si las dos vistas no dicen lo mismo, el veredicto es **«⚖️ Depende de los precios»**.
- **PVPC según la CNMC:** el del último año y su previsión para el año que viene; con bono, también la previsión aproximada con tu bono.
- **Automática** (opcional, rueda ⚙ del suministro → paso *Factura*): el día 2 de cada mes, a cualquier notificación, solo si el ahorro supera un umbral, en formato completo o breve. Para Telegram hace falta la integración [Telegram bot](ES-Resumen-Telegram#requisito-un-bot-de-telegram-en-home-assistant).
- **Desde automatizaciones:** botón `button.pvpc_bs_comparar_tarifas` o servicio `pvpc_bonosocial.comparar_tarifas` (`enviar: false` para no mandarla); `pvpc_bonosocial.enviar_comparativa` reenvía la última sin volver a preguntar a la CNMC. El resultado queda en `sensor.pvpc_bs_mejor_alternativa`.

## Histórico

En la ventana de la tarjeta, botón **Histórico**: un mes por fila (hasta 18) con la mejor oferta del mes, la previsión más baja de la CNMC para el PVPC y lo pagado según la última comparativa del mes; al tocarlo, sus **3 ofertas más baratas** con su enlace. Cada comparativa actualiza el mes en curso: una oferta solo entra en el podio si mejora alguna de las guardadas. Con cada importe van los kWh anuales con los que salió, para ver si una subida es del mercado o de tu consumo.

![Histórico de comparativas](images/history-card-v3-light.png)

**Termómetro:** cuando el histórico tiene al menos 3 meses anteriores al actual, bajo el veredicto sale dónde queda la mejor oferta de hoy frente a la mejor de cada uno de esos meses, en €/kWh (así no cuenta que tu consumo haya cambiado): la más barata, la más cara o entre las dos. Por ejemplo: «La mejor oferta de hoy (0,360 €/kWh) está entre la más barata (julio de 2026, 0,341 €/kWh) y la más cara (septiembre de 2026, 0,376 €/kWh) de los últimos 4 meses». No predice nada; solo compara con lo ya visto.

**Completar el histórico a fin de mes** (rueda ⚙ del suministro → paso *Factura*, **desactivada por defecto**): si en el mes no has comparado, compara el último día a las 21:43 sin notificación ni envío, solo para rellenar el histórico. Envía a la CNMC lo mismo que la comparativa mensual y necesita el código postal.

## Avisos

Bajo el veredicto sale siempre **«👇 Antes de decidir, lee los avisos del final»**. Solo salen los que tocan, y en este orden:

1. ⚠️ Con otra comercializadora **pierdes el bono social** (si lo tienes).
2. ⚠️ **Ya no tienes bono**: las ofertas se comparan con lo que habrías pagado sin él, que es lo que pagarás desde ahora.
3. ⚠️ **Bono nuevo**: parte de lo pagado no llevaba el bono que tienes ahora, así que el ahorro de las ofertas sale mayor de lo que es.
4. 🛑 **Bono social térmico**: si cambias de comercializadora antes del 1 de enero, no tendrás el bono social a 31 de diciembre y perderás el bono social térmico que se cobra el próximo año. Sale solo si tienes bono y **de agosto a diciembre**; entonces el aviso de debajo del veredicto lo menciona.
5. ⚠️ La previsión de la CNMC es un escenario, no lo que vas a pagar.
6. ℹ️ Grandes comercializadoras que no están en el comparador.
7. ℹ️ Menos de un año de facturas (extrapolado).
8. ⚠️ Hay facturas estimadas: mete las reales para afinar.
9. ℹ️ La mejor oferta revisa sus precios cada cierto tiempo.

## A tener en cuenta

- **El bono social solo existe con el PVPC de una comercializadora de referencia. Si cambias a mercado libre, lo pierdes.** Por eso la comparativa enseña lo que pagas con bono y sin él.
- La CNMC solo incluye las ofertas que le mandan las comercializadoras; el resultado dice qué grandes faltan.
- Con menos de un año de facturas se extrapola (y se avisa).
- Los precios son los que publica la CNMC y pueden estar desfasados: confírmalos con la comercializadora antes de contratar.
- **Se envía a la CNMC:** código postal, potencias y kWh anuales por periodo. Nada más.
- La API del comparador no está documentada y a veces se cae; entonces se conserva el resultado anterior.
