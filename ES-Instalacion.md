# Instalación

**Requisitos:** suministro 2.0TD (≤ 15 kW) con PVPC en la Península o Baleares (Canarias, Ceuta y Melilla: solo precios); Home Assistant 2025.11 o posterior. Para la factura hace falta además el consumo horario (un sensor de energía como un Shelly EM, una estadística externa o [Datadis](ES-Datadis)).

## Instalar

Está en la tienda oficial de **HACS** (no hace falta añadir ningún repositorio personalizado).

1. [![Abrir en HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=BaRDaHL&repository=pvpc_bonosocial&category=integration) — o busca **PVPC + Bono Social** en HACS.
2. **Descárgala** y reinicia Home Assistant.
3. [![Añadir integración](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=pvpc_bonosocial) — o **Ajustes → Dispositivos y servicios → Añadir integración → PVPC + Bono Social.** Elige la tarifa (Península/Baleares) y, si lo tienes, tu token de ESIOS.
4. Si tienes PVPC Next, el asistente te ofrece importarlo con su historial. Haz antes una copia de seguridad ([Migración](ES-Migracion)).

Después, [añade un suministro](ES-Suministro) para tener la factura.

## Actualizar

HACS avisa de la versión nueva: **Descargar**, reinicia Home Assistant y recarga el navegador (Ctrl+F5). En la app del móvil: **Ajustes → Aplicación complementaria → Solución de problemas → Restablecer la caché del frontend**.

## Opciones de la integración

Tarifa, objetivo de «Siguiente mejor precio», frecuencia de actualización de las cuentas atrás y la **API privada de ESIOS** opcional (añade los precios de excedentes, indexado, OMIE y ajuste del gas). La potencia contratada se pide una sola vez, al añadir el suministro; de ahí sale también la *potencia disponible*.
