# 🌐 Network Engineering Labs

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![CCNA Prep](https://img.shields.io/badge/Roadmap-CCNA%20200--301-049FD9?style=flat-square&logo=cisco&logoColor=white)
![Status](https://img.shields.io/badge/Estado-En%20desarrollo-2EA44F?style=flat-square)
![License](https://img.shields.io/badge/Licencia-MIT-blue?style=flat-square)
[![GitHub](https://img.shields.io/badge/GitHub-Lz--27-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Lz-27)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Luis%20Adrian%20Castillo-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/luis-adrian-castillo-alvarez-b9b38a30a/)

Repositorio central de laboratorios prácticos, casos de estudio empresariales y guías paso a paso en **Cisco Packet Tracer**. Este proyecto nace bajo la filosofía de *aprender en público* (*Learn in Public*) para documentar mi progreso en ingeniería de redes, servir como solucionario educativo de referencia y construir una base sólida rumbo a la certificación **CCNA**.

<img width="1126" height="702" alt="cisco-packet-tracer-download-free-windows1" src="https://github.com/user-attachments/assets/3a129aef-909e-442f-bfb5-56267ef348ca" />

> A futuro, este repositorio se acompañará de un **blog técnico** con los fundamentos teóricos enlazados directamente a cada laboratorio práctico.

---

## 📁 Estructura del repositorio

```text
network-engineering-labs/
├── README.md                           # Índice maestro, roadmap y progreso general
├── LICENSE                             # Licencia MIT
├── .gitignore                          # Exclusión de temporales de SO y Packet Tracer
├── docs/                               # Recursos transversales y base del futuro blog
│   ├── cheatsheets/                    # Hojas de referencia rápida (CLI Cisco IOS, subnetting)
│   ├── blog-drafts/                    # Borradores teóricos para el blog técnico
│   └── templates/                      # Plantilla estándar para documentar nuevos labs
│
├── 01-guided-playlists/                # Solucionarios documentados de series en YouTube
│   ├── eliezer-de-leon-pt-serie/       # "CISCO PACKET TRACER (LA SERIE)" — Eliezer De León
│   └── jeremys-it-lab-ccna/            # Preparado para laboratorios CCNA en inglés
│
├── 02-enterprise-scenarios/            # Casos de estudio empresariales y arquitecturas
│   ├── 01-wan-branch-interconnection/  # Interconexión WAN de dos sucursales
│   ├── 02-enterprise-multi-floor-campus/ # Red corporativa de 5 pisos con acceso inalámbrico
│   └── 03-multi-dept-redundant-core/   # Topología multi-departamento con redundancia y servicios
│
├── 03-specializations/                 # Laboratorios temáticos profundos
│   ├── iot-smart-home/                 # Domótica e IoT con Home Gateway y sensores
│   ├── servers-and-services/           # DHCP, DNS, Web, FTP, Email, Syslog, NTP
│   ├── voip-telephony/                 # Telefonía IP y VLAN de voz
│   └── security-and-firewalls/         # ACLs extendidas, Port Security, SSH, firewalls
│
└── 04-ccna-prep/                       # Prácticas alineadas a los 6 dominios del examen CCNA
    ├── 01-network-fundamentals/
    ├── 02-network-access/
    ├── 03-ip-connectivity/
    ├── 04-ip-services/
    ├── 05-security-fundamentals/
    └── 06-automation-programmability/
```

---

## 🧭 Catálogo de módulos activos

### 1. Solucionarios de cursos guiados (`01-guided-playlists/`)

| Serie | Autor / Canal | Contenido | Estado |
| :--- | :--- | :--- | :--- |
| [Cisco Packet Tracer (La Serie)](./01-guided-playlists/eliezer-de-leon-pt-serie/) | Eliezer De León (YouTube) | 20 videos (serie en actualización) | 🚧 En progreso |
| `jeremys-it-lab-ccna/` | Jeremy's IT Lab (YouTube) | Laboratorios orientados al CCNA (inglés) | ⏳ Planificado |

### 2. Escenarios empresariales (`02-enterprise-scenarios/`)

| ID | Caso de estudio | Arquitectura principal | Enfoque / Mejoras planificadas | Estado |
| :--- | :--- | :--- | :--- | :--- |
| 01 | [WAN Branch Interconnection](./02-enterprise-scenarios/01-wan-branch-interconnection/) | 2 routers `1841`, 2 switches `2960-24TT`, redes `192.168.50.0`, `192.168.60.0` y enlace serial `192.168.70.0` | OSPF, servidor DHCP/Web/DNS, ACL extendida y enlace redundante | 🟡 Base lista / Por pulir |
| 02 | [Enterprise Multi-Floor Campus](./02-enterprise-scenarios/02-enterprise-multi-floor-campus/) | Edificio financiero de 5 pisos con router `2911`, switch central `2960-24TT`, switches de acceso y APs | Segmentación VLAN + 802.1Q, Router-on-a-Stick, DHCP por VLAN, WPA2 y servidores en Piso 4 | 🟡 Base lista / Por pulir |
| 03 | [Multi-Dept Redundant Core](./02-enterprise-scenarios/03-multi-dept-redundant-core/) | Red empresarial multi-departamento con VLANs y enrutamiento dinámico redundante | Servicios DHCP, DNS, Web y validación de failover | 🟡 En documentación |

### 3. Especializaciones (`03-specializations/`)

| Módulo | Descripción | Estado |
| :--- | :--- | :--- |
| [IoT Smart Home](./03-specializations/iot-smart-home/) | Casa inteligente con `DLC100 Home Gateway0`, sensores, actuadores, cámara y control desde smartphone | 🟡 Base lista / Por pulir |
| `servers-and-services/` | Implementaciones dedicadas de servicios de red (DNS, DHCP, HTTP/HTTPS, FTP, Correo, Syslog, NTP) | ⏳ Próximamente |
| `voip-telephony/` | Escenarios de telefonía IP (CME, teléfonos Cisco, PoE, VLAN de voz) | ⏳ Próximamente |
| `security-and-firewalls/` | Hardening de dispositivos, SSH, Port Security, ACLs avanzadas y firewalls | ⏳ Próximamente |

---

## 🛠️ Estándar de documentación por laboratorio

Cada carpeta de laboratorio mantiene una estructura consistente para que sea fácil de leer, auditar y reproducir:

```text
nombre-del-laboratorio/
├── README.md       # Escenario, tabla IP/VLANs, configuración clave, pruebas y troubleshooting
├── topology.pkt    # Archivo editable de Cisco Packet Tracer
├── configs/        # Respaldos .txt del running-config de cada router y switch
└── assets/         # Capturas limpias de la topología y evidencias de consola (show / ping)
```

---

## 🚀 Cómo usar este repositorio

1. Instala **Cisco Packet Tracer** (versión compatible con archivos `.pkt` modernos).
2. Clona el repositorio:
   ```bash
   git clone https://github.com/Lz-27/Network-Engineering-Labs.git
   ```
3. Navega a la carpeta del laboratorio que quieras explorar y abre `topology.pkt`.
4. Sigue el `README.md` local para revisar la tabla de direccionamiento, los comandos aplicados y las pruebas de conectividad.

---

## 📝 Convención de commits

Este repositorio utiliza [Conventional Commits](https://www.conventionalcommits.org/):

- `feat(enterprise):` nuevos escenarios o mejoras mayores en topologías empresariales.
- `feat(playlist):` nuevos laboratorios resueltos de series guiadas.
- `feat(iot):` laboratorios y reglas de automatización IoT.
- `docs(cheatsheet):` nuevos apuntes, guías teóricas o plantillas Markdown.
- `fix(topology):` correcciones de direccionamiento, cableado o configuración en archivos `.pkt`.

---

## 🗺️ Roadmap

- [x] Diseñar arquitectura escalable del monorepo.
- [ ] Documentar y subir las versiones mejoradas de los 3 laboratorios base + topología redundante multi-departamento.
- [ ] Completar y documentar los 20 videos de *Cisco Packet Tracer (La Serie)* de Eliezer De León.
- [ ] Agregar laboratorios dedicados de servidores (DNS/DHCP/Web/FTP), seguridad y telefonía IP.
- [ ] Iniciar la ruta práctica por dominios en `04-ccna-prep/`.
- [ ] Lanzar el blog técnico paralelo conectado con los borradores en `docs/blog-drafts/`.

---

## Créditos y licencia

- **Créditos educativos:** Los ejercicios de la carpeta `01-guided-playlists/eliezer-de-leon-pt-serie/` corresponden a soluciones y documentación propia elaboradas como material de estudio a partir de la playlist *Cisco Packet Tracer (La Serie)* de **Eliezer De León** en YouTube.
- **Licencia:** Distribuido bajo la licencia [MIT](./LICENSE). Si este repositorio te resulta útil para aprender redes, puedes dejar una ⭐ o compartirlo.

---

## 👤 Autor

**Luis Adrian Castillo Alvarez**  
Estudiante de Ingeniería de Sistemas e Informática — Universidad Nacional de San Martín (UNSM), Tarapoto, Perú.

- GitHub: [@Lz-27](https://github.com/Lz-27)
- LinkedIn: [luis-adrian-castillo-alvarez](https://www.linkedin.com/in/luis-adrian-castillo-alvarez-b9b38a30a/)
