# Compare tariffs

Compares **what you actually paid over the last 12 months** (real bills, or estimated/calculated ones where missing) with every offer in the [official CNMC comparator](https://comparador.cnmc.gob.es/), using your postal code, your power and **your real peak/standard/off-peak consumption**.

![Comparison in the card, light theme](images/compare-card-v3-light.png)
![Comparison in the card, dark theme](images/compare-card-v3-dark.png)

| On mobile | On Telegram | On Telegram, short | Home Assistant notification |
|---|---|---|---|
| ![Mobile](images/compare-mobile-v3.png) | ![Telegram](images/compare-telegram-v2.png) | ![Telegram short](images/compare-telegram-short-v2.png) | ![Notification](images/compare-notification-v2.png) |

## What it shows

From top to bottom:

1. The date of the latest comparison, how many bills and days it used and how many offers the CNMC returned.
2. The **verdict**: ✅ *Stay on PVPC + social bonus* (or *Keep your tariff*), 💡 *You can save* (or *There is a cheaper offer*, if you would lose the bonus) or ⚖️ *It depends on prices*. Below it, the [thermometer](#history).
3. **What you paid** over the last year and the **PVPC forecast** by the CNMC for the next 12 months.
4. The **3 cheapest offers**, with the first-year amount and the difference with what you paid ("last year") and with the forecast ("forecast"): "+" if it would cost you more, "−" if you would save that much.
5. The link to every offer at the CNMC, what the CNMC works out for PVPC and the [notes](#notes).

## Use

- Needs the [supply](Supply)'s **postal code**.
- **From the card:** in its window, the **Compare tariffs** button (below the bills chart). It opens, alongside (below on mobile), the verdict, what you pay and the **top 3 offers**, without sending anything. **Send to Telegram** (or to your target) sends the latest comparison.
- **Links with your data:** each offer links to its official CNMC sheet, and "See the N offers" opens the CNMC list already calculated with your postal code, power and consumption.
- **Two views:** each offer is compared with what you paid **last year** and with the **CNMC forecast** for PVPC over the next 12 months (with your bonus, at the rate that will apply then). When the two views disagree, the verdict is **"⚖️ It depends on prices"**.
- **PVPC according to the CNMC:** last year's and its forecast for next year; with the social bonus, also the approximate forecast with your bonus.
- **Automatic** (optional, supply gear ⚙ → *Bill* step): on the 2nd of each month, to any notify entity, only when the saving exceeds a threshold, full or short format. Telegram needs the [Telegram bot](Telegram-summary#requirement-a-telegram-bot-in-home-assistant) integration.
- **From automations:** the `button.pvpc_bs_comparar_tarifas` button or the `pvpc_bonosocial.comparar_tarifas` service (`enviar: false` to not send it); `pvpc_bonosocial.enviar_comparativa` resends the latest one without asking the CNMC again. The result is in `sensor.pvpc_bs_mejor_alternativa`.

## History

In the card window, the **History** button: one row per month (up to 18) with the month's best offer, the lowest CNMC forecast for PVPC and what you paid according to the month's last comparison; tap it for its **3 cheapest offers** with their links. Each comparison updates the current month: an offer only enters the podium if it beats one of those stored. Each amount keeps the yearly kWh it was calculated with, so you can tell whether a rise comes from the market or from your consumption.

![Comparison history](images/history-card-v3-light.png)

**Thermometer:** once the history has at least 3 months before the current one, below the verdict you see where today's best offer stands against the best one of each of those months, in €/kWh (so a change in your consumption does not count): the cheapest, the most expensive or in between. For example: "Today's best offer (€0.360/kWh) is between the cheapest (July 2026, €0.341/kWh) and the most expensive (September 2026, €0.376/kWh) of the last 4 months". It predicts nothing; it only compares with what has been seen.

**Complete the history at month end** (supply gear ⚙ → *Bill* step, **off by default**): if you have not compared during the month, it compares on the last day at 21:43 with no notification or message, just to fill the history. It sends the CNMC the same as the monthly comparison and needs the postal code.

## Notes

Below the verdict there is always **"👇 Before deciding, read the notes at the end"**. Only the ones that apply are shown, in this order:

1. ⚠️ Switching retailer **loses the social bonus** (if you have it).
2. ⚠️ **No bonus any more**: offers are compared with what you would have paid without it, which is what you will pay from now on.
3. ⚠️ **New bonus**: part of what you paid did not have the bonus you have now, so the offers' saving looks bigger than it is.
4. 🛑 **Thermal social bonus**: if you switch retailer before 1 January, you won't have the social bonus on 31 December and you'll lose the thermal social bonus paid next year. Shown only with the bonus and **from August to December**; the line below the verdict then mentions it.
5. ⚠️ The CNMC forecast is a scenario, not what you will pay.
6. ℹ️ Big retailers missing from the comparator.
7. ℹ️ Less than a year of bills (extrapolated).
8. ⚠️ Some bills are estimated: enter the real ones to fine-tune.
9. ℹ️ The best offer reviews its prices periodically.

## Keep in mind

- **The social bonus only exists on PVPC with a regulated supplier. Switching to the free market loses it.** That is why the comparison shows what you pay with and without it.
- The CNMC only lists the offers suppliers send it; missing big suppliers are named in the result.
- Less than a year of bills is extrapolated (and flagged).
- Prices are the ones the CNMC publishes and may be out of date: confirm them with the retailer before signing up.
- **Sent to the CNMC:** postal code, contracted power and yearly kWh per period. Nothing else.
- The comparator API is undocumented and sometimes down; the previous result is kept.
