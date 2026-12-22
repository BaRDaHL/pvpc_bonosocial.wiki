# Instalación

## Requisitos

- **Home Assistant 2025.11** o posterior. Con eso ya tienes **los precios del PVPC**, tengas la tarifa que tengas.
- **Para la factura** (opcional):
  - suministro **2.0TD** (hasta 15 kW) con **PVPC**, en la Península o Baleares (en Canarias, Ceuta y Melilla solo hay precios);
  - una **fuente de consumo horario** (recomendada): un medidor de energía, [Datadis](ES-Datadis) o los dos. Sin ella, solo con tus facturas, la previsión es aproximada ([Suministro](ES-Suministro#fuente-del-consumo)).

## Instalar

Está en el **Marketplace** de Home Assistant, que hasta la 2026.11 se llamaba HACS (no hace falta añadir ningún repositorio personalizado).

1. [![Abrir en el Marketplace](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=BaRDaHL&repository=pvpc_bonosocial&category=integration) (o busca **PVPC + Bono Social** en el Marketplace).
2. **Descárgala** y reinicia Home Assistant.
3. [![Añadir integración](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=pvpc_bonosocial) (o **Ajustes → Dispositivos y servicios → Añadir integración → PVPC + Bono Social**). Elige la tarifa (Península/Baleares) y, si lo tienes, tu token de ESIOS.
4. Si tienes PVPC Next, el asistente te ofrece importarlo con su historial. Haz antes una copia de seguridad ([Migración](ES-Migracion)).

Después, [añade un suministro](ES-Suministro) para tener la factura.

## Actualizar

El Marketplace avisa de la versión nueva: **Descargar** y reinicia Home Assistant. La tarjeta se recarga sola, porque su dirección cambia con cada versión. Si aun así ves la vieja, mira las [Preguntas frecuentes](ES-Preguntas-frecuentes). Al pasar de la 1.x a la 2.0, revisa las plantillas que usen las entidades «… en» ([Migración](ES-Migracion)).

## Opciones de la integración

Tarifa, objetivo de «Siguiente mejor precio» y la **API privada de ESIOS** opcional (añade los precios de excedentes, indexado, OMIE y ajuste del gas). La potencia contratada se pide una sola vez, al añadir el suministro; de ahí sale también la *potencia disponible*.
