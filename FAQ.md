# FAQ

**The card shows "Configuration error".**
Reload the browser (Ctrl+F5) or reset the frontend cache in the mobile app. If it persists, check **Settings → Dashboards → ⋮ → Resources** for `/pvpc_bonosocial/pvpc-bono-social-card.js`.

**My old `pvpc-hourly-pricing-card` cards show an error.**
Since v1.1.10 this card no longer answers to that name. Change `type: custom:pvpc-hourly-pricing-card` to `type: custom:pvpc-bono-social-card`; the old options keep working.

**The bill is a bit off.**
Enter a few [actual bills](Actual-bills): each one recalibrates the meter.

**My supplier's PDF is not read.**
Only Comercializadora Regulada, Gas & Power is supported. Type the data by hand, or help as a [volunteer](Volunteers).

**Does it work in the Canary Islands, Ceuta or Melilla, or on the free market?**
Prices, the card and the Telegram summary work in the Canary Islands (in local time) and in Ceuta and Melilla. The bill is only calculated for PVPC 2.0TD in mainland Spain and the Balearic Islands: elsewhere supplies cannot be added and existing ones show a Repairs notice. The free market is not supported.

**Datadis returns nothing.**
Often it is the distributor not publishing data. See [Datadis](Datadis); the integration keeps working with your meter.

**Is any personal data sent anywhere?**
Only if you enable the [CNMC check](CNMC-bill-check) or [tariff comparison](Compare-tariffs), and only the minimum listed there. Never the CUPS, name or address.
