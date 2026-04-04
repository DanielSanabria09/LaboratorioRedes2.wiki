# Implementación

## Descripción General

La implementación de la red se realizó en Cisco Packet Tracer, siguiendo la topología propuesta en la guía del laboratorio y adaptándola al esquema de direccionamiento diseñado previamente.

Se llevó a cabo el montaje lógico de la red, integrando dispositivos de capa 2 y capa 3, así como equipos para conectividad inalámbrica y servicios de red.

---

## Dispositivos Utilizados

Para la construcción de la topología se utilizaron los siguientes dispositivos:

- Router Cisco 2811 (con módulo WIC-2T para enlaces seriales)
- Switches Cisco 2960
- Wireless LAN Controller (WLC) 3504
- Lightweight Access Point (LAP) 3702i
- Servidores (DHCP, DNS y Web)
- PCs, laptops, smartphones e impresoras

---

## Montaje de la Topología

Se implementó la topología de red respetando la estructura planteada en la Figura 1 del laboratorio, la cual incluye:

- Red SOHO con segmentación mediante VLANs
- Red ISP simulando la conexión WAN
- Red de servidores conectada a una DMZ

Los dispositivos fueron interconectados mediante enlaces Ethernet y seriales, asegurando la comunicación entre las diferentes redes.

---

## Evidencia del Cableado

A continuación se muestra el montaje de la red en Cisco Packet Tracer:

<img width="1919" height="1010" alt="Topologia General" src="https://github.com/user-attachments/assets/f60b9d2f-2129-420f-93a7-80f521c08b0b" />

---

## Consideraciones de Implementación

- Se utilizó una topología jerárquica con switches de acceso y distribución.
- Se configuraron enlaces troncales entre switches para permitir el paso de múltiples VLANs.
- El router principal (R_SOHO) se configuró como router-on-a-stick para permitir el enrutamiento entre VLANs.
- Se integró una red inalámbrica mediante el uso de un WLC y un LAP.
- Se incluyeron servidores para la provisión de servicios de red esenciales.

---

## Resultado de la Implementación

La topología fue correctamente montada en el entorno de simulación, permitiendo proceder a la fase de configuración de dispositivos y servicios de red.