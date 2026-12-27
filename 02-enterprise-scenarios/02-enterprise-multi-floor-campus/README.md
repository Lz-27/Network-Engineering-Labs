# 02 — Enterprise Multi-Floor Campus

Red corporativa de un edificio financiero de **5 pisos** con acceso inalámbrico, segmentación por VLAN y servicios centralizados.

| Campo | Valor |
| :--- | :--- |
| **Módulo** | `02-enterprise-scenarios/` |
| **Dificultad** | Avanzado |
| **Estado** | 🟡 Base lista / Por pulir |
| **Dominio CCNA** | 2. Network Access / 3. IP Connectivity |

## Topología

- Router `2911` como núcleo de enrutamiento.
- Switch central `2960-24TT`.
- Switches de acceso por piso y **Access Points** para cobertura inalámbrica.
- Servidores ubicados en el **Piso 4**.

> Incorporar captura de topología en `assets/` y el archivo `topology.pkt` correspondiente.

## Enfoque y mejoras planificadas

- [ ] Segmentación por **VLANs** con enlaces **802.1Q**.
- [ ] Enrutamiento **Router-on-a-Stick** en el router `2911`.
- [ ] **DHCP por VLAN** desde servidores centralizados.
- [ ] Seguridad inalámbrica **WPA2** en los APs.
- [ ] Servicios de red alojados en el Piso 4 (DHCP, DNS, Web).

## Plan de VLANs

| VLAN | Nombre | Red | Propósito |
| :---: | :--- | :--- | :--- |
| _Pendiente_ | — | — | — |

## Pruebas de conectividad

| Prueba | Resultado esperado | Estado |
| :--- | :--- | :--- |
| Asignación DHCP por VLAN | Cada VLAN recibe su rango correcto | ⏳ Pendiente |
| Conectividad inter-VLAN | Respuesta a través del router-on-a-stick | ⏳ Pendiente |
| Asociación inalámbrica WPA2 | Cliente se autentica y obtiene IP | ⏳ Pendiente |

## Recursos

- [Plantilla de laboratorio](../../docs/templates/lab-readme-template.md)
- [Cheatsheet de Cisco IOS CLI](../../docs/cheatsheets/cisco-ios-cli.md)
- [Cheatsheet de Subnetting](../../docs/cheatsheets/subnetting.md)
