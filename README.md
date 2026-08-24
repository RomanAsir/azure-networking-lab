# Azure Networking Lab

Proyecto educativo de implementación de redes virtuales en Microsoft Azure mediante plantillas ARM.

## Objetivos

- Crear una red virtual con subredes.
- Implementar una red virtual mediante una plantilla JSON.
- Configurar rangos de direcciones IPv4.
- Practicar la automatización de recursos en Azure.
- Configurar grupos de seguridad de red y resolución DNS.

## Recursos implementados

- `ManufacturingVnet`
- `SensorSubnet1`
- `SensorSubnet2`

## Direccionamiento IP

| Recurso | Rango |
|---|---|
| ManufacturingVnet | `10.30.0.0/16` |
| SensorSubnet1 | `10.30.20.0/24` |
| SensorSubnet2 | `10.30.21.0/24` |

## Archivos

- [`template.json`](./template.json): plantilla ARM para implementar la red virtual.
- [`parameters.json`](./parameters.json): parámetros de implementación.

## Tecnologías

- Microsoft Azure
- Azure Virtual Network
- ARM Templates
- JSON
- Network Security Groups
- Azure DNS

## Validación

La plantilla fue utilizada para implementar una red virtual en Azure y configurar sus subredes.

También se verificó la resolución de un registro DNS mediante `nslookup`.

## Nota de seguridad

Este repositorio contiene material educativo y valores de ejemplo. No incluye credenciales, secretos ni identificadores de suscripción.
