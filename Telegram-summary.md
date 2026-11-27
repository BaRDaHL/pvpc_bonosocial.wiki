# Telegram summary

A morning message with today's prices and an evening one with tomorrow's compared with today: emoji bar chart, cheapest and dearest hours, the period of each hour on working days, the best 3-hour slots and, optionally, today's consumption and cost and the current bill.

![Telegram summary](images/telegram-summary.png)

## Requirement: a Telegram bot in Home Assistant

To send to Telegram you need the **[Telegram bot](https://www.home-assistant.io/integrations/telegram_bot/)** integration set up in Home Assistant: create a bot with [@BotFather](https://t.me/BotFather), add the integration with its token and allow your chat. It creates a notify entity per chat, which is the destination you pick below. Without it you can still send to any other notify entity (e.g. the mobile app).

## Set up

**Settings → Devices & services → PVPC + Bono Social → Add price summary notification**:

- **Destination**: a Telegram chat (the notify entity created by HA's Telegram integration; no chat ID to type) or any other notify entity (e.g. the mobile app, plain text). Add as many as you like.
- **Times** of each message; each one can be turned off.
- Best slots, hours per slot, consumption and bill, period letters (P/L/V), colours on off-peak days, **table format** (five styles) and whether the evening message keeps today's remaining hours.

**Defaults:** both messages on, at 07:00 and 21:05; 4 slots in the morning and 3 in the evening, 3 hours each; with today's consumption and without the bill; with the period letter; "colour bars" format; and in the evening, also today's remaining hours.

With [Datadis](Datadis) as the only source, today's consumption arrives late, and the evening message says so: "≈… kWh (estimated; data until …)" if the pending hours were estimated, "Used until 14:00" if only what was received counts, or "no data yet". The current bill shows "≈ … provisional" while hours are missing.

## Table formats

| Price first | Colour on the price | Fixed-width bar | Two columns |
|---|---|---|---|
| ![Price first](images/telegram-summary-price-first.png) | ![Colour on the price](images/telegram-summary-coloured-price.png) | ![Fixed-width bar](images/telegram-summary-fixed-bar.png) | ![Two columns](images/telegram-summary-two-columns.png) |

Morning message (today's prices, best slots left):

![Morning message](images/telegram-today-v2.png)

## Test

**Developer tools → Actions →** `pvpc_bonosocial.enviar_resumen` with `dry_run: true` returns the text without sending it (`manana: true` for the evening one).
