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
### Resultado
* Las VLANs fueron creadas correctamente.
* Los puertos se encontraban asignados a las VLANs correspondientes.
