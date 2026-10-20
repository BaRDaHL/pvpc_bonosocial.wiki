# Migración

Haz una **copia de seguridad** antes de migrar.

- **Desde PVPC Next:** al añadir la integración (o desde el aviso de Reparaciones) se importan su configuración y sus entidades **con su historial y sus estadísticas**, siempre con tu confirmación. Después borra la entrada vacía de PVPC Next y desinstálalo desde HACS.
- **Desde la versión 0.2 de esta integración:** automática al actualizar; se crea el primer suministro con tus datos y el antiguo «coste hoy» pasa a ser su coste.
- **Nombres nuevos:** las entidades migradas pasan a `sensor.pvpc_bs_*` conservando historial y estadísticas (por ejemplo, `sensor.esios_pvpc` → `sensor.pvpc_bs_precio`). El panel de Energía se actualiza solo; un aviso lista los cambios para que actualices scripts, automatizaciones y paneles.
