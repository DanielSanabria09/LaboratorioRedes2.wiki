# Laboratorio No. 2 – Redes SOHO y Servicios IPv4

## Introducción

En este laboratorio se diseñó e implementó una red tipo SOHO (Small Office / Home Office) utilizando Cisco Packet Tracer, integrando tecnologías LAN, WLAN y WAN.

Se abordaron conceptos fundamentales como el subneteo IPv4, la segmentación de red mediante VLANs, el enrutamiento dinámico y la configuración de servicios esenciales como DHCP, DNS, NAT y HTTP.

La topología implementada simula un entorno real en el que múltiples usuarios, tanto cableados como inalámbricos, acceden a servicios internos y externos a través de una infraestructura de red organizada y escalable.

---

## Objetivos

### Objetivo General

Diseñar, implementar y validar una red SOHO funcional que integre servicios IPv4, segmentación mediante VLANs y enrutamiento dinámico.

### Objetivos Específicos

- Implementar un esquema de direccionamiento IPv4 mediante subneteo.
- Configurar VLANs para segmentar la red.
- Implementar servicios DHCP, DNS, NAT y HTTP.
- Configurar el protocolo de enrutamiento dinámico EIGRP.
- Validar la conectividad y funcionamiento de la red.

---

## Topología de Red

A continuación se presenta la topología general implementada en Cisco Packet Tracer:

<img width="1919" height="1010" alt="Topologia General" src="https://github.com/user-attachments/assets/f2c36e3d-d9aa-4165-b625-2d6bc900d560" />


---

## Descripción General

La red está compuesta por tres segmentos principales:

- Red SOHO: donde se encuentran los usuarios finales (PCs, laptops y dispositivos móviles).
- Red ISP: encargada de simular la conexión a Internet.
- Red de Servidores: donde se alojan los servicios DNS y HTTP.

Adicionalmente, se implementa una red inalámbrica mediante el uso de un controlador WLC y un punto de acceso LAP, permitiendo la conexión de dispositivos móviles.

---

## Navegación de la Wiki

- Diseño de Red  
- Implementación  
- Configuración  
- Pruebas y Validación  
- Servicios de Red  
- Problemas y Soluciones  
- Resultados y Análisis  
- Respuestas de la Guía  
- Uso de Inteligencia Artificial  
- Conclusiones  
- Referencias  

---

## Equipo de Trabajo
* Esteban Sequeda
* Santiago Escobar
* Daniel Sanabria

---

## Nota

Este laboratorio fue desarrollado como parte de la asignatura Redes y Comunicación de Datos (2026-1), cumpliendo con los requerimientos establecidos en la guía de laboratorio.
