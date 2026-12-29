# Configuración de Redes LAN y Puertas de Enlace

```text
05-configuracion-lan-y-puertas-de-enlace/
├── README.md       # Este documento
├── topology.pkt    # Archivo editable de Cisco Packet Tracer
├── configs/        # Respaldos .txt del running-config de routers y switches
└── assets/         # Capturas limpias y evidencias de consola (show / PDU)
```

## Metadatos

| Campo | Valor |
| :--- | :--- |
| **Módulo** | 01-guided-playlists |
| **Dificultad** | Principiante |
| **Estado** | 🟡 Base lista *(enlace WAN serial pendiente para el siguiente laboratorio)* |
| **Dominio CCNA** | 1. Network Fundamentals / 3. IP Connectivity |

## Objetivo

Diseñar una topología segmentada con dos redes LAN independientes (**Punto A** y **Punto B**), instalar módulos seriales **HWIC-2T** en los routers para preparar la futura conexión WAN y configurar las interfaces LAN (`GigabitEthernet0/0`) como puertas de enlace (*Default Gateway*) mediante consola local. Se valida la conectividad interna en cada sucursal mediante el envío de paquetes PDU en Packet Tracer.

## Topología

Topología distribuida que representa dos sedes o sucursales remotas (**Punto A** y **Punto B**) interconectadas físicamente por un enlace serial WAN (sin direccionamiento IP en esta fase):

- **Punto A (LAN `192.168.1.0/24`):** Router A + Switch A (`2950-24`) + 3 PCs conectadas con cables directos (*Copper Straight-Through*) en `Fa0/2`, `Fa0/3` y `Fa0/4`. El router se enlaza al puerto `Fa0/1` del switch desde `GigabitEthernet0/0`.
- **Punto B (LAN `192.168.2.0/24`):** Router B + Switch B (`2950-24`) + 3 PCs conectadas en orden a los puertos disponibles del switch. El router se enlaza al puerto `Fa0/1` del switch desde `GigabitEthernet0/0`.
- **Enlace WAN:** Ambos routers incluyen el módulo físico **HWIC-2T** y se conectan entre sí mediante cable serial en sus interfaces `Serial0/0/0`.
- **Acceso de administración:** Conexión temporal de una **Laptop** desde su puerto `RS 232` al puerto `Console` de cada router.
- Captura de topología: `assets/topology.png` *(agregar captura limpia del espacio de trabajo)*

## Direccionamiento IP

| Dispositivo | Interfaz | VLAN | Dirección IP / Máscara | Gateway | Notas |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Router A (Punto A) | Gi0/0 | 1 | 192.168.1.1/24 (`255.255.255.0`) | — | Puerta de enlace LAN A |
| Router A (Punto A) | Se0/0/0 | — | Sin configurar | — | Módulo `HWIC-2T` (próximo lab) |
| Switch A | Fa0/1 – Fa0/4 | 1 | — | — | Switch 2950-24 (Capa 2) |
| PC-A1 | FastEthernet0 | 1 | 192.168.1.2/24 (`255.255.255.0`) | 192.168.1.1 | Sin DNS configurado |
| PC-A2 | FastEthernet0 | 1 | 192.168.1.3/24 (`255.255.255.0`) | 192.168.1.1 | Sin DNS configurado |
| PC-A3 | FastEthernet0 | 1 | 192.168.1.4/24 (`255.255.255.0`) | 192.168.1.1 | Sin DNS configurado |
| Router B (Punto B) | Gi0/0 | 1 | 192.168.2.1/24 (`255.255.255.0`) | — | Puerta de enlace LAN B |
| Router B (Punto B) | Se0/0/0 | — | Sin configurar | — | Módulo `HWIC-2T` (próximo lab) |
| Switch B | Fa0/1 – Fa0/4 | 1 | — | — | Switch 2950-24 (Capa 2) |
| PC-B1 | FastEthernet0 | 1 | 192.168.2.2/24 (`255.255.255.0`) | 192.168.2.1 | Sin DNS configurado |
| PC-B2 | FastEthernet0 | 1 | 192.168.2.3/24 (`255.255.255.0`) | 192.168.2.1 | Sin DNS configurado |
| PC-B3 | FastEthernet0 | 1 | 192.168.2.4/24 (`255.255.255.0`) | 192.168.2.1 | Sin DNS configurado |

