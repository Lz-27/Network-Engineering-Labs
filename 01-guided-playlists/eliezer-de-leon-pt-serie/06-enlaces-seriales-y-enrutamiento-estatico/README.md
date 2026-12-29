# Configuración de Enlaces Seriales y Enrutamiento Estático

```text
06-enlaces-seriales-y-enrutamiento-estatico/
├── README.md       # Este documento
├── topology.pkt    # Archivo editable de Cisco Packet Tracer
├── configs/        # Respaldos .txt del running-config de routers y switches
└── assets/         # Capturas limpias y evidencias de consola (show ip route / PDU)
```

## Metadatos

| Campo | Valor |
| :--- | :--- |
| **Módulo** | 01-guided-playlists |
| **Dificultad** | Principiante / Intermedio |
| **Estado** | ✅ Completado |
| **Dominio CCNA** | 1. Network Fundamentals / 3. IP Connectivity |

## Objetivo

Configurar el enlace serial WAN (`Serial0/0/0`) entre dos routers mediante una subred punto a punto `/30`, analizar la tabla de enrutamiento con `show ip route` y agregar rutas estáticas (`ip route`) para lograr conectividad extremo a extremo entre dos redes LAN remotas. Además, se introduce el concepto de redundancia de red ante posibles caídas del enlace principal.

## Topología

Continuación de la arquitectura de dos sucursales remotas (**Punto A** y **Punto B**):

- **Punto A (LAN `192.168.1.0/24`):** Router A + Switch A (`2950-24`) + 3 PCs conectadas en la red local con gateway `192.168.1.1`.
- **Punto B (LAN `192.168.2.0/24`):** Router B + Switch B (`2950-24`) + 3 PCs conectadas en la red local con gateway `192.168.2.1`.
- **Enlace WAN Serial (`10.0.0.0/30`):** Conexión directa entre Router A (`Se0/0/0`) y Router B (`Se0/0/0`) usando los módulos **HWIC-2T** instalados previamente.
- **Acceso de administración:** Laptop conectada vía cable de consola al puerto `Console` de cada router.
- Captura de topología: `assets/topology.png` *(agregar captura limpia del espacio de trabajo)*

## Direccionamiento IP

| Dispositivo | Interfaz | VLAN | Dirección IP / Máscara | Gateway | Notas |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Router A (Punto A) | Gi0/0 | 1 | 192.168.1.1/24 (`255.255.255.0`) | — | Puerta de enlace LAN A |
| Router A (Punto A) | Se0/0/0 | — | 10.0.0.1/30 (`255.255.255.252`) | — | Extremo A del enlace WAN serial |
| PCs Punto A | FastEthernet0 | 1 | 192.168.1.2 – .4 /24 | 192.168.1.1 | Configuradas en el lab anterior |
| Router B (Punto B) | Gi0/0 | 1 | 192.168.2.1/24 (`255.255.255.0`) | — | Puerta de enlace LAN B |
| Router B (Punto B) | Se0/0/0 | — | 10.0.0.2/30 (`255.255.255.252`) | — | Extremo B del enlace WAN serial |
| PCs Punto B | FastEthernet0 | 1 | 192.168.2.2 – .4 /24 | 192.168.2.1 | Configuradas en el lab anterior |

## Plan de VLANs

| VLAN | Nombre | Red | Propósito |
| :--- | :--- | :--- | :--- |
| 1 | default | 192.168.1.0/24 (Punto A) | Segmento LAN local de la sucursal A |
| 1 | default | 192.168.2.0/24 (Punto B) | Segmento LAN local de la sucursal B |

*(El enlace serial `10.0.0.0/30` es un enlace punto a punto de Capa 3 y no pertenece a ninguna VLAN.)*

## Configuración clave

### Router A (Punto A) — Interfaz Serial y Ruta Estática

```text
enable
configure terminal
interface serial 0/0/0
 ip address 10.0.0.1 255.255.255.252
 no shutdown
exit
! Ruta estática hacia la LAN B vía el siguiente salto (Router B)
ip route 192.168.2.0 255.255.255.0 10.0.0.2
```

### Router B (Punto B) — Interfaz Serial y Ruta Estática

```text
enable
configure terminal
interface serial 0/0/0
 ip address 10.0.0.2 255.255.255.252
 no shutdown
exit
! Ruta estática hacia la LAN A vía el siguiente salto (Router A)
ip route 192.168.1.0 255.255.255.0 10.0.0.1
```

## Pruebas de conectividad y verificación

| Prueba | Comando / Herramienta | Resultado esperado | Estado |
| :--- | :--- | :--- | :--- |
| Estado del enlace serial tras `no shutdown` en ambos extremos | Indicadores LED / CLI | Transición a `up` en ambos routers | ✅ |
| Conectividad entre routers (Router A ↔ Router B) | Simple PDU | `Successful` | ✅ |
| Inspección inicial de tabla de enrutamiento | `show ip route` | Solo muestra redes directamente conectadas (`10.0.0.0/30` y `192.168.1.0/24`) | ✅ |
| Conectividad extremo a extremo previa al enrutamiento | Simple PDU (PC Punto A → PC Punto B) | Fallida (sin ruta hacia la red remota) | ✅ |
| Conectividad extremo a extremo con rutas estáticas | Simple PDU (PC Punto A ↔ PC Punto B) | `Successful` en toda la topología | ✅ |

## Troubleshooting

- **Interfaz serial permanece en `down` tras `no shutdown`:** Al habilitar `Serial0/0/0` en Router A, la interfaz reporta cambio de estado a `down` [00:04:12]. Esto es normal mientras el otro extremo (`Router B`) no tenga su interfaz configurada y activada con `no shutdown`; ambos lados deben estar arriba para que el enlace suba.
- **Routers se comunican entre sí, pero las PCs no llegan a la otra LAN:** Aunque el enlace serial responda como `Successful`, los routers solo conocen por defecto las redes directamente conectadas en sus interfaces [00:07:38]. Para resolverlo, se debe declarar explícitamente la red destino y su dirección de siguiente salto mediante `ip route` en ambos equipos.
- **Falta de redundancia:** Esta topología depende de un único enlace serial WAN; si dicho enlace falla, las sucursales quedan completamente aisladas [00:12:45]. En un laboratorio posterior se incorporarán rutas alternas y se probarán con `traceroute`.

## Lecciones aprendidas / Referencias

- **Uso de máscara `/30` (`255.255.255.252`) en enlaces punto a punto:** Permite exactamente 4 direcciones (red, broadcast y 2 IPs utilizables), evitando el desperdicio de direcciones IP en conexiones directas entre dos routers [00:03:20].
- **Tabla de enrutamiento (`show ip route`):** Es el mapa lógico que indica al router qué redes conoce y hacia qué interfaz o siguiente salto debe reenviar los paquetes [00:06:48].
- **Redundancia de red:** Consiste en disponer de rutas alternas para mantener la comunicación operativa ante la caída de un enlace principal [00:12:18].
- **Video de referencia:** [6] Configuración de Enlaces Seriales y Enrutamiento | CISCO PACKET TRACER — Eliezer De León: http://www.youtube.com/watch?v=YefDbgURSEo
