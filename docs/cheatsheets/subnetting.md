# Cheatsheet — Subnetting IPv4

Referencia rápida para calcular subredes, máscaras y rangos de hosts.

## Clases y rangos privados

| Clase | Rango público | Máscara por defecto | Red privada RFC 1918 |
| :--- | :--- | :--- | :--- |
| A | `1.0.0.0 – 126.255.255.255` | `/8` — `255.0.0.0` | `10.0.0.0/8` |
| B | `128.0.0.0 – 191.255.255.255` | `/16` — `255.255.0.0` | `172.16.0.0/12` |
| C | `192.0.0.0 – 223.255.255.255` | `/24` — `255.255.255.0` | `192.168.0.0/16` |

- Loopback: `127.0.0.0/8`
- APIPA: `169.254.0.0/16`

## Tabla de prefijos

| Prefijo | Máscara | Bloques | Hosts útiles |
| :--- | :--- | :--- | :--- |
| `/24` | `255.255.255.0` | 1 | 254 |
| `/25` | `255.255.255.128` | 2 | 126 |
| `/26` | `255.255.255.192` | 4 | 62 |
| `/27` | `255.255.255.224` | 8 | 30 |
| `/28` | `255.255.255.240` | 16 | 14 |
| `/29` | `255.255.255.248` | 32 | 6 |
| `/30` | `255.255.255.252` | 64 | 2 |
| `/31` | `255.255.255.254` | 128 | 2 (enlace punto a punto RFC 3021) |

## Fórmulas

- **Hosts útiles:** `2^(32 - prefijo) - 2`
- **Subredes:** `2^(prefijo - prefijo_original)`
- **Tamaño de bloque:** `256 - octeto_de_la_máscara`
- **Dirección de red:** IP AND máscara
- **Broadcast:** red + tamaño de bloque - 1
- **Primer host:** dirección de red + 1
- **Último host:** broadcast - 1

## Ejemplo: `192.168.10.0/26`

| Concepto | Valor |
| :--- | :--- |
| Máscara | `255.255.255.192` |
| Tamaño de bloque | `64` |
| Red | `192.168.10.0` |
| Primer host | `192.168.10.1` |
| Último host | `192.168.10.62` |
| Broadcast | `192.168.10.63` |
| Siguiente subred | `192.168.10.64` |

Subredes: `.0/26`, `.64/26`, `.128/26`, `.192/26`.

## VLSM — asignar de mayor a menor demanda

1. Ordena las necesidades de hosts de mayor a menor.
2. Elige el prefijo más pequeño que cubra cada necesidad (`/27` → 30 hosts, `/28` → 14, `/29` → 6, `/30` → 2).
3. Asigna bloques contiguos alineados al tamaño de bloque.
4. Reserva espacio para crecimiento y enlaces punto a punto (`/30`).

## Resumen de ruta (route summarization)

- Convierte las redes a binario y busca el prefijo común más largo.
- Ejemplo: `192.168.0.0/24` y `192.168.1.0/24` → `192.168.0.0/23`.

## IPv6 básico

| Prefijo | Uso |
| :--- | :--- |
| `/64` | Subred estándar para LAN |
| `/127` | Enlace punto a punto (RFC 6164) |
| `/128` | Dirección única (host / loopback) |
| `FE80::/10` | Enlace local |
| `2000::/3` | Unicast global |
| `FF00::/8` | Multicast |
