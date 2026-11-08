# Compare tariffs

Compares **what you actually paid over the last 12 months** (real bills, or estimated/calculated ones where missing) with the offers in the [official CNMC comparator](https://comparador.cnmc.gob.es/), using your postal code, your power and **your real peak/standard/off-peak consumption**.

*From the card, with made-up data and retailers (light and dark theme):*

![Comparison in the card](images/compare-card-light.png)
![Comparison in the card](images/compare-card-dark.png)

![Comparison](images/compare-notification.png)

*Example with made-up data and supplier names. Sent to Telegram, full and short format:*

| Full | Short |
|---|---|
| ![Full](images/compare-telegram.png) | ![Short](images/compare-telegram-short.png) |

## Use

- Needs the supply's **postal code** ([Supply](Supply)).
- **Compare tariffs** button in the [card](Card) window (below the bills chart): opens a side panel with the verdict, what you pay and the top 5 offers, and sends nothing; at its foot, **Send to Telegram** (or to your target) sends the latest comparison.
- Also the supply's **Compare tariffs** button or the `pvpc_bonosocial.comparar_tarifas` service (`enviar: false` to not send it to the target). `pvpc_bonosocial.enviar_comparativa` resends the latest one without asking the CNMC again.
- Optional: compare automatically on the 2nd of each month, send it to any notify entity (Telegram needs the [Telegram bot](Telegram-summary#requirement-a-telegram-bot-in-home-assistant) integration), only when the saving exceeds a threshold, full or short format (gear icon ⚙ → *Bill* step).
- Result: `sensor.pvpc_bs_mejor_alternativa` (yearly saving of the best offer; top 5 in the attributes) and a notification with the top 3.
- **CNMC links with your data:** each offer links to its official sheet, and "See the N offers" opens the comparator list already calculated with your postal code, power and consumption (in the card and on Telegram).
- **PVPC according to the CNMC:** last year's and the CNMC forecast for next year; with the social bonus, also the approximate forecast with your bonus (the discount the bonus made on your bills).

## Keep in mind

- **The social bonus only exists on PVPC with a regulated supplier. Switching to the free market loses it.** The comparison shows what you paid with it, without it and the best free-market offer.
- The CNMC only lists the offers suppliers send it; missing big suppliers are named in the result.
- Less than a year of bills is extrapolated (and flagged).
- **Sent to the CNMC:** postal code, contracted power and yearly kWh per period. Nothing else.
- The comparator API is undocumented and sometimes down; the previous result is kept.
- Prices are the ones the CNMC publishes and may be out of date: confirm them with the retailer before signing up.
