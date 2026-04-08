# Pruebas y Validación

## Descripción General

En esta sección se presentan las pruebas realizadas para verificar el correcto funcionamiento de la red, incluyendo conectividad, asignación de direcciones IP, funcionamiento de VLANs y acceso a dispositivos.

---

## Verificación de Direccionamiento IP

Para verificar que los dispositivos recibieran correctamente su dirección IP, se utilizó el siguiente comando en los equipos finales:

```bash
ipconfig
```
### Resultado
* Los dispositivos obtuvieron direcciones IP válidas.
* Se asignaron correctamente la puerta de enlace y el servidor DNS.
* Se confirmó el funcionamiento del servicio DHCP.

---

## Verificación de VLANs

Para comprobar la correcta creación y asignación de VLANs en los switches, se utilizó:

```bash
show vlan brief
```

![WhatsApp Image 2026-04-07 at 20 00 54 (1)](https://github.com/user-attachments/assets/874ba541-af62-47b1-a462-ebbf15eb8c05)



### Resultados
* Las VLANs fueron creadas correctamente.
* Los puertos se encontraban asignados a las VLANs correspondientes.

---

## Pruebas de Conectividad

Se realizaron pruebas de conectividad utilizando:
```bash
ping [dirección IP]
```

![WhatsApp Image 2026-04-07 at 19 54 07](https://github.com/user-attachments/assets/6677eb79-2d5a-444c-8bdd-79f309bb00e1)


### Resultados
* Existe conectividad entre dispositivos de la misma VLAN.
* Los dispositivos tienen conectividad con su puerta de enlace.
* Inicialmente no había conectividad entre VLANs, debido a la necesidad de enrutamiento.
* Después de configurar el enrutamiento inter-VLAN, se logró conectividad entre diferentes VLANs.

---

## Verificación del Protocolo STP


Para verificar el funcionamiento del protocolo Spanning Tree Protocol (STP), se utilizó:
```bash
show spanning-tree
```

![WhatsApp Image 2026-04-07 at 20 08 36](https://github.com/user-attachments/assets/75b3f39c-2944-4a78-8fd6-59c84255c3b2)


### Resultados
* El protocolo STP se encontraba activo.
* Se evitó la formación de bucles en la red.
* Se identificó el switch raíz (root bridge) como el dispositivo con menor Bridge ID.

---

## Verificación de Acceso Remoto (Telnet)

Se comprobó el acceso remoto a los dispositivos de red mediante:
```bash
telnet [dirección IP]
```
### Resultados
* Se logró acceder correctamente a los switches y al router.
* La autenticación se realizó mediante contraseña configurada.
* Se confirmó la correcta configuración de las líneas VTY.

![WhatsApp Image 2026-04-03 at 18 17 57](https://github.com/user-attachments/assets/c05a8d91-393a-4083-a3f5-e8fda222713b)


---

## Verificación de Servicios

### DHCP
* Los dispositivos obtuvieron direcciones IP automáticamente.
* Se confirmó el correcto funcionamiento del DHCP Relay.
### DNS
* Se resolvió correctamente el dominio configurado.
### HTTP
* Se accedió correctamente al servidor web mediante el dominio:
des.net


