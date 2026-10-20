# Compare tariffs

Compares **what you actually paid over the last 12 months** (real bills, or estimated/calculated ones where missing) with the offers in the [official CNMC comparator](https://comparador.cnmc.gob.es/), using your postal code, your power and **your real peak/standard/off-peak consumption**.

![Comparison](images/compare-notification.png)

*Example with made-up data and supplier names. Sent to Telegram, full and short format:*

| Full | Short |
|---|---|
| ![Full](images/compare-telegram.png) | ![Short](images/compare-telegram-short.png) |

## Use

- Needs the supply's **postal code** ([Supply](Supply)).
- Button **Compare tariffs** of the supply, or service `pvpc_bonosocial.comparar_tarifas`.
- Optional: compare automatically on the 2nd of each month, send it to any notify entity (Telegram needs the [Telegram bot](Telegram-summary#requirement-a-telegram-bot-in-home-assistant) integration), only when the saving exceeds a threshold, full or short format (gear icon ⚙ → *Bill* step).
- Result: `sensor.pvpc_bs_mejor_alternativa` (yearly saving of the best offer; top 5 in the attributes) and a notification with the top 3.

## Keep in mind

- **The social bonus only exists on PVPC with a regulated supplier. Switching to the free market loses it.** The comparison shows what you paid with it, without it and the best free-market offer.
- The CNMC only lists the offers suppliers send it; missing big suppliers are named in the result.
- Less than a year of bills is extrapolated (and flagged).
- **Sent to the CNMC:** postal code, contracted power and yearly kWh per period. Nothing else.
- The comparator API is undocumented and sometimes down; the previous result is kept.
