# Configuración

## Descripción General

En esta sección se presenta la configuración realizada en los dispositivos de red, incluyendo routers, switches, VLANs, servicios y enrutamiento dinámico, con el objetivo de garantizar el correcto funcionamiento de la topología.

---

## Configuración Básica

### Router

```bash
enable
configure terminal
hostname R_SOHO
enable secret cisco123
no ip domain-lookup
service password-encryption

line vty 0 4
password cisco123
login
transport input telnet
```

### Switches
```bash
enable
configure terminal
hostname SW1
enable secret cisco123
no ip domain-lookup
service password-encryption

line vty 0 4
password cisco123
login
transport input telnet
```

### Configuración de VLANs

Se crearon las VLANs necesarias en los switches:
```bash
vlan 30
name Guest

vlan 50
name Internal

vlan 65
name Staff

vlan 99
name Admin
```

### Configuración de Puertos
* Puertos de Acceso
```bash
interface range fa0/1-10
switchport mode access
switchport access vlan 30
```

* Enlaces troncales
```bash
interface fa0/24
switchport mode trunk
```

* Enrutamiento Inter-VLAN (Router-on-a-Stick)
```bash
interface fa0/0.30
encapsulation dot1Q 30
ip address 172.19.0.1 255.255.252.0

interface fa0/0.50
encapsulation dot1Q 50
ip address 172.19.4.1 255.255.252.0

interface fa0/0.65
encapsulation dot1Q 65
ip address 172.19.8.1 255.255.255.0

interface fa0/0.99
encapsulation dot1Q 99
ip address 172.19.9.1 255.255.255.0
```

### Configuración de DHCP
El servidor DHCP fue configurado para asignar direcciones IP dinámicamente a los dispositivos finales.

En el router se utilizó DHCP Relay:
```bash
ip helper-address 172.19.8.2
```

### Configuración de NAT
```bash
access-list 1 permit 172.19.0.0 0.0.255.255

ip nat inside source list 1 interface serial0/0/0 overload
```

### Configuración de EIGRP
Se implementó el protocolo de enrutamiento dinámico EIGRP:
```bash
router eigrp 1
network 172.19.0.0
no auto-summary
```

![WhatsApp Image 2026-04-07 at 19 56 51](https://github.com/user-attachments/assets/ffbc5e45-8a4e-4d7b-98f5-aa2747422001)


### Configuración de WLC
Se configuró el controlador inalámbrico con:

Dirección IP: 172.19.9.5
* VLAN de administración: 99
* SSID configurado
* Seguridad WPA2 con clave: cisco123

### Configuración de LAP
El punto de acceso fue configurado para asociarse al WLC y proporcionar conectividad inalámbrica a los dispositivos móviles.

### Configuración de Servidores
**Servidor DHCP**
* IP estática: 172.19.8.2
* Asignación dinámica de direcciones IP
**Servidor DNS**
* Resolución de dominio: des.net
**Servidor Web**
* Servicio HTTP activo en el puerto 80
* Página accesible mediante el dominio configurado

### Guardado de configuración
```bash
copy running-config startup-config
```



