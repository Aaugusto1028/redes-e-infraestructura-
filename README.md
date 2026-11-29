# Redes e Infraestructura — Laboratorios Prácticos

Repositorio con prácticas de diseño de arquitectura de redes, switching y routing en Cisco IOS, administración de servicios de red en Linux y seguridad perimetral en entornos virtualizados (Oracle VM VirtualBox) y de simulación (Cisco Packet Tracer).

## Stack Técnico

* **Sistemas Operativos:** Ubuntu Server 24.04 LTS, Debian 12, Linux Mint 22, IPFire 2.29
* **Servicios y Seguridad:** `isc-dhcp-server`, Netplan, IPFire Firewall (ACLs, zonas `GREEN`/`RED`, política *default-deny*)
* **Switching y Routing:** Cisco IOS (VLANs, 802.1Q Trunking, *Router-on-a-Stick*, RIP, enlaces seriales, direccionamiento RFC 1918)
* **Diagnóstico y Virtualización:** Oracle VM VirtualBox, Cisco Packet Tracer, `tcpdump`, `iproute2`, `netcat`, `psql`, `ssh`

## Laboratorios y Proyectos

| # | Laboratorio | Descripción Técnica | Tecnologías |
| :- | :--- | :--- | :--- |
| **01** | **[Diseño de Red Empresarial](./01-diseno-red-empresarial)** | Arquitectura LAN/WLAN en estrella extendida para un edificio educativo de 2 plantas: dimensionamiento de puertos, selección de hardware, segmentación en 5 VLANs y plan IPv4. | MikroTik RouterOS, TP-Link JetStream (Stack/PoE), Wi-Fi 6, `802.1Q` |
| **02** | **[Topología Multi-Router, RIP y VLANs](./02-packet-tracer-routing-vlans)** | Interconexión de 3 routers Cisco 1841 mediante enlaces WAN seriales, enrutamiento dinámico RIP y comunicación entre VLANs 10 y 20 mediante subinterfaces `802.1Q`. | Cisco Packet Tracer, Cisco IOS, RIP, `802.1Q` |
| **03** | **[Servidor DHCP en Ubuntu Server](./03-servidor-dhcp-linux)** | Despliegue de `isc-dhcp-server` en red interna aislada (`red-dhcp`), configuración estática con Netplan y análisis del intercambio DORA (UDP 67/68). | Ubuntu Server, `isc-dhcp-server`, Netplan, `tcpdump`, VirtualBox |
| **04** | **[Firewall Perimetral y ACLs con IPFire](./04-firewall-ipfire-acls)** | Segmentación entre red interna (`GREEN`) y externa (`RED`), política `FORWARD: Bloqueado`, ordenamiento de 16 reglas ACL por especificidad y auditoría de logs. | IPFire, Debian, TurnKey Linux (LAMP, PostgreSQL, SMB/FTP), VirtualBox |

## Estructura del Repositorio

```text
redes-e-infraestructura/
├── .gitignore
├── README.md
├── 01-diseno-red-empresarial/
├── 02-packet-tracer-routing-vlans/
├── 03-servidor-dhcp-linux/
└── 04-firewall-ipfire-acls/