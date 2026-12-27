# 01 — WAN Branch Interconnection

Interconexión WAN de dos sucursales mediante enlace serial entre routers, con segmentación LAN en cada sede.

| Campo | Valor |
| :--- | :--- |
| **Módulo** | `02-enterprise-scenarios/` |
| **Dificultad** | Intermedio |
| **Estado** | 🟡 Base lista / Por pulir |
| **Dominio CCNA** | 3. IP Connectivity |

## Topología

- **Sucursal A:** router `1841` + switch `2960-24TT`, red LAN `192.168.50.0`.
- **Sucursal B:** router `1841` + switch `2960-24TT`, red LAN `192.168.60.0`.
- **Enlace WAN (serial):** red `192.168.70.0` entre ambos routers.

> Incorporar captura de topología en `assets/` y el archivo `topology.pkt` correspondiente.

## Direccionamiento IP

| Dispositivo | Interfaz | Dirección IP / Máscara | Red | Notas |
| :--- | :--- | :--- | :--- | :--- |
| Router A | LAN | `192.168.50.0/24` | `192.168.50.0` | Gateway de Sucursal A |
| Router B | LAN | `192.168.60.0/24` | `192.168.60.0` | Gateway de Sucursal B |
| Router A ↔ B | Serial | `192.168.70.0/24` | `192.168.70.0` | Enlace WAN punto a punto |

## Enfoque y mejoras planificadas

- [ ] Enrutamiento dinámico con **OSPF**.
- [ ] Servidor con **DHCP, Web y DNS** para las sucursales.
- [ ] **ACL extendida** para filtrar tráfico entre sedes.
- [ ] Enlace **redundante** entre sucursales.

## Pruebas de conectividad

| Prueba | Resultado esperado | Estado |
| :--- | :--- | :--- |
| Ping entre hosts de sucursales distintas | Respuesta exitosa vía OSPF | ⏳ Pendiente |
| Verificación de OSPF (`show ip ospf neighbor`) | Adyacencia `FULL` | ⏳ Pendiente |
| Filtrado con ACL extendida | Tráfico permitido/denegado según regla | ⏳ Pendiente |

## Recursos

- [Plantilla de laboratorio](../../docs/templates/lab-readme-template.md)
- [Cheatsheet de Cisco IOS CLI](../../docs/cheatsheets/cisco-ios-cli.md)
