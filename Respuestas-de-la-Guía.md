# Respuestas de la Guía

## Descripción General

En esta sección se responden las preguntas planteadas en la guía del laboratorio, relacionadas con la configuración, verificación y funcionamiento de la red.

---

## Verificación de Direcciones IP

### Pregunta  
¿Qué comando TCP/IP debe utilizar para verificar la configuración de direcciones IP?

### Respuesta  

El comando utilizado es:

```bash
ipconfig
```

Este comando permite visualizar la dirección IP, la máscara de subred, la puerta de enlace y el servidor DNS asignados a cada dispositivo.

---

## Verificación de VLANs

### Pregunta  
¿Qué comando CISCO debe utilizar para verificar las VLANs?

### Respuesta  

El comando utilizado es:

```bash
show vlan brief
```

Este comando permite verificar las VLANs creadas y la asignación de puertos en cada switch.

---

## Verificación de Conectividad

### Pregunta  
¿Qué comandos TCP/IP debe utilizar para verificar la conectividad?

### Respuesta  

El comando principal utilizado es:

```bash
ping [dirección IP]
```

Este comando permite verificar la conectividad entre dispositivos dentro de la red.

---

### Pregunta  
¿Los PCs tienen conectividad con su puerta de enlace? ¿Por qué?

### Respuesta  

Sí, los PCs tienen conectividad con su puerta de enlace, ya que están configurados dentro de la misma red y el gateway se encuentra correctamente asignado en cada VLAN.

---

### Pregunta  
¿Existe conectividad entre PCs de diferentes VLANs? ¿Por qué?

### Respuesta  

Inicialmente no existe conectividad entre VLANs, debido a que cada VLAN representa una red lógica independiente.

Después de configurar el enrutamiento inter-VLAN mediante el router (router-on-a-stick), se habilita la comunicación entre diferentes VLANs.

---

## Verificación de STP

### Pregunta  
¿Qué comando CISCO debe utilizar para verificar STP?

### Respuesta  

El comando utilizado es:

```bash
show spanning-tree
```

---

### Pregunta  
¿Cuál switch fue asignado como puente raíz? ¿Por qué?

### Respuesta  

El switch raíz es aquel que posee el menor Bridge ID, el cual está compuesto por la prioridad y la dirección MAC.

Este switch es seleccionado automáticamente por el protocolo STP para evitar bucles en la red.

---

## Verificación de Telnet

### Pregunta  
¿Qué comando TCP/IP debe utilizar para acceder remotamente a los dispositivos?

### Respuesta  

El comando utilizado es:

```bash
telnet [dirección IP]
```

Este comando permite acceder de forma remota a switches y routers configurados.

---

## Enrutamiento

### Pregunta  
¿En qué interfaces se debe configurar el protocolo de enrutamiento?

### Respuesta  

El protocolo de enrutamiento EIGRP se configura en las interfaces del router que conectan las diferentes redes, incluyendo:

- Interfaces hacia las VLANs (subinterfaces)
- Interfaces hacia la red ISP

Esto permite el intercambio de rutas entre todas las redes.

---

## Acceso a la Página Web

### Pregunta  
¿Cómo se valida el acceso al servidor web?

### Respuesta  

El acceso se valida ingresando desde un navegador web al dominio configurado:

des.net

Si la página carga correctamente, se confirma el funcionamiento de los servicios DNS y HTTP.

---

## Servicios Adicionales

### Pregunta  
¿Se requiere algún servicio adicional?

### Respuesta  

Sí, fue necesario implementar el servicio NAT para permitir la comunicación entre la red interna y redes externas.

---

## Conclusión

Las respuestas presentadas evidencian la correcta comprensión de los conceptos abordados en el laboratorio, así como la adecuada implementación y verificación de la red.