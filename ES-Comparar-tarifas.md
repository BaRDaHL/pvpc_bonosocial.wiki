# Comparar tarifas

Compara **lo que has pagado de verdad en los últimos 12 meses** (facturas reales o, si faltan, las estimadas o calculadas) con las ofertas del [comparador oficial de la CNMC](https://comparador.cnmc.gob.es/), con tu código postal, tu potencia y **tu consumo real en punta, llano y valle**.

![Comparativa](images/compare-notification.png)

*Ejemplo con datos y comercializadoras inventados. Enviada a Telegram, formato completo y breve:*

| Completo | Breve |
|---|---|
| ![Completo](images/compare-telegram.png) | ![Breve](images/compare-telegram-short.png) |

## Uso

- Necesita el **código postal** del suministro ([Suministro](ES-Suministro)).
- Botón **Comparar tarifas** del suministro, o servicio `pvpc_bonosocial.comparar_tarifas`.
- Opcional: comparativa automática el día 2 de cada mes, envío a cualquier notificación (para Telegram hace falta la integración [Telegram bot](ES-Resumen-Telegram#requisito-un-bot-de-telegram-en-home-assistant)), solo si el ahorro supera un umbral, formato completo o breve (rueda ⚙ → paso *Factura*).
- Resultado: `sensor.pvpc_bs_mejor_alternativa` (ahorro anual de la mejor oferta; las 5 mejores en los atributos) y una notificación con las 3 mejores.

## A tener en cuenta

- **El bono social solo existe con el PVPC de una comercializadora de referencia. Si cambias a mercado libre, lo pierdes.** La comparativa muestra lo pagado con bono, sin él y la mejor oferta libre.
- La CNMC solo incluye las ofertas que le mandan las comercializadoras; el resultado dice qué grandes faltan.
- Con menos de un año de facturas se extrapola (y se avisa).
- **Se envía a la CNMC:** código postal, potencias y kWh anuales por periodo. Nada más.
- La API del comparador no está documentada y a veces se cae; se conserva el resultado anterior.
