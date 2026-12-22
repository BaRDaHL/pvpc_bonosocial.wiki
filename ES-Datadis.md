# Datadis

Opcional. Con tu usuario y contraseña de [datadis.es](https://datadis.es), se descarga cada día el consumo horario oficial del contador en la estadística `pvpc_bonosocial:energia_datadis_<nombre>`. Es una de las [fuentes del consumo](ES-Suministro#fuente-del-consumo) de un suministro: sola (**Datadis**) o junto a tu medidor (**Las dos**).

## Configurar

Al **añadir el suministro** (o en **Cambiar datos del suministro**), elige **Datadis** o **Las dos** como fuente del consumo y después una cuenta ya añadida o **Añadir una cuenta de Datadis nueva**: usuario (NIF/NIE), contraseña y, si tienes varios, el suministro. La cuenta se crea al terminar. También se puede añadir sola: **Añadir cuenta de Datadis**.

La primera descarga trae los últimos 13 meses. Para importar el CSV que se descarga en datadis.es: rueda ⚙ de la cuenta → **Importar un CSV de datadis.es**.

**Histórico completo:** para tener todo lo que deja Datadis (hasta dos años atrás) sin bajar el CSV: rueda ⚙ de la cuenta → **Descargar histórico completo**. Va en segundo plano y al terminar sale una notificación con las horas importadas y los días descartados. Lo ya guardado en esos meses se sustituye por lo de Datadis, igual que con el CSV. Mientras tanto, el atributo `historico` de `sensor.pvpc_bs_estado_datadis` dice cómo va (`pendiente`, `en_curso`, `hecho`). Si Datadis no responde o pide esperar, se reintenta solo más tarde, también tras un reinicio.

## Cómo se comporta

- Se descartan los datos corruptos: días con horas repetidas, horas imposibles o idénticos a otro día.
- **Días de cambio de hora:** las horas se colocan por su posición. Si la distribuidora manda sumadas en una sola las dos horas repetidas de octubre, se reparten a medias.
- **Días rechazados:** se vuelven a pedir solos (como mucho un mes al día, cada mes una vez por semana y hasta 8 veces). Si luego llegan bien, salen de la lista `dias_rechazados` de `sensor.pvpc_bs_estado_datadis`.
- Datadis solo deja hacer la misma consulta **una vez cada 24 h** (si no, error 429 y un día más bloqueado). La integración consulta cada 24 h 10 min y nunca repite una consulta idéntica antes de 24 h, aunque borres y vuelvas a crear la cuenta.
- Si un rango llega vacío, o falla dos veces seguidas, lo pide **mes a mes** (algunas distribuidoras fallan el rango entero por un mes), como mucho una vez por semana. Si Datadis lo corta a mitad, sigue al día siguiente con los que falten: hasta entonces el estado es *Faltan meses por descargar* y el atributo `meses_pendientes` dice cuáles.
- Los avisos de la distribuidora (`distributorError`) salen en el atributo `detalle_error` de `sensor.pvpc_bs_estado_datadis`.
- Si Datadis falla, no afecta a nada más; cuando vuelve a dar datos, se rellena hacia atrás.
- Datadis publica con **1 a 5 días de retraso**. Mientras, lo que falta se estima con tu consumo de las últimas semanas (cifras con «≈», y `estado_datos` en *Pendiente de datos*); con la opción *Factura en curso: solo lo recibido* del suministro, no se estima. Para tenerlo al día, usa **Las dos** fuentes.