## Plan de VLANs

| VLAN | Nombre | Red | Propósito |
| :--- | :--- | :--- | :--- |
| 1 | default | 192.168.1.0/24 (Punto A) | Segmento LAN local de la sucursal A |
| 1 | default | 192.168.2.0/24 (Punto B) | Segmento LAN local de la sucursal B |

## Configuración clave

### Router A (Punto A) — vía Consola / Terminal

```text
enable
configure terminal
interface gigabitEthernet 0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
```

### Router B (Punto B) — vía Consola / Terminal

```text
enable
configure terminal
interface gigabitEthernet 0/0
 ip address 192.168.2.1 255.255.255.0
 no shutdown
```

### Switches y Estaciones finales

```text
! Switches (Switch A y Switch B):
!   Operan en Capa 2 con configuración por defecto.
!
! Estaciones finales (Desktop -> IP Configuration -> Static):
!   Punto A: IPs .1.2 a .1.4 | Máscara 255.255.255.0 | Default Gateway 192.168.1.1
!   Punto B: IPs .2.2 a .2.4 | Máscara 255.255.255.0 | Default Gateway 192.168.2.1
```

## Pruebas de conectividad y verificación

| Prueba | Método / Herramienta | Resultado esperado | Estado |
| :--- | :--- | :--- | :--- |
| Envío de PDU previo a la configuración IP | Simple PDU (Add Simple PDU) | Error: equipo sin puertos funcionales | ✅ |
| Activación física de enlaces LAN | Indicadores LED de router y switch | Transición de rojo/ámbar a verde tras `no shutdown` | ✅ |
| Conectividad Punto A (PC → Gateway) | Simple PDU hacia `192.168.1.1` | `Successful` | ✅ |
| Conectividad interna Punto A (PC → PC) | Simple PDU entre PCs de `192.168.1.0/24` | `Successful` | ✅ |
| Conectividad Punto B (PC → Gateway) | Simple PDU hacia `192.168.2.1` | `Successful` | ✅ |
| Conectividad interna Punto B (PC → PC) | Simple PDU entre PCs de `192.168.2.0/24` | `Successful` | ✅ |
| Conectividad extremo a extremo (Punto A ↔ Punto B) | Simple PDU entre redes | Sin comunicación hasta configurar WAN/enrutamiento | ⏳ |

## Troubleshooting

- **Inserción de módulos con el equipo encendido:** No es posible instalar el módulo serial `HWIC-2T` mientras el router está encendido [00:05:29]. Se debe apagar físicamente con el interruptor, insertar la tarjeta en la ranura vacía y volver a encenderlo.
- **Error de sintaxis en CLI (`ipaddress` sin espacio):** Al configurar Router B se omitió el espacio en `ip address` [00:21:47]. Se resolvió recuperando el comando previo con la flecha hacia arriba (`↑`), corrigiendo el espacio y confirmando con `Enter`.
- **Diferencia de Gateway por segmento:** Cada sucursal requiere su propia puerta de enlace (`192.168.1.1` en Punto A y `192.168.2.1` en Punto B); asignar el gateway de la otra red impediría la salida correcta hacia el router local [00:22:56].
- **Cable de consola en el equipo correcto:** Para configurar la puerta de enlace, el cable de consola debe conectarse al puerto `Console` del **router**, no del switch [00:20:26].

## Lecciones aprendidas / Referencias

- **Interfaz vs. Puerta de enlace:** Una interfaz es el puerto físico del router que envía y recibe paquetes, mientras que la puerta de enlace (*Gateway*) es la IP de esa interfaz que permite a los hosts locales acceder a otras redes [00:00:33].
- **Tres redes independientes en la topología:** Una arquitectura de dos sucursales unidas por un router a router consta en realidad de tres subredes lógicas: LAN A, LAN B y el propio enlace serial WAN entre ambos routers [00:10:35].
- **Primera IP utilizable:** Por convención práctica, se asigna la primera dirección IP utilizable de cada subred (`.1`) a la interfaz del router que actúa como puerta de enlace [00:14:31].
- **Video de referencia:** [5] Configuración de Redes LAN y Puertas de Enlace | CISCO PACKET TRACER — Eliezer De León: http://www.youtube.com/watch?v=kyYlpJ496_Q
