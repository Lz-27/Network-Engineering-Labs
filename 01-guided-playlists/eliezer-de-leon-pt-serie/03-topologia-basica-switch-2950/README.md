# Topología Básica LAN con Switch 2950

```text
03-topologia-basica-switch-2950/
├── README.md       # Este documento
├── topology.pkt    # Archivo editable de Cisco Packet Tracer
├── configs/        # Respaldos .txt del running-config de switches (configuración por defecto)
└── assets/         # Capturas limpias y evidencias de consola (ipconfig / ping / simulación)
```

## Metadatos

| Campo | Valor |
| :--- | :--- |
| **Módulo** | 01-guided-playlists |
| **Dificultad** | Principiante |
| **Estado** | ✅ Completado |
| **Dominio CCNA** | 1. Network Fundamentals / 2. Network Access |

## Objetivo

Diseñar y verificar una red LAN básica en Cisco Packet Tracer empleando un switch de Capa 2 (Cisco 2950-24) y tres estaciones de trabajo. Se busca comprender el concepto de topología, el funcionamiento del switch con direcciones MAC y protocolo ARP, la asignación estática de direcciones IPv4 y la validación de conectividad mediante `ping` y modo simulación.

## Topología

Arquitectura en estrella compuesta por un único switch de acceso (**Switch0**, modelo `2950-24`) ubicado en el centro y tres computadoras (**PC0**, **PC1**, **PC2**) conectadas mediante cables directos de cobre (*Copper Straight-Through*). El switch opera en la Capa 2 del modelo OSI (Enlace de Datos) conmutando tramas según direcciones MAC, sin enrutamiento de Capa 3 ni puerta de enlace al no existir un router.

- Captura de topología: `assets/topology.png` *(agregar captura limpia del espacio de trabajo)*
- Evidencia de simulación ICMP: `assets/simulation-ping.png` *(agregar captura del paso a paso en Simulation Mode)*

## Direccionamiento IP

| Dispositivo | Interfaz | VLAN | Dirección IP / Máscara | Gateway | Notas |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Switch0 | Fa0/1 – Fa0/3 | 1 | — | — | Switch 2950-24 (Capa 2, sin SVI configurada) |
| PC0 | FastEthernet0 | 1 | 192.168.1.2/24 (`255.255.255.0`) | — | Sin Gateway ni DNS (red LAN aislada) |
| PC1 | FastEthernet0 | 1 | 192.168.1.3/24 (`255.255.255.0`) | — | Sin Gateway ni DNS (red LAN aislada) |
| PC2 | FastEthernet0 | 1 | 192.168.1.4/24 (`255.255.255.0`) | — | Sin Gateway ni DNS (red LAN aislada) |

## Plan de VLANs

| VLAN | Nombre | Red | Propósito |
| :--- | :--- | :--- | :--- |
| 1 | default | 192.168.1.0/24 | VLAN nativa por defecto para conectividad básica entre PC0, PC1 y PC2 |

## Configuración clave

### Switch0 (Cisco 2950-24)

```text
! Opera con la configuración de fábrica (Plug & Play en Capa 2).
! Puertos utilizados para enlace directo con hosts:
!   FastEthernet0/1 <-> PC0 (FastEthernet0)
!   FastEthernet0/2 <-> PC1 (FastEthernet0)
!   FastEthernet0/3 <-> PC2 (FastEthernet0)
```

### Estaciones finales (PC0, PC1, PC2)

```text
! Configuración realizada vía interfaz gráfica:
! Desktop -> IP Configuration -> Static
!   PC0: IP 192.168.1.2 | Mask 255.255.255.0 | Default Gateway: (vacío)
!   PC1: IP 192.168.1.3 | Mask 255.255.255.0 | Default Gateway: (vacío)
!   PC2: IP 192.168.1.4 | Mask 255.255.255.0 | Default Gateway: (vacío)
```

## Pruebas de conectividad y verificación

| Prueba | Comando | Resultado esperado | Estado |
| :--- | :--- | :--- | :--- |
| Verificar IP inicial (sin configurar) | `ipconfig` | Direcciones en `0.0.0.0` (solo enlace físico activo) | ✅ |
| Verificar IP asignada en PC0 y PC1 | `ipconfig` | Muestra `192.168.1.2` y `192.168.1.3` con máscara `/24` | ✅ |
| Conectividad PC0 → PC1 | `ping 192.168.1.3` | 4 respuestas exitosas (0% pérdida) | ✅ |
| Conectividad PC0 → PC2 | `ping 192.168.1.4` | 4 respuestas exitosas (0% pérdida) | ✅ |
| Traza ICMP en Modo Simulación | `ping 192.168.1.2` *(desde otro host)* | 4 paquetes de ida y vuelta visibles paso a paso | ✅ |
| Validación comparativa en equipo real | `ping google.com` | 4 respuestas recibidas (~51 ms en la prueba del video) | ✅ |

## Troubleshooting

- **Enlaces en verde sin comunicación lógica:** Aunque los indicadores LED del switch cambien a verde tras la negociación física del puerto [00:07:02], los equipos no pueden intercambiar paquetes IP hasta configurar una dirección IPv4 y máscara válidas en la interfaz `FastEthernet0` (antes aparecen en `0.0.0.0`).
- **Ausencia de Default Gateway:** Es intencional en este laboratorio. Al no existir un router ni comunicación hacia redes externas, no se requiere puerta de enlace predeterminada [00:09:33].

## Lecciones aprendidas / Referencias

- **Switch Capa 2 y MAC:** Un switch tradicional opera en la capa de enlace de datos (Capa 2 del modelo OSI) y toma decisiones de reenvío basándose en direcciones MAC, no en direcciones IP [00:02:16].
- **Protocolo ARP:** Cuando el switch desconoce en qué puerto se encuentra la dirección MAC destino, envía una trama de difusión (*broadcast*) para descubrirla y actualizar su tabla MAC [00:03:33].
- **Hardware real vs. simulador:** El Cisco 2950-24 cuenta con 24 puertos frontales FastEthernet, LEDs de estado y un puerto consola en la parte trasera para administración inicial [00:04:32].
- **Video de referencia:** [3] Creación de una Topología Básica | CISCO PACKET TRACER — Eliezer De León: http://www.youtube.com/watch?v=udXLEQmbOhE
