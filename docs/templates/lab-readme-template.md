# Plantilla estándar de laboratorio

> Copia este archivo como `README.md` dentro de la carpeta del nuevo laboratorio y completa cada sección. Elimina las notas entre corchetes.

```text
nombre-del-laboratorio/
├── README.md       # Este documento
├── topology.pkt    # Archivo editable de Cisco Packet Tracer
├── configs/        # Respaldos .txt del running-config de routers y switches
└── assets/         # Capturas limpias y evidencias de consola (show / ping)
```

## Metadatos

| Campo | Valor |
| :--- | :--- |
| **Módulo** | [01-guided-playlists / 02-enterprise-scenarios / 03-specializations / 04-ccna-prep] |
| **Dificultad** | [Principiante / Intermedio / Avanzado] |
| **Estado** | [⏳ Planificado / 🚧 En progreso / 🟡 Base lista / ✅ Completado] |
| **Dominio CCNA** | [1. Network Fundamentals / 2. Network Access / ...] |

## Objetivo

[Describe en 2–4 líneas qué se busca demostrar o resolver.]

## Topología

[Explica brevemente la arquitectura: dispositivos, enlaces y rol de cada equipo. Referencia la captura en `assets/`.]

## Direccionamiento IP

| Dispositivo | Interfaz | VLAN | Dirección IP / Máscara | Gateway | Notas |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [R1] | [Gi0/0] | [—] | [192.168.x.1/24] | [—] | [N/A] |

## Plan de VLANs

| VLAN | Nombre | Red | Propósito |
| :--- | :--- | :--- | :--- |
| [10] | [DATOS] | [192.168.10.0/24] | [Usuarios] |

## Configuración clave

### [Nombre del dispositivo]

```text
! Comandos principales aplicados (resumen legible del running-config)
```

## Pruebas de conectividad y verificación

| Prueba | Comando | Resultado esperado | Estado |
| :--- | :--- | :--- | :--- |
| [Ping gateway] | `ping 192.168.x.1` | [Respuesta exitosa] | [✅ / ❌] |

## Troubleshooting

[Documenta fallos encontrados, causa raíz y solución aplicada.]

## Lecciones aprendidas / Referencias

- [Idea clave o enlace de estudio.]
```
