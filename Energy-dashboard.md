# Energy dashboard

Each supply writes the statistic `pvpc_bonosocial:coste_<supply>`: the real cost of every hour with energy, fixed charges, social bonus, taxes and meter rental. When you enter an [actual bill](Actual-bills), that period is rewritten with the real amount.

## Set up

- **Automatic:** accept the notice in **Settings → Repairs** ("Use the PVPC + Bono Social cost in the Energy dashboard"). The integration never changes it on its own.
- **Manual:** **Settings → Dashboards → Energy → Electricity grid →** cost: statistic `pvpc_bonosocial:coste_<supply>`.

Then open **Energy** in the sidebar: the cost appears in the **Sources** table for the selected day, week or month.
