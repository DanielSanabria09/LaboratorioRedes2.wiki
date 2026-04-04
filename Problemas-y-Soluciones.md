# Problemas y Soluciones

## Descripción General

Durante el desarrollo del laboratorio se presentaron diversos inconvenientes técnicos que requirieron análisis, validación y ajustes en la configuración de la red. A continuación, se describen los problemas más relevantes y sus respectivas soluciones.

---

## Problema 1: Integración entre WLC y LAP

### Descripción

El punto de acceso (LAP) no lograba asociarse de manera estable con el controlador inalámbrico (WLC), a pesar de estar correctamente conectado a nivel físico.

### Causas

- Inconsistencias en el direccionamiento IP del WLC  
- Configuración incorrecta del controlador primario en el LAP  
- Problemas en la VLAN de administración  
- Limitaciones propias de Cisco Packet Tracer  

### Solución

- Verificación del direccionamiento IP del WLC  
- Configuración del controlador primario en el LAP  
- Validación de conectividad en la VLAN de administración  
- Realización de múltiples pruebas de asociación  

### Análisis

Este fue el problema más complejo del laboratorio, ya que no solo dependía de la configuración, sino también de las limitaciones del simulador.

---

## Problema 2: Asignación incorrecta de VLANs

### Descripción

Algunos dispositivos quedaron asignados a la VLAN 1 por defecto, lo que generó fallas de conectividad y problemas en la asignación de direcciones IP.

### Causas

- Puertos mal configurados en los switches  
- VLANs no asignadas correctamente  

### Solución

Se verificó la configuración mediante:

```bash
show vlan brief
```

Posteriormente, se reasignaron correctamente las VLANs a los puertos correspondientes y se validaron los enlaces troncales.

### Resultado

Se logró una correcta segmentación de la red y recuperación de la conectividad.

---

## Problema 3: Fallo en el servicio DHCP

### Descripción

Los dispositivos en distintas VLANs no recibían direcciones IP automáticamente.

### Causa

Falta de configuración del mecanismo de DHCP Relay en el router.

### Solución

Se configuró el siguiente comando en las subinterfaces del router:

```bash
ip helper-address 172.19.8.2
```

### Resultado

Los dispositivos comenzaron a recibir dirección IP, gateway y DNS correctamente.

---

## Problema 4: Acceso Telnet no funcional

### Descripción

No era posible acceder remotamente a los switches a pesar de existir conectividad IP.

### Causa

Configuración incompleta en las líneas VTY.

### Solución

```bash
line vty 0 4
password cisco123
login
transport input telnet
```

### Resultado

Se habilitó correctamente el acceso remoto a los dispositivos.

---

## Problema 5: Errores en pruebas de conectividad

### Descripción

Algunas pruebas de red fallaban debido a errores en la ejecución de comandos.

### Causa

Uso de direcciones IP incorrectas o incompletas.

### Solución

- Verificación de direcciones IP  
- Repetición de pruebas con parámetros correctos  

---

## Problema 6: Fallos en switches e impresoras

### Descripción

Se presentaron problemas de conectividad en algunos dispositivos, especialmente en impresoras y un switch de acceso.

### Causas

- Asignación incorrecta de VLAN  
- Problemas en la VLAN de administración  
- Fallos en la asignación DHCP  

### Solución

- Corrección de VLANs en puertos  
- Revisión de enlaces troncales  
- Uso de direcciones IP estáticas en algunos casos  

---

## Conclusión

Los problemas presentados durante el laboratorio permitieron fortalecer la comprensión de los conceptos de redes, destacando la importancia de la validación constante y el análisis detallado.

Se evidenció que algunos inconvenientes pueden estar relacionados no solo con la configuración, sino también con las limitaciones del entorno de simulación.