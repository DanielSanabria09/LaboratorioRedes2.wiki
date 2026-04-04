# Servicios de Red

## Descripción General

En la red implementada se configuraron diversos servicios esenciales que permiten el correcto funcionamiento de la comunicación entre dispositivos, así como el acceso a recursos internos y externos.

---

## Servicio DHCP

El servicio DHCP (Dynamic Host Configuration Protocol) fue implementado para asignar direcciones IP de manera automática a los dispositivos finales.

### Características

- Asignación dinámica de direcciones IP
- Configuración automática de gateway
- Configuración automática de servidor DNS

### Justificación

Debido a la gran cantidad de dispositivos en la red (hasta 1022 hosts por VLAN), la asignación manual de direcciones IP no es eficiente. Por esta razón, se optó por el uso de DHCP.

---

## Servicio DNS

El servicio DNS (Domain Name System) permite la resolución de nombres de dominio a direcciones IP.

### Configuración

Se configuró el servidor DNS para resolver el siguiente dominio:

des.net

### Función

Permite a los usuarios acceder al servidor web utilizando un nombre de dominio en lugar de una dirección IP.

---

## Servicio HTTP

Se configuró un servidor web para ofrecer acceso a una página web a los usuarios de la red.

### Características

- Servicio HTTP activo en el puerto 80
- Página accesible desde cualquier VLAN
- Integración con el servicio DNS

### Acceso

Los usuarios pueden acceder al servidor web mediante el dominio:

des.net

---

## Servicio NAT

Se implementó NAT (Network Address Translation) en el router de borde para permitir la comunicación entre la red privada y redes externas.

### Tipo de NAT utilizado

- PAT (NAT Overload)

### Función

Permite que múltiples dispositivos de la red interna compartan una única dirección IP pública para acceder a redes externas.

---

## Servicio de Enrutamiento (EIGRP)

Se implementó el protocolo de enrutamiento dinámico EIGRP para gestionar el intercambio de rutas entre los dispositivos de red.

### Características

- Convergencia rápida
- Menor complejidad en redes medianas
- Optimización del enrutamiento

---

## Red Inalámbrica (WLAN)

Se configuró una red inalámbrica mediante el uso de un controlador WLC y un punto de acceso LAP.

### Características

- SSID configurado
- Seguridad WPA2
- Clave de acceso: cisco123

### Función

Permite la conexión de dispositivos móviles como laptops, smartphones y tablets a la red.

---

## Conclusión

Los servicios configurados permiten garantizar el correcto funcionamiento de la red, facilitando la comunicación, el acceso a recursos y la escalabilidad del sistema.