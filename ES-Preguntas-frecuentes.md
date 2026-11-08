# Preguntas frecuentes

**¿La puedo usar solo para los precios?**
Sí, con cualquier tarifa: basta con Home Assistant 2025.11 o posterior. El suministro, la factura y lo demás son opcionales.

**La tarjeta sale «Error de configuración» o sigue la versión vieja.**
Desde la v1.2.3 se recarga sola al actualizar. Si no, recarga el navegador (Ctrl+F5) o, en la app del móvil, **Ajustes → Aplicación complementaria → Solución de problemas → Restablecer la caché del frontend**. Si sigue, comprueba en **Ajustes → Paneles → ⋮ → Recursos** que está `/pvpc_bonosocial/pvpc-bono-social-card.js`.

**Mis tarjetas `pvpc-hourly-pricing-card` dan error.**
Desde la v1.1.10 esta tarjeta ya no responde a ese nombre. Cambia `type: custom:pvpc-hourly-pricing-card` por `type: custom:pvpc-bono-social-card`; las opciones antiguas siguen valiendo.

**La factura no cuadra del todo.**
Introduce algunas [facturas reales](ES-Facturas): cada una recalibra el medidor.

**No me lee el PDF de mi comercializadora.**
Solo está soportada la Comercializadora Regulada, Gas & Power. Escribe los datos a mano o ayuda como [voluntario](ES-Voluntarios).

**¿Funciona en Canarias, Ceuta o Melilla, o en mercado libre?**
Los precios, la tarjeta y el resumen por Telegram funcionan en Canarias (con la hora canaria) y en Ceuta y Melilla. La factura solo se calcula con PVPC 2.0TD en la Península y Baleares: en el resto no se pueden añadir suministros y los que hubiera muestran un aviso en Reparaciones. El mercado libre no está soportado.

**Datadis no devuelve nada.**
Muchas veces es la distribuidora, que no publica los datos. Mira [Datadis](ES-Datadis); la integración sigue funcionando con tu medidor.

**¿Se envía algún dato personal?**
Solo si activas la [comprobación CNMC](ES-Comprobacion-CNMC) o [comparar tarifas](ES-Comparar-tarifas), y solo lo mínimo que se indica ahí. Nunca el CUPS, el nombre ni la dirección.
