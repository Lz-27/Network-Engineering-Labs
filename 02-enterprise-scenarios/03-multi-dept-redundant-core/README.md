# 03 — Multi-Dept Redundant Core

Red empresarial multi-departamento con VLANs, enrutamiento dinámico redundante y servicios de red centralizados.

| Campo | Valor |
| :--- | :--- |
| **Módulo** | `02-enterprise-scenarios/` |
| **Dificultad** | Avanzado |
| **Estado** | 🟡 En documentación |
| **Dominio CCNA** | 3. IP Connectivity / 5. Security Fundamentals |

## Topología

Topología multi-departamento con núcleo redundante, segmentación por VLANs y enrutamiento dinámico con mecanismos de failover.

> Incorporar diagrama de topología en `assets/` y el archivo `topology.pkt` cuando la documentación esté completa.

## Enfoque y mejoras planificadas

- [ ] Segmentación multi-departamento mediante **VLANs**.
- [ ] Enrutamiento dinámico **redundante** en el núcleo.
- [ ] Servicios de **DHCP, DNS y Web**.
- [ ] Validación de **failover** ante caída de un enlace/router.

## Plan de VLANs

| VLAN | Departamento | Red | Gateway |
| :---: | :--- | :--- | :--- |
| _Pendiente_ | — | — | — |

## Pruebas de conectividad

| Prueba | Resultado esperado | Estado |
| :--- | :--- | :--- |
| Conectividad entre departamentos | Respuesta según políticas | ⏳ Pendiente |
| Failover de enrutamiento | Convergencia sin pérdida permanente | ⏳ Pendiente |
| Resolución DNS y acceso Web | Servicios operativos | ⏳ Pendiente |

## Recursos

- [Plantilla de laboratorio](../../docs/templates/lab-readme-template.md)
- [Cheatsheet de Cisco IOS CLI](../../docs/cheatsheets/cisco-ios-cli.md)
