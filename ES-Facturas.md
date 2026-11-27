# Facturas reales

Al introducir la factura real se fija la fecha de lectura, se recalibra el medidor (nunca mide igual que el contador), se corrige el saldo del bono social y se reescribe el coste de ese periodo en el panel de Energía. Cada factura afina la previsión.

## Introducir una factura

**Desde la tarjeta** (lo más cómodo): pulsa el icono y, en la ventana, **Subir factura**.

1. **Elegir PDF o ZIP**: uno o varios PDF, o un ZIP (como mucho 12 archivos).
2. Cada factura sale con lo leído: periodo, emisión, total, kWh de P1/P2/P3 y kWh bonificados. Revísalo tal como viene en la factura y corrige lo que haga falta; **Quitar** descarta una. Las que no se han podido leer salen al final, en «Se quedan fuera».
3. **Guardar**: entran todas de una vez.

Sin PDF, **Añadir a mano** abre una factura en blanco. Hace falta un usuario administrador.

![Subir factura desde la tarjeta](images/upload-bill-v3-light.png)

**Desde la configuración:**

1. Rueda dentada **⚙** del suministro → **Introducir factura real**.
2. Sube el **PDF**: se leen solos el periodo, la emisión, los kWh de P1/P2/P3, el total y los kWh bonificados.
3. Revisa y confirma. Después, **Añadir otra factura** o **Terminar**.

**Varias de una vez:** mete los PDF en un **ZIP** y súbelo. Sale la lista (periodo e importe de cada una, y las que no se han podido leer) y entran todas con un clic. Como mucho 12 PDF por ZIP (un año de facturas) y 4 MiB por PDF.

**¿Sin PDF?** Deja el archivo vacío y escribe los datos.

- Una factura que se solapa con otra (una rectificativa, por ejemplo) la sustituye. Un abono pide la factura que lo sustituye.
- El PDF se lee en tu Home Assistant y se borra al terminar.
- Si la factura trae la devolución del **depósito de garantía**, el lector la descuenta del total: no es luz.
- Desde automatizaciones: servicio `pvpc_bonosocial.conciliar_factura` (y `pvpc_bonosocial.leer_facturas` para leer PDF sin introducirlos).

> ⚠️ La lectura automática del PDF solo funciona con la **Comercializadora Regulada, Gas & Power (Naturgy)**. Con otras, escribe los datos a mano o mira [Voluntarios](ES-Voluntarios).

## Evolución de las facturas

Cada periodo cerrado se guarda en la estadística `pvpc_bonosocial:facturas_<suministro>`. Los periodos anteriores a la primera factura conocida se **calculan con el consumo guardado** (hasta 12 periodos atrás) y salen en la [tarjeta](ES-Tarjeta) solo con el borde hasta que metas la real. Las calculadas no cuentan para la calibración ni para el arrastre del bono.

Un periodo cerrado al que le faltan horas de consumo (el medidor es más nuevo que la factura, o Datadis no ha publicado) tampoco deja saldo de bono para los siguientes: lo que no se midió no es que no se gastara. En cuanto llega el consumo, o metes la factura real, el saldo se corrige solo. Y una factura real que no cuadra con el medidor (contador ÷ medidor fuera de 0,8–1,2) no calibra, y sale un aviso en **Reparaciones** hasta que la corrijas; las demás facturas siguen calibrando.
