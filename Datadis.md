# Datadis

Optional. With your [datadis.es](https://datadis.es) user and password, the official hourly meter consumption is downloaded daily into the statistic `pvpc_bonosocial:energia_datadis_<name>`. It is one of a supply's [consumption sources](Supply#consumption-source): alone (**Datadis**) or together with your meter (**Both**).

## Set up

When **adding the supply** (or in **Change supply details**), choose **Datadis** or **Both** as the consumption source, then an account already added or **Add a new Datadis account**: user (NIF/NIE), password and, if you have several, the supply. The account is created when you finish. It can also be added on its own: **Add Datadis account**.

The first download brings the last 13 months. To import the CSV downloaded from datadis.es: gear icon ⚙ of the account → **Import a CSV from datadis.es**.

**Full history:** to get everything Datadis allows (up to two years back) without downloading the CSV: gear icon ⚙ of the account → **Download full history**. It runs in the background and a notification with the imported hours and discarded days appears when it finishes. Whatever was stored for those months is replaced by Datadis's data, as with the CSV. Meanwhile the `historico` attribute of `sensor.pvpc_bs_estado_datadis` shows its progress (`pendiente`, `en_curso`, `hecho`). If Datadis does not respond or asks to wait, it retries by itself later, also after a restart.

## How it behaves

- Corrupt data is discarded: days with repeated hours, impossible hours or identical to another day.
- **DST days:** hours are placed by position. If the distributor sends October's two repeated hours added up in one, they are split in half.
- **Rejected days:** requested again automatically (at most one month a day, each month once a week and up to 8 times). If they later arrive fine, they leave the `dias_rechazados` list of `sensor.pvpc_bs_estado_datadis`.
- Datadis allows the same query **once every 24 h** (otherwise HTTP 429 and one more day blocked). The integration queries every 24 h 10 min and never repeats an identical query within 24 h, even if you delete and re-create the account.
- If a range comes back empty, or fails twice in a row, it retries **month by month** (some distributors fail the whole range because of one month), at most once a week. If Datadis cuts it short, it goes on the next day with the missing ones: until then the status is *Months still to download* and the `meses_pendientes` attribute lists them.
- Distributor warnings (`distributorError`) appear in the `detalle_error` attribute of `sensor.pvpc_bs_estado_datadis`.
- If Datadis fails, nothing else is affected; when it returns data, the gap is filled backwards.
- Datadis publishes **1 to 5 days late**. Meanwhile, what is missing is estimated from your consumption over the last weeks (figures marked "≈", and `estado_datos` *Waiting for data*); with the supply's *Current bill: only what has been received* option, nothing is estimated. To stay up to date, use **Both** sources.
