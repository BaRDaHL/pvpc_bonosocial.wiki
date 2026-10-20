# Instalación

**Requisitos:** suministro 2.0TD (≤ 15 kW) con PVPC en la Península o Baleares (Canarias, Ceuta y Melilla: solo precios); Home Assistant 2025.11 o posterior. Para la factura hace falta además el consumo horario (un sensor de energía como un Shelly EM, una estadística externa o [Datadis](ES-Datadis)).

## Instalar

1. **HACS → ⋮ → Repositorios personalizados** → `https://github.com/BaRDaHL/pvpc_bonosocial`, tipo **Integración**.
2. Descarga **PVPC + Bono Social** y reinicia Home Assistant.
3. **Ajustes → Dispositivos y servicios → Añadir integración → PVPC + Bono Social.** Elige la tarifa (Península/Baleares) y, si lo tienes, tu token de ESIOS.
4. Si tienes PVPC Next, el asistente te ofrece importarlo con su historial. Haz antes una copia de seguridad ([Migración](ES-Migracion)).

Después, [añade un suministro](ES-Suministro) para tener la factura.

## Actualizar

HACS avisa de la versión nueva: **Descargar**, reinicia Home Assistant y recarga el navegador (Ctrl+F5). En la app del móvil: **Ajustes → Aplicación complementaria → Solución de problemas → Restablecer la caché del frontend**.

## Opciones de la integración

Tarifa, potencia para la *potencia disponible*, objetivo del nivel de precio, frecuencias de actualización y la **API privada de ESIOS** opcional (añade los precios de excedentes, indexado, OMIE y ajuste del gas).
