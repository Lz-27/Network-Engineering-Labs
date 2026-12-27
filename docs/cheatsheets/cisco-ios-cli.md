# Cheatsheet — Cisco IOS CLI

Comandos esenciales para operar routers y switches Cisco en Packet Tracer.

## Modos de configuración

| Modo | Prompt | Cómo entrar | Cómo salir |
| :--- | :--- | :--- | :--- |
| EXEC usuario | `R1>` | Inicio | `exit` |
| EXEC privilegiado | `R1#` | `enable` | `disable` |
| Configuración global | `R1(config)#` | `configure terminal` | `end` o `exit` |
| Interfaz | `R1(config-if)#` | `interface Gi0/0` | `exit` |
| Subinterfaz | `R1(config-subif)#` | `interface Gi0/0.10` | `exit` |
| Línea de consola/VTY | `R1(config-line)#` | `line console 0` / `line vty 0 4` | `exit` |
| Router OSPF | `R1(config-router)#` | `router ospf 1` | `exit` |
| Capa 2 (switch) | `SW1(config-vlan)#` | `vlan 10` | `exit` |

## Operación y diagnóstico

```text
enable
show running-config
show startup-config
show ip interface brief
show ip route
show interfaces status
show vlan brief
show interfaces trunk
show mac address-table
show spanning-tree
show ip ospf neighbor
show cdp neighbors
```

## Guardado y respaldo

```text
copy running-config startup-config
write memory
show startup-config
```

## Configuración básica de un router

```text
enable
configure terminal
hostname R1
enable secret class
service password-encryption
banner motd #Acceso restringido#
line console 0
 password cisco
 login
line vty 0 4
 password cisco
 login
exit
interface Gi0/0
 description LAN
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit
ip domain-name lab.local
crypto key generate rsa modulus 1024
username admin secret admin
ip ssh version 2
line vty 0 4
 transport input ssh
 login local
exit
```

## Configuración básica de un switch

```text
enable
configure terminal
hostname SW1
enable secret class
vlan 10
 name DATOS
exit
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation restrict
 switchport port-security mac-address sticky
exit
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk native vlan 99
exit
```

## Router-on-a-Stick (802.1Q)

```text
interface Gi0/0
 no shutdown
exit
interface Gi0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
exit
interface Gi0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
exit
```

## DHCP

```text
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp pool LAN10
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.10.2
exit
```

## Enrutamiento estático, OSPF y NAT

```text
! Estática
ip route 192.168.30.0 255.255.255.0 10.0.0.2

! OSPF
router ospf 1
 router-id 1.1.1.1
 network 192.168.10.0 0.0.0.255 area 0
 passive-interface Gi0/0
exit

! NAT con sobrecarga
access-list 1 permit 192.168.10.0 0.0.0.255
interface Gi0/1
 ip nat outside
exit
interface Gi0/0
 ip nat inside
exit
ip nat inside source list 1 interface Gi0/1 overload
```

## ACLs

```text
! ACL estándar
access-list 10 permit 192.168.10.0 0.0.0.255
interface Gi0/0
 ip access-group 10 in
exit

! ACL extendida
access-list 100 permit tcp 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255 eq 80
access-list 100 deny ip any any
interface Gi0/0
 ip access-group 100 in
exit
```

## Verificación de conectividad

```text
ping 192.168.20.1
traceroute 192.168.20.1
show ip nat translations
show access-lists
show ip dhcp binding
show ip dhcp pool
```
