# IoT Smart Home

Casa inteligente simulada en Cisco Packet Tracer con **Home Gateway `DLC100`**, sensores, actuadores, cámara y control desde smartphone.

| Campo | Valor |
| :--- | :--- |
| **Módulo** | `03-specializations/` |
| **Dificultad** | Intermedio |
| **Estado** | 🟡 Base lista / Por pulir |
| **Dominio CCNA** | 6. Automation & Programmability |

## Componentes

- **Home Gateway `DLC100`** como controlador central.
- Sensores y actuadores IoT (movimiento, temperatura, luces, etc.).
- Cámara IP y control remoto desde **smartphone**.

> Incorporar captura de topología en `assets/` y el archivo `topology.pkt` correspondiente.

## Alcance y mejoras planificadas

- [ ] Segmentación de dispositivos IoT en VLAN dedicada.
- [ ] Reglas de automatización documentadas (evento → acción).
- [ ] Control remoto y verificación de acceso desde smartphone.
- [ ] Evidencias de conexión y pruebas en `assets/`.

## Pruebas

| Prueba | Resultado esperado | Estado |
| :--- | :--- | :--- |
| Registro de dispositivos en el Home Gateway | Dispositivos visibles y conectados | ⏳ Pendiente |
| Disparo de automatización por sensor | Actuador responde al evento | ⏳ Pendiente |
| Acceso desde smartphone | Control operativo dentro de la red | ⏳ Pendiente |

## Recursos

- [Plantilla de laboratorio](../../docs/templates/lab-readme-template.md)
- [Cheatsheet de Cisco IOS CLI](../../docs/cheatsheets/cisco-ios-cli.md)
