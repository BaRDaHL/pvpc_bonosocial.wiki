# Suministro

Un suministro es un contrato de luz. Activa la factura, el coste en el panel de Energía, la comparativa de tarifas y la comprobación con la CNMC.

## Añadir

**Ajustes → Dispositivos y servicios → PVPC + Bono Social → Añadir suministro**:

1. **Nombre** y potencia contratada **P1** y **P2**.
2. **Bono social**: ninguno, vulnerable, vulnerable severo o en riesgo de exclusión, y la **unidad de convivencia** (fija los kWh anuales con descuento).
3. **Fuente de consumo**: un sensor de energía (por ejemplo, un Shelly EM) o una estadística externa (por ejemplo, [Datadis](ES-Datadis)).
4. Opcional: la IP de un **Shelly EM de 1.ª generación**; con su memoria interna se rellenan o corrigen las horas que falten.
5. **Fin de la última factura** (la fecha «al» de tu última factura), días hasta su emisión, alquiler del contador y kWh con descuento acumulados.
6. Opcional: **código postal**, necesario para [Comparar tarifas](ES-Comparar-tarifas) y la [Comprobación CNMC](ES-Comprobacion-CNMC).

## Cambiarlo después

Rueda dentada **⚙** del suministro → **Cambiar datos del suministro**. Si cambia la potencia, el bono o la unidad de convivencia, te pregunta desde qué día: los días anteriores siguen con el contrato antiguo.

La fecha de fin del periodo también se puede editar en `date.pvpc_bs_fin_periodo`, por si el contador se lee otro día.
