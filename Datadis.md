# Datadis

Optional. With your [datadis.es](https://datadis.es) user and password, the official hourly meter consumption is downloaded daily into the statistic `pvpc_bonosocial:energia_datadis_<name>`. Use it as the consumption source of a [supply](Supply) (*external statistic*) or as a reference against your meter.

## Set up

**Add Datadis account** → user (NIF/NIE) and password → pick the supply. To import the CSV downloaded from datadis.es: gear icon ⚙ of the account → **Import a CSV from datadis.es**.

## How it behaves

- Corrupt data is discarded: days with repeated hours, impossible hours or identical to another day.
- Datadis allows the same query **once every 24 h** (otherwise HTTP 429 and one more day blocked). The integration queries every 24 h 10 min and never repeats an identical query within 24 h, even if you delete and re-create the account.
- If a range comes back empty, it retries **month by month** (some distributors fail the whole range because of one month), at most once a week.
- Distributor warnings (`distributorError`) appear in the `detalle_error` attribute of `sensor.pvpc_bs_estado_datadis`.
- If Datadis fails, nothing else is affected; when it returns data, the gap is filled backwards.
- Datadis usually lags one or two days: for the real-time bill a meter is still better.
