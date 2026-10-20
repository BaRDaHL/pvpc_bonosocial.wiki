# Resumen por Telegram

Un mensaje por la mañana con los precios de hoy y otro por la noche con los de mañana frente a hoy: gráfico de barras con emojis, horas más baratas y más caras, periodo de cada hora en los laborables, las mejores franjas de 3 horas y, si quieres, el consumo y coste del día y la factura en curso.

![Resumen por Telegram](images/telegram-summary.png)

*Ejemplo con datos inventados: el mensaje de la noche (mañana frente a hoy) con el formato por defecto, «barras de color».*

## Requisito: un bot de Telegram en Home Assistant

Para enviar a Telegram necesitas la integración **[Telegram bot](https://www.home-assistant.io/integrations/telegram_bot/)** configurada en Home Assistant: crea un bot con [@BotFather](https://t.me/BotFather), añade la integración con su token y permite tu chat. Crea una entidad de notificación por chat, que es el destino que eliges abajo. Sin ella puedes enviar igualmente a cualquier otra notificación (por ejemplo, la app del móvil).

## Configurar

**Ajustes → Dispositivos y servicios → PVPC + Bono Social → Añadir resumen por notificación**:

- **Destino**: un chat de Telegram (la entidad de notificación que crea la integración de Telegram de HA; el ID del chat no hay que escribirlo) o cualquier otra notificación (la app del móvil, por ejemplo, en texto plano). Puedes añadir varios.
- **Horas** (por defecto 07:00 y 21:05); cada mensaje se puede desactivar.
- Mejores franjas, horas por franja, consumo y factura, letra del periodo (P/L/V), color en los días de valle, **formato de la tabla** (cinco estilos) y si el de la noche incluye las horas que quedan de hoy.

## Formatos de la tabla

| Precio delante | Color en el precio | Barra de ancho fijo | Dos columnas |
|---|---|---|---|
| ![Precio delante](images/telegram-summary-price-first.png) | ![Color en el precio](images/telegram-summary-coloured-price.png) | ![Barra de ancho fijo](images/telegram-summary-fixed-bar.png) | ![Dos columnas](images/telegram-summary-two-columns.png) |

Mensaje de la mañana (precios de hoy y mejores franjas que quedan):

![Mensaje de la mañana](images/telegram-today.png)

## Probar

**Herramientas para desarrolladores → Acciones →** `pvpc_bonosocial.enviar_resumen` con `dry_run: true` devuelve el texto sin enviarlo (`manana: true` para el de la noche).
