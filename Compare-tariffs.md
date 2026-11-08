# Compare tariffs

Compares **what you actually paid over the last 12 months** (real bills, or estimated/calculated ones where missing) with every offer in the [official CNMC comparator](https://comparador.cnmc.gob.es/), using your postal code, your power and **your real peak/standard/off-peak consumption**.

![Comparison in the card, light theme](images/compare-card-v3-light.png)
![Comparison in the card, dark theme](images/compare-card-v3-dark.png)

| On mobile | On Telegram | On Telegram, short | Home Assistant notification |
|---|---|---|---|
| ![Mobile](images/compare-mobile-v3.png) | ![Telegram](images/compare-telegram-v2.png) | ![Telegram short](images/compare-telegram-short-v2.png) | ![Notification](images/compare-notification-v2.png) |

## Use

- Needs the [supply](Supply)'s **postal code**.
- **From the card:** in its window, the **Compare tariffs** button (below the bills chart). It opens, alongside (below on mobile), the verdict, what you pay and the **top 4 offers**, without sending anything. **Send to Telegram** (or to your target) sends the latest comparison.
- **Links with your data:** each offer links to its official CNMC sheet, and "See the N offers" opens the CNMC list already calculated with your postal code, power and consumption.
- **PVPC according to the CNMC:** last year's and its forecast for next year; with the social bonus, also the approximate forecast with your bonus (the discount the bonus made on your bills).
- **Automatic** (optional, supply gear ⚙ → *Bill* step): on the 2nd of each month, to any notify entity, only when the saving exceeds a threshold, full or short format. Telegram needs the [Telegram bot](Telegram-summary#requirement-a-telegram-bot-in-home-assistant) integration.
- **From automations:** the `button.pvpc_bs_comparar_tarifas` button or the `pvpc_bonosocial.comparar_tarifas` service (`enviar: false` to not send it); `pvpc_bonosocial.enviar_comparativa` resends the latest one without asking the CNMC again. The result is in `sensor.pvpc_bs_mejor_alternativa`.

## Keep in mind

- **The social bonus only exists on PVPC with a regulated supplier. Switching to the free market loses it.** That is why the comparison shows what you pay with and without it.
- The CNMC only lists the offers suppliers send it; missing big suppliers are named in the result.
- Less than a year of bills is extrapolated (and flagged).
- Prices are the ones the CNMC publishes and may be out of date: confirm them with the retailer before signing up.
- **Sent to the CNMC:** postal code, contracted power and yearly kWh per period. Nothing else.
- The comparator API is undocumented and sometimes down; the previous result is kept.
