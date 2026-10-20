# Datadis

Opcional. Con tu usuario y contraseña de [datadis.es](https://datadis.es), se descarga cada día el consumo horario oficial del contador en la estadística `pvpc_bonosocial:energia_datadis_<nombre>`. Úsala como fuente de consumo de un [suministro](ES-Suministro) (*estadística externa*) o como referencia frente a tu medidor.

## Configurar

**Añadir cuenta de Datadis** → usuario (NIF/NIE) y contraseña → elige el suministro. Para importar el CSV que se descarga en datadis.es: rueda ⚙ de la cuenta → **Importar un CSV de datadis.es**.

## Cómo se comporta

- Se descartan los datos corruptos: días con horas repetidas, horas imposibles o idénticos a otro día.
- Datadis solo deja hacer la misma consulta **una vez cada 24 h** (si no, error 429 y un día más bloqueado). La integración consulta cada 24 h 10 min y nunca repite una consulta idéntica antes de 24 h, aunque borres y vuelvas a crear la cuenta.
- Si un rango llega vacío, lo pide **mes a mes** (algunas distribuidoras fallan el rango entero por un mes), como mucho una vez por semana.
- Los avisos de la distribuidora (`distributorError`) salen en el atributo `detalle_error` de `sensor.pvpc_bs_estado_datadis`.
- Si Datadis falla, no afecta a nada más; cuando vuelve a dar datos, se rellena hacia atrás.
- Datadis suele ir con uno o dos días de retraso: para la factura en tiempo real sigue siendo mejor un medidor.
