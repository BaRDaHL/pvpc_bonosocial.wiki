# Suministro

Un suministro es un contrato de luz. Activa la factura, el coste en el panel de Energía, la comparativa de tarifas y la comprobación con la CNMC.

## Añadir

**Ajustes → Dispositivos y servicios → PVPC + Bono Social → Añadir suministro**:

1. **Nombre** y potencia contratada **P1** y **P2**.
2. **Bono social**: ninguno, vulnerable, vulnerable severo o en riesgo de exclusión, y la **unidad de convivencia** (fija los kWh anuales con descuento).
3. **Fuente del consumo** (ver abajo). Según la que elijas, el medidor, la cuenta de [Datadis](ES-Datadis) (una ya añadida o una nueva, con tu usuario y contraseña) o las dos.
4. Opcional, si el medidor puede ser un Shelly: la IP de un **Shelly EM de 1.ª generación**; con su memoria interna se rellenan o corrigen las horas que falten.
5. **Fin de la última factura** (la fecha «al» de tu última factura), días hasta su emisión, alquiler del contador y kWh con descuento acumulados.
6. Opcional: **código postal**, necesario para [Comparar tarifas](ES-Comparar-tarifas) y la [Comprobación CNMC](ES-Comprobacion-CNMC), y las casillas de comparar cada mes, [completar el histórico](ES-Comparar-tarifas#histórico) y comprobar cada factura.
7. **Factura en curso**: mientras la fuente no ha publicado las últimas horas, *estimar lo pendiente* (por defecto, cifras provisionales con «≈») o *solo lo recibido* («datos hasta …»). La previsión al cierre las estima siempre.

## Fuente del consumo

| Opción | Cómo funciona |
|---|---|
| **Un medidor** | Cualquier sensor de energía acumulada (kWh o Wh, `total` o `total_increasing`): Shelly, Emporia, IoTaWatt, lector P1, pinza Zigbee, `utility_meter`… Lo más al día. |
| **Datadis** | La curva oficial del contador. Va con 1 a 5 días de retraso: lo que falta se estima hasta que llega. |
| **Las dos** | Datadis manda en las horas que ha publicado y el medidor, calibrado contra Datadis, cubre lo más reciente y los días que Datadis rechace. Si no coinciden en más de un 10 %, aviso en Reparaciones. Lo más preciso. |
| **Ninguna** | Solo con tus [facturas](ES-Facturas): la factura en curso es una previsión aproximada con la última factura real; sin coste de hoy ni kWh bonificables. |
| *Avanzado* | Una estadística externa de otra integración (`dominio:objeto`). |

Si el medidor cambia de nombre, se sigue solo. Si la fuente deja de dar datos (más de 24 h con un medidor, 7 días con Datadis o una estadística), sale un aviso en **Reparaciones** («La fuente de consumo … no da datos»; con Datadis, «Datadis no da datos …»); con un medidor o una estadística, **Reparar** deja elegir otra. El aviso se va solo cuando vuelven los datos.

## Cambiarlo después

Rueda dentada **⚙** del suministro → **Cambiar datos del suministro**. Si cambia la potencia, el bono o la unidad de convivencia, te pregunta desde qué día: los días anteriores siguen con el contrato antiguo.

**Cambiar de fuente** se hace ahí mismo, sin reinstalar: se conservan las facturas reales, el arrastre del bono y las estadísticas, y los periodos estimados se recalculan con la fuente nueva cuando tiene datos de ellos (al añadir Datadis, hacia atrás).

La fecha de fin del periodo también se puede editar en `date.pvpc_bs_fin_periodo`, por si el contador se lee otro día.
