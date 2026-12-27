# Documentación transversal

Recursos compartidos entre todos los laboratorios del repositorio y base del futuro blog técnico.

## Contenido

| Carpeta | Propósito |
| :--- | :--- |
| [`cheatsheets/`](./cheatsheets/) | Hojas de referencia rápida: [CLI Cisco IOS](./cheatsheets/cisco-ios-cli.md) y [Subnetting IPv4](./cheatsheets/subnetting.md). |
| [`templates/`](./templates/) | [Plantilla estándar](./templates/lab-readme-template.md) para documentar nuevos laboratorios. |
| [`blog-drafts/`](./blog-drafts/) | Borradores teóricos para el blog técnico paralelo. |

## Cómo agregar un nuevo laboratorio

1. Crea la carpeta del lab en el módulo que corresponda.
2. Copia `docs/templates/lab-readme-template.md` como `README.md` del nuevo lab y complétalo.
3. Añade `topology.pkt`, la carpeta `configs/` con respaldos `.txt` y `assets/` con capturas y evidencias.
4. Actualiza el índice maestro en el [`README.md`](../README.md) raíz.
