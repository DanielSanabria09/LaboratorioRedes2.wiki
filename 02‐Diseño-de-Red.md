# Diseño de Red

## Descripción General

El diseño de la red se basa en una arquitectura tipo SOHO (Small Office / Home Office), en la cual se integran tecnologías LAN, WLAN y WAN para permitir la comunicación entre usuarios internos y el acceso a servicios externos.

La topología se divide en tres segmentos principales:

- Red SOHO: contiene los dispositivos finales (PCs, laptops, impresoras y dispositivos móviles).
- Red ISP: simula la conexión a Internet y permite la interconexión entre redes.
- Red de servidores: aloja los servicios DNS y HTTP accesibles por los usuarios.

---

## Segmentación mediante VLANs

Para optimizar el rendimiento y mejorar la seguridad de la red, se implementó segmentación lógica mediante VLANs.

| VLAN | Nombre    | Descripción                    | Hosts requeridos |
|------|----------|--------------------------------|------------------|
| 30   | Guest     | Usuarios invitados             | 1022             |
| 50   | Internal  | Usuarios internos              | 1022             |
| 65   | Staff     | Personal administrativo        | 254              |
| 99   | Admin     | Administración de red          | 254              |

---

## Esquema de Subneteo

Se diseñó un esquema de direccionamiento IPv4 utilizando VLSM, de acuerdo con la cantidad de hosts requeridos por cada VLAN.

| VLAN | Red            | Máscara         | Rango de Hosts                  | Broadcast        |
|------|---------------|----------------|---------------------------------|------------------|
| 30   | 172.19.0.0    | 255.255.252.0  | 172.19.0.1 – 172.19.3.254       | 172.19.3.255     |
| 50   | 172.19.4.0    | 255.255.252.0  | 172.19.4.1 – 172.19.7.254       | 172.19.7.255     |
| 65   | 172.19.8.0    | 255.255.255.0  | 172.19.8.1 – 172.19.8.254       | 172.19.8.255     |
| 99   | 172.19.9.0    | 255.255.255.0  | 172.19.9.1 – 172.19.9.254       | 172.19.9.255     |

## Proceso de Subneteo (Diseño Manual)

El diseño del esquema de direccionamiento IPv4 se realizó aplicando la técnica de VLSM (Variable Length Subnet Mask), teniendo en cuenta los requerimientos de cada VLAN y de las redes WAN.

A continuación, se presenta el proceso manual realizado para el cálculo de subredes, máscaras, rangos de hosts y direcciones de broadcast:

### Subneteo Red Interna (SOHO)
![WhatsApp Image 2026-04-07 at 17 03 43](https://github.com/user-attachments/assets/456ffc80-d791-4a9d-b055-9d311ccf4f8a)

### Subneteo Redes WAN e ISP
![WhatsApp Image 2026-04-07 at 17 03 44](https://github.com/user-attachments/assets/17010a07-5b72-4a73-a6ab-abb1392b318b)

Estas evidencias muestran el procedimiento matemático utilizado para garantizar una asignación eficiente de direcciones IP en toda la topología.


---

## Tabla de Direccionamiento

Se asignaron direcciones IP a los dispositivos principales de la red, priorizando direcciones estáticas para equipos de infraestructura.

| Dispositivo        | Interfaz        | Dirección IP   | VLAN |
|--------------------|---------------|----------------|------|
| Router R_SOHO      | Fa0/0.30       | 172.19.0.1     | 30   |
| Router R_SOHO      | Fa0/0.50       | 172.19.4.1     | 50   |
| Router R_SOHO      | Fa0/0.65       | 172.19.8.1     | 65   |
| Router R_SOHO      | Fa0/0.99       | 172.19.9.1     | 99   |
| Servidor DHCP      | NIC            | 172.19.8.2     | 65   |
| WLC                | Management     | 172.19.9.5     | 99   |

---

## Consideraciones de Diseño

- Se utilizaron direcciones IP dinámicas (DHCP) para los dispositivos finales debido a la gran cantidad de usuarios.
- Los dispositivos de red (routers, servidores y WLC) fueron configurados con direcciones IP estáticas para garantizar su accesibilidad.
- La segmentación mediante VLANs permite reducir el tráfico de broadcast y mejorar la seguridad.
- Se utilizó el protocolo de enrutamiento dinámico EIGRP debido a su rapidez de convergencia y eficiencia en redes de tamaño medio.