# Resultados y Análisis

## Descripción General

En esta sección se analizan los resultados obtenidos durante la implementación y validación de la red SOHO, evaluando el comportamiento de los servicios configurados y el flujo de datos entre los diferentes dispositivos.

---

## Esquema de Direccionamiento

El esquema de direccionamiento IPv4 diseñado permitió segmentar correctamente la red mediante VLANs, cumpliendo con los requerimientos de cantidad de hosts establecidos en la guía.

Se aplicó VLSM, asignando:

- Redes /22 para VLANs con 1022 hosts
- Redes /24 para VLANs con 254 hosts

Esto permitió una distribución eficiente de direcciones IP y un mejor aprovechamiento del espacio de direccionamiento.

---

## Funcionamiento de los Servicios de Red

### DHCP

- Los dispositivos obtuvieron direcciones IP automáticamente.
- Se configuró correctamente el DHCP Relay mediante el comando `ip helper-address`.
- Se garantizó la asignación de gateway y DNS.

---

### DNS

- Se logró la resolución correcta del dominio configurado.
- Los usuarios accedieron a los servicios mediante el nombre:

  des.net

---

### HTTP

- El servidor web respondió correctamente a solicitudes HTTP.
- Se validó el acceso desde diferentes VLANs.
- Se confirmó el uso del puerto 80 para la comunicación.

---

### NAT

- Se implementó correctamente NAT tipo PAT.
- Se permitió la comunicación entre la red privada y redes externas.

---

## Enrutamiento Dinámico (EIGRP)

Se implementó el protocolo EIGRP para el intercambio de rutas entre redes.

## Justificación del uso de EIGRP frente a OSPF

Se evaluaron los protocolos de enrutamiento EIGRP y OSPF para la implementación de la red.

Se seleccionó EIGRP debido a las siguientes razones:

- Presenta una convergencia más rápida en comparación con OSPF.
- Tiene una configuración más sencilla.
- Es más adecuado para redes de tamaño pequeño a mediano como la implementada.
- Utiliza menos recursos en comparación con OSPF.

Por otro lado, OSPF es más robusto y escalable, pero está diseñado principalmente para redes de gran tamaño donde se requiere una administración más compleja del enrutamiento.

Por estas razones, EIGRP resultó ser la mejor opción para este escenario.

---

### Análisis

- Se evidenció una rápida convergencia.
- Se optimizó la comunicación entre VLANs y redes externas.
- Se seleccionó EIGRP por su eficiencia en redes de tamaño medio.

---

## Flujo de Datos en la Red

Se utilizó el modo simulación de Cisco Packet Tracer para analizar el flujo de paquetes.

### Flujo DNS + HTTP

1. El cliente realiza una solicitud DNS para resolver el dominio `des.net`.
2. El servidor DNS responde con la dirección IP del servidor web.
3. El cliente envía una solicitud HTTP al servidor.
4. El servidor responde con la página web.

---

### Flujo de Conectividad (Ping)

1. El dispositivo envía un paquete ICMP.
2. El paquete es dirigido al gateway.
3. El router enruta el paquete hacia la red destino.
4. El dispositivo destino responde correctamente.

---

## Validación de Conectividad

Se verificó:

- Conectividad dentro de la misma VLAN
- Conectividad entre VLANs
- Conectividad con el gateway
- Acceso a servicios (DNS y HTTP)

---

## Análisis General

Los resultados obtenidos demuestran que la red implementada cumple con los objetivos planteados en la guía.

Se logró:

- Correcta segmentación de la red
- Funcionamiento adecuado de los servicios
- Comunicación eficiente entre dispositivos
- Integración de red cableada e inalámbrica

---

## Conclusión

El análisis de resultados evidencia que la red diseñada e implementada es funcional, escalable y cumple con los requerimientos técnicos del laboratorio, permitiendo la correcta comunicación entre usuarios y servicios.