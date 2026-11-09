# Comparar tarifas

Compara **lo que has pagado de verdad en los últimos 12 meses** (facturas reales o, si faltan, las estimadas o calculadas) con todas las ofertas del [comparador oficial de la CNMC](https://comparador.cnmc.gob.es/), con tu código postal, tu potencia y **tu consumo real en punta, llano y valle**.

![Comparativa en la tarjeta, tema claro](images/compare-card-v3-light.png)
![Comparativa en la tarjeta, tema oscuro](images/compare-card-v3-dark.png)

| En el móvil | Por Telegram | Por Telegram, breve | Notificación de Home Assistant |
|---|---|---|---|
| ![Móvil](images/compare-mobile-v3.png) | ![Telegram](images/compare-telegram-v2.png) | ![Telegram breve](images/compare-telegram-short-v2.png) | ![Notificación](images/compare-notification-v2.png) |

## Uso

- Necesita el **código postal** del [suministro](ES-Suministro).
- **Desde la tarjeta:** en su ventana, botón **Comparar tarifas** (debajo de la gráfica de facturas). Abre al lado (debajo en el móvil) el veredicto, lo que pagas y las **3 mejores ofertas**, sin enviar nada. **Enviar a Telegram** (o a tu destino) manda la última comparativa.
- **Enlaces con tus datos:** cada oferta lleva a su ficha oficial en la CNMC, y «Ver las N ofertas» abre su listado ya calculado con tu código postal, tu potencia y tu consumo.
- **Dos vistas:** cada oferta se compara con lo que pagaste el **último año** y con la **previsión de la CNMC** para el PVPC de los próximos 12 meses (con tu bono, al % que regirá en esas fechas). Si las dos vistas no dicen lo mismo, el veredicto es **«⚖️ Depende de los precios»**.
- **PVPC según la CNMC:** el del último año y su previsión para el año que viene; con bono, también la previsión aproximada con tu bono.
- **Automática** (opcional, rueda ⚙ del suministro → paso *Factura*): el día 2 de cada mes, a cualquier notificación, solo si el ahorro supera un umbral, en formato completo o breve. Para Telegram hace falta la integración [Telegram bot](ES-Resumen-Telegram#requisito-un-bot-de-telegram-en-home-assistant).
- **Desde automatizaciones:** botón `button.pvpc_bs_comparar_tarifas` o servicio `pvpc_bonosocial.comparar_tarifas` (`enviar: false` para no mandarla); `pvpc_bonosocial.enviar_comparativa` reenvía la última sin volver a preguntar a la CNMC. El resultado queda en `sensor.pvpc_bs_mejor_alternativa`.

## Avisos

Bajo el veredicto sale siempre **«👇 Antes de decidir, lee los avisos del final»**. Los avisos van en este orden:

1. ⚠️ Con otra comercializadora pierdes el bono social (solo si lo tienes).
2. 🛑 **Bono social térmico**: si cambias de comercializadora antes del 1 de enero, no tendrás el bono social a 31 de diciembre y perderás el bono social térmico que se cobra el próximo año. Sale solo si tienes bono y **de agosto a diciembre**; entonces el aviso de debajo del veredicto lo menciona.
3. ⚠️ La previsión de la CNMC es un escenario, no lo que vas a pagar.
4. ℹ️ Grandes comercializadoras que no están en el comparador.
5. ℹ️ Menos de un año de facturas (extrapolado).
6. ℹ️ La mejor oferta revisa sus precios cada cierto tiempo.

## A tener en cuenta

- **El bono social solo existe con el PVPC de una comercializadora de referencia. Si cambias a mercado libre, lo pierdes.** Por eso la comparativa enseña lo que pagas con bono y sin él.
- La CNMC solo incluye las ofertas que le mandan las comercializadoras; el resultado dice qué grandes faltan.
- Con menos de un año de facturas se extrapola (y se avisa).
- Los precios son los que publica la CNMC y pueden estar desfasados: confírmalos con la comercializadora antes de contratar.
- **Se envía a la CNMC:** código postal, potencias y kWh anuales por periodo. Nada más.
- La API del comparador no está documentada y a veces se cae; entonces se conserva el resultado anterior.
