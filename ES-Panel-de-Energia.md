# Panel de Energía

Cada suministro escribe la estadística `pvpc_bonosocial:coste_<suministro>`: el coste real de cada hora con energía, fijos, bono social, impuestos y alquiler del contador. Al introducir una [factura real](ES-Facturas), ese periodo se reescribe con el importe real.

## Configurar

- **Automático:** acepta el aviso de **Ajustes → Reparaciones** («Usar el coste de PVPC + Bono Social en el panel de Energía»). La integración nunca lo cambia sola.
- **A mano:** **Ajustes → Paneles → Energía → Red eléctrica →** coste: estadística `pvpc_bonosocial:coste_<suministro>`.

Después abre **Energía** en la barra lateral: el coste sale en la tabla **Fuentes** para el día, la semana o el mes elegido.
