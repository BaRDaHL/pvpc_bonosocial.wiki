# Migración

Haz una **copia de seguridad** antes de migrar.

- **Desde PVPC Next:** al añadir la integración (o desde el aviso de Reparaciones) se importan su configuración y sus entidades **con su historial y sus estadísticas**, siempre con tu confirmación. Después borra la entrada vacía de PVPC Next y desinstálalo desde el Marketplace (antes HACS).
- **Desde la versión 0.2 de esta integración:** automática al actualizar; se crea el primer suministro con tus datos y el antiguo «coste hoy» pasa a ser su coste.
- **De la 1.x a la 2.0:** automática y sin tocar nada, con dos cambios que pueden afectar a tus plantillas y automatizaciones:
  - las entidades **«… en»** son ahora la **hora** a la que llega el cambio, no las horas que faltan; reescribe las comparaciones con `| float` como se explica en [Entidades y servicios](ES-Entidades-y-servicios#las-entidades--en). Desaparecen las opciones «Actualización de … en»; si tenías alguna desactivada, sigue desactivada y puedes activarla desde la entidad;
  - los atributos `price_XXh` de los sensores de precio siguen en el estado, pero ya no se guardan en el historial.

  Una cuenta de Datadis que usabas como «estadística externa» pasa sola al perfil **Datadis**, con las mismas cifras.
- **Nombres nuevos:** las entidades migradas pasan a `sensor.pvpc_bs_*` conservando historial y estadísticas (por ejemplo, `sensor.esios_pvpc` → `sensor.pvpc_bs_precio`). El panel de Energía se actualiza solo; un aviso lista los cambios para que actualices scripts, automatizaciones y paneles.
